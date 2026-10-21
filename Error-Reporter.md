# Error Reporter

오류 보고 진입점을 `Global.LogException`, `Global.LogError`와 정적 `ErrorReporter`로 모으고, 어느 스레드의 오류든 메인 스레드에서 지문으로 묶어 반복을 제한한 뒤 교체할 수 있는 sink로 내보낸다.

## Project J에서 무엇이 문제였나

- `LogException`이 예외를 문자열로 바꿔 출력해 타입과 내부 예외 구조가 사라졌다. 인스턴스 메서드인 `Global.Instance.LogError`는 종료 중에 NRE를 냈다.
- 전역 예외 훅이 없어 Unity 콜백에서 빠져나간 예외와 외부 패키지의 `Debug.LogError`를 받을 곳이 없었다.
- 경로마다 try/catch와 오류 집계가 있어 같은 오류가 중간 계층과 경계에서 여러 번 보고될 수 있었다.

## 구조

```mermaid
flowchart LR
    P["아무 스레드<br/>LogException, 로그 훅, UniTask 미관찰 예외"] --> Q["ConcurrentQueue"]
    Q --> F["메인 스레드 Flush<br/>지문 집계, 반복 제한"]
    F --> S["IErrorSink.Write"]
    S --> FS["FileErrorSink"]
```

| 구성 요소 | 책임 |
| --- | --- |
| `Global` | 진입점 `LogException`·`LogError`. `Init`에서 sink를 지정하고, `Update`의 finally에서 `Flush`하고, `Shutdown`에서 종료 오류를 보고한 뒤 sink를 해제한다 |
| `ErrorReporter` | 정적 클래스. 수집 큐, 지문 집계, sink 전달 |
| `ErrorEvent` | 오류 한 건과 지문 계산 |
| `IErrorSink` | 묶음을 받는 `Write` 하나의 인터페이스 |
| `FileErrorSink` | `persistentDataPath/ErrorReports/errors.log`에 기록. 1MB를 넘으면 회전하고 일시적 I/O 오류를 복구한다 |

모든 파일은 `Client/Assets/Script/Common/`과 그 아래 `ErrorReport/`에 있다.

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| 수집 | `Global.LogException`, Unity 콜백에서 빠져나간 예외, `Debug.LogError`·`LogException`·`LogAssert`, UniTask 미관찰 예외. `Debug.Log`와 `LogWarning`은 보고하지 않는다 |
| 취소 | 정상 취소는 호출 지점이 거른다. `Report`까지 온 `OperationCanceledException`은 예상하지 못한 취소로 보고한다 |
| 지문 | 예외 종류와 첫 프로젝트 프레임으로 묶는다. 같은 지문은 1~5번째와 10의 거듭제곱 번째만 전달하고 나머지는 횟수만 센다 |
| 상한 | 큐와 지문 종류의 상한은 각각 1000이다. 넘친 이벤트는 개수만 세어 다음 `Flush`에서 한 건으로 보고한다 |
| sink 실패 | 실패한 sink는 세션 동안 빼고 그 실패를 다시 보고한다. 남겨 두면 자기 실패를 매 프레임 다시 받는다 |

보고 경로, 스레드 모델, catch를 둘 수 있는 위치의 정본은 [error-reporting.md](https://github.com/osy9611/ProjectT/blob/main/Docs/error-reporting.md)다.

## 설계 결정

- **`ErrorReporter`는 매니저가 아니라 정적 클래스다.** 매니저는 Ready일 때만 `Global`로 조회되므로, 매니저로 만들면 초기화 실패와 종료 중 오류를 받을 수 없다.
- **생산자는 큐에 넣기만 하고, 집계와 파일 I/O는 메인 스레드의 `Flush`가 프레임당 한 번 한다.** Unity는 `logMessageReceivedThreaded`를 로그를 남긴 스레드에서 호출하고, `ContinueWith`처럼 스레드 풀에서 도는 코드도 있다.
- **`LogError`는 `Debug.LogError`를 거친다.** Unity가 로그에 붙이는 호출 위치 스택을 그대로 받기 위해서다.
- **`ErrorCollector`를 보고 시스템으로 키우지 않는다.** `ErrorCollector`는 실패를 모아 다시 throw하는 제어 흐름 도구라, 여기서 보고하면 상위 경계에서 또 보고된다. 대부분의 오류 경로는 이곳을 지나지도 않는다.
- **Firebase Analytics는 sink로 쓰지 않는다.** 이벤트 파라미터의 길이와 개수 제한 때문에 스택 트레이스를 담을 수 없다. 같은 제품군의 Crashlytics를 다음 sink 후보로 남겼다.
- **`SetSinks`는 추가가 아니라 교체다.** `Global`이 다시 생기거나 중복 인스턴스가 생겨도 sink가 겹치지 않는다.

## 대표 코드

`Report`는 아무 스레드에서 호출된다. 콘솔 출력은 한 번만 하고, `AggregateException`은 내부 예외마다 같은 사건 id를 붙여 나눈다.

```csharp
// Client/Assets/Script/Common/ErrorReport/ErrorReporter.cs
internal static void Report(Exception error)
{
    if (error == null)
        return;

    var id = Guid.NewGuid();
    var inners = error is AggregateException aggregate ? aggregate.Flatten().InnerExceptions : null;
    if (inners == null || inners.Count == 0)
    {
        WriteExceptionInternal(error);
        EnqueueInternal(new ErrorEvent(id, error.GetType().FullName, error.Message, error.StackTrace, error));
        return;
    }

    WriteExceptionInternal(error);
    foreach (var inner in inners)
        EnqueueInternal(new ErrorEvent(id, inner.GetType().FullName, inner.Message, inner.StackTrace, inner));
}
```

반복 제한은 메인 스레드의 `Flush`에서만 실행된다.

```csharp
// Client/Assets/Script/Common/ErrorReport/ErrorReporter.cs
private static void AddToBatchInternal(in ErrorEvent error)
{
    string fingerprint = error.MakeFingerprint();
    // 지문 종류가 계속 늘어나는 오류가 집계 사전을 키우지 않도록 상한 이후의 새 지문은 한 칸에서 센다.
    string key = s_counts.Count < MaxFingerprints || s_counts.ContainsKey(fingerprint) ? fingerprint : OverflowFingerprint;
    s_counts.TryGetValue(key, out int count);
    s_counts[key] = ++count;
    // 매 프레임 터지는 오류가 sink를 채우지 않도록 처음 몇 번과 10의 거듭제곱 번째만 전달한다.
    if (count <= MaxDeliveriesPerFingerprint || IsPowerOfTenInternal(count))
        s_batch.Add(error.WithFingerprint(fingerprint, count));
}
```

## 이력

- 2026-10-03 Actor, UI, Pool의 과도한 try/catch를 지웠다([`1341c564`](https://github.com/osy9611/ProjectT/commit/1341c564)).
- 2026-10-04 `ErrorReporter`, `ErrorEvent`, `IErrorSink`, `FileErrorSink`를 추가하고 전역 훅을 연결했다. `LogError`를 static으로 바꿨다([`88d52596`](https://github.com/osy9611/ProjectT/commit/88d52596)).
- 2026-10-17 보고 경계까지 온 `OperationCanceledException`을 무시하지 않고 보고하게 바꿨다([`2f175855`](https://github.com/osy9611/ProjectT/commit/2f175855)).
- 2026-10-18 호스트 종료 오류를 `AggregateException`으로 받아 `Global.Shutdown`에서 한 번 보고하고, 초기화 실패도 대기자 수와 관계없이 한 번만 보고하게 했다([`a0a40780`](https://github.com/osy9611/ProjectT/commit/a0a40780), [`8b6dc913`](https://github.com/osy9611/ProjectT/commit/8b6dc913)).

## 검증과 남은 과제

`Tools/LifecycleTests`의 `ErrorReporterTests`가 검증한다. 실제 Unity 스택의 지문과 모바일 백그라운드 전환 때의 `Flush`는 검증하지 않았다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

운영 sink는 아직 `FileErrorSink` 하나뿐이다. Crashlytics sink와 IL2CPP 심볼 업로드, 씬·빌드 같은 문맥 정보, `Kind` 이름 통일이 남아 있다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
