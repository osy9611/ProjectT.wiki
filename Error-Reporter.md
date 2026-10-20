# Error Reporter

<aside>

흩어져 있던 오류 출력 경로를 `Global.LogException` / `Global.LogError` 두 진입점과 정적 `ErrorReporter`로 모았다.
어느 스레드에서 난 오류든 큐에 받아 메인 스레드에서 지문으로 묶고 반복을 제한한 뒤, 교체 가능한 sink(현재 로컬 파일)로 내보낸다.

</aside>

### 개요

| 항목 | 내용 |
| --- | --- |
| 진입점 | `Global.LogException(Exception)`, `Global.LogError(string)` (둘 다 static) |
| 자동 수집 | Unity 콜백에서 빠져나간 예외, `Debug.LogError`·`LogException`·`LogAssert`, UniTask 미관찰 예외 |
| 보고하지 않음 | null, `Debug.Log`·`LogWarning` |
| 취소 예외 | 정상 취소는 호출 지점의 catch(`when` 조건)나 `SuppressCancellationThrow`가 거른다. `Report`까지 온 `OperationCanceledException`은 예상하지 못한 취소로 보고한다(2026-10-17 변경) |
| 집계 | 지문(예외 종류 + 첫 프로젝트 프레임) 단위로 묶고, 같은 지문은 1~5번째와 10·100·1000번째만 전달 |
| sink | `FileErrorSink`: `persistentDataPath/ErrorReports/errors.log`, 1MB 넘으면 회전 |
| 오류 처리 규칙 | catch는 큰 흐름의 경계에만 두고, 최종 보고는 이 진입점 또는 프레임워크 경계에서 한 번만 한다 |

### 기존 문제

| 문제 | 내용 |
| --- | --- |
| 예외 정보 손실 | `LogException`이 예외를 문자열로 바꿔 `Debug.LogError`로 출력했다. 타입과 내부 예외 구조가 사라졌다 |
| 크래시 위험 | `Global.Instance.LogError`는 인스턴스 메서드라 종료 중이나 소켓 스레드에서 NRE를 냈다 |
| 사라지는 오류 | 소켓 코드의 `Console.WriteLine`은 Unity 빌드에서 출력되지 않았다 |
| 수집 범위 | 전역 예외 훅이 하나도 없어 Unity 콜백 예외, 외부 패키지의 `Debug.LogError`를 받을 지점이 없었다 |
| 중복 보고 | Actor·UI·Pool·입력 경로마다 try/catch와 `ErrorCollector` 집계가 있어 같은 오류가 중간 계층과 경계에서 여러 번 보고될 수 있었다 |

`ErrorCollector`를 확장해 보고 시스템으로 만드는 안도 검토했다. `ErrorCollector`는 실패를 모아 **다시 throw**하는 제어 흐름 도구라 여기서 보고하면 상위 경계에서 또 보고되고, 대부분의 오류 경로는 이곳을 지나지 않는다. 그래서 기각하고 최종 보고 경계에 붙였다.

### 현재 구조

```text
Client/Assets/Script/Common/
├─ Global.cs                 진입점 + 생명주기 연결
│   ├─ LogException  ──► ErrorReporter.Report
│   ├─ LogError      ──► Debug.LogError ──► 로그 훅이 수집
│   ├─ Init          ──► SetSinks(FileErrorSink)
│   ├─ Update        ──► finally에서 Flush
│   ├─ OnApplicationPause(true) ──► Flush
│   └─ Shutdown      ──► host.Shutdown 예외를 LogException
│                        finally에서 Flush → SetSinks()
└─ ErrorReport/
    ├─ ErrorReporter.cs   (static)    수집 큐 · 지문 집계 · sink 전달
    ├─ ErrorEvent.cs      (struct)    오류 한 건 + 지문 계산
    ├─ IErrorSink.cs      (interface) Write(묶음)
    └─ FileErrorSink.cs   (class)     파일 기록 · 회전 · 일시적 I/O 복구
```

- **매니저가 아닌 정적 클래스**: 매니저는 Ready일 때만 `Global`로 조회되므로, 매니저로 만들면 초기화 실패와 종료 중 오류를 받을 수 없다.
- **`LogError`가 `Debug.LogError`를 거치는 이유**: Unity가 로그에 붙여 주는 호출 위치 스택을 그대로 받기 위해서다.
- **생산자·소비자 분리**: 생산자(아무 스레드)는 `ConcurrentQueue`에 넣기만 한다. 집계 사전, 파일 I/O, sink 호출은 메인 스레드의 `Flush`에서 프레임당 한 번 처리한다.

### 핵심 계약·흐름

**처리 순서**
1. `Report`: null 무시 → 콘솔에 `Debug.LogException` 1회 → Aggregate는 내부 예외마다(취소 포함) 같은 사건 id를 붙여 큐에 넣음
2. 로그 훅: Exception/Error/Assert만 받고, `ErrorReporter` 자신이 쓴 콘솔 로그는 `[ThreadStatic] s_writing`으로 걸러 재수집하지 않음
3. `Flush`: 시작 시점 개수만 꺼냄 → 지문 계산 → 횟수 집계 → 전달 대상이면 묶음에 추가 → sink마다 `Write(묶음)`

**지문 규칙**

| 대상 | 지문 |
| --- | --- |
| 예외 + 프로젝트 프레임 있음 | `Kind \| 첫 프로젝트 프레임` (메시지 제외: 같은 위치의 메시지만 다른 예외를 묶음) |
| 로그, 또는 프레임 없음 | `Kind \| 메시지 첫 줄(연속 숫자 → #) \| 첫 프로젝트 프레임` |

- `System.`, `Cysharp.`, `UnityEngine.`, `ProjectT.Global`, `ProjectT.ErrorReporter` 프레임은 건너뛴다.
- 줄 번호는 유지하고, 빌드마다 바뀌는 IL 오프셋 `[0x…]`만 지운다.

**상한과 실패 처리**

| 항목 | 값·동작 |
| --- | --- |
| 같은 지문 전달 | 1~5번째, 그다음 10·100·1000…번째만. 나머지는 횟수만 셈 |
| 큐 상한 | 1000. 넘친 이벤트는 개수만 세고 다음 Flush에서 "N error events dropped" 1건으로 보고 |
| 지문 종류 상한 | 1000. 이후 새 지문은 `Overflow` 한 칸에서 셈 |
| sink 실패 | 해당 sink를 세션 동안 제거하고 실패를 다시 보고. 남겨 두면 자기 실패를 매 프레임 다시 받기 때문 |
| 파일 I/O 일시 오류 | `FileErrorSink` 안에서 복구. 버린 묶음 수는 다음 기록 앞에 남김 |

**오류 처리 규칙**

| 구분 | 규칙 |
| --- | --- |
| catch 허용 위치 | 앱·매니저 초기화와 종료, 씬 전환, Forget·공유 비동기 결과의 실패 전달, 외부 I/O 복구·재시도, 확인된 정상 취소 |
| catch 금지 위치 | Actor 생명주기, 풀 Get/Return, 버프·스킬 등록, UI 표시. 롤백·집계 없이 그대로 전파 |
| 부분 상태 방지 | 상태 변경을 먼저 끝내고 사용자 콜백은 마지막에 실행. 첫 예외는 원래 스택 그대로 전파 |
| 실패한 객체 | try/finally 체인으로 이어서 정리하지 않고 `faulted`로 격리, 파괴할 때 정리 |
| 최종 보고 | `Global.LogException` 또는 프레임워크 실행 경계에서 한 번. 로그 후 계속 진행·로그 후 rethrow 금지 |

`ErrorReporter` 안의 catch도 이 규칙을 따른다. sink별 catch(최종 보고 경계)와 `FileErrorSink`의 일시적 I/O 오류 catch(외부 I/O 복구) 두 곳뿐이다.

### 주요 코드

`Report`: 아무 스레드에서 호출된다. 콘솔 출력은 한 번만 하고, Aggregate는 내부 예외별 이벤트로 나눈다.

```csharp
// Client/Assets/Script/Common/ErrorReport/ErrorReporter.cs
// 정상 취소는 호출 지점의 catch나 SuppressCancellationThrow가 거른다. 여기까지 온 취소는 예상하지 못한 취소이므로 보고한다.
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

    // ErrorCollector가 묶은 오류는 내부 예외별 지문으로 나누고 같은 사건 id로 묶는다.
    WriteExceptionInternal(error);
    foreach (var inner in inners)
        EnqueueInternal(new ErrorEvent(id, inner.GetType().FullName, inner.Message, inner.StackTrace, inner));
}
```

반복 제한. 메인 스레드의 `Flush`에서만 호출된다.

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

진입점과 Flush 연결. 매니저 업데이트가 예외를 던져도 Flush는 실행된다. 종료 중 host가 던진 `AggregateException`은 `Shutdown`의 catch가 한 번 보고하고, finally에서 Flush한 뒤 sink를 해제한다.

```csharp
// Client/Assets/Script/Common/Global.cs
private void Update()
{
    if (!ReferenceEquals(s_instance, this))
        return;

    try
    {
        host.Update(Time.deltaTime);
    }
    finally
    {
        ErrorReporter.Flush();
    }
}
// ...
public void Shutdown(ShutdownReason reason = ShutdownReason.Normal)
{
    if (!ReferenceEquals(s_instance, this))
        return;
    try
    {
        host.Shutdown(reason);
    }
    catch (Exception error)
    {
        LogException(error);
    }
    finally
    {
        // 다음 Global이 sink를 새로 지정하므로 종료 오류까지 기록한 뒤 이 인스턴스의 sink를 해제한다.
        ErrorReporter.Flush();
        ErrorReporter.SetSinks();
        s_instance = null;
    }
}
// ...
public static void LogError(string msg)
{
    Debug.LogError(MakeTimeStampLog($"[Global] {msg}", "ERROR"));
}

public static void LogException(Exception error)
{
    ErrorReporter.Report(error);
}
```

`LogError`와 `LogException`이 static인 이유는 인스턴스가 없는 종료 중에도 호출되기 때문이다. `Report`와 로그 훅은 메인 스레드 밖에서도 불린다. Unity는 `logMessageReceivedThreaded`를 로그를 남긴 스레드에서 호출하고, `FirebaseDB.GetBuildVersion`의 `ContinueWith`처럼 스레드 풀에서 도는 코드도 있다. 그래서 생산자는 큐에 넣기만 한다.

### 리팩토링 기록

| 커밋 | 내용 |
| --- | --- |
| [`1341c56`](https://github.com/osy9611/ProjectT/commit/1341c564bb2bc94dfa13645fa719666019a343e4) | Actor·UI·Pool의 과도한 try/catch 제거 |
| [`88d5259`](https://github.com/osy9611/ProjectT/commit/88d525965e9b749520612d381e739a90850b5c23) | `ErrorReporter`, `ErrorEvent`, `IErrorSink`, `FileErrorSink` 추가. `LogError`를 static으로, 전역 훅 연결 |
| [`9be754d`](https://github.com/osy9611/ProjectT/commit/9be754d1b8f8849b1ff8848eca5d8ffc114e84bb) | 입력·Actor 경로의 `ErrorCollector`/`AggregateException` 집계 제거(새 catch 규칙 적용) |
| [`2f17585`](https://github.com/osy9611/ProjectT/commit/2f17585560459f1d09ce89533dbfa770f3d6db90) (10-17) | 보고 경계까지 온 `OperationCanceledException`을 무시하지 않고 보고한다. `AllCanceledInternal` 삭제 |
| [`a0a4078`](https://github.com/osy9611/ProjectT/commit/a0a40780cd9ee32af4c43dfae92840f34b3dd4d7) (10-18) | host 종료 오류를 `AggregateException`으로 받아 `Global.Shutdown`의 catch에서 한 번 보고 |
| [`f39b4ad`](https://github.com/osy9611/ProjectT/commit/f39b4adaef90683ac890a555c458c9a1078e98f5) (10-18) | 취소 예외로 인한 초기화 실패의 메시지 보존, 종료 뒤 늦게 실패한 매니저 오류 보고 |
| [`8b6dc91`](https://github.com/osy9611/ProjectT/commit/8b6dc913da74d6f69573421786a67d527f5d372f) (10-18) | 초기화 실패를 `WhenReadyAsync` 대기자 수와 관계없이 한 번만 보고 |

- 이후 Skill M2에서 정리 경로의 try/finally 체인을 `faulted` 격리로 바꿔 규칙을 마무리했다.
- **Firebase Analytics를 전송 대상으로 쓰지 않음**: 이벤트 파라미터의 길이·개수 제한 때문에 스택 트레이스를 담을 수 없다. 같은 제품군의 Crashlytics가 맞는 도구라 다음 단계 sink로 남겼다.
- **sink 교체 방식(`SetSinks`)**: 추가가 아닌 교체라서 Global이 다시 생성되거나 중복 인스턴스가 생겨도 sink가 중복되지 않는다.
- **세션 종료 요약 없음**: 전달된 이벤트의 발생 순번(`Occurrence`)으로 반복 규모를 남겨, 크래시로 끝나도 그때까지의 규모가 기록된다.

### 검증

| 테스트 | 내용 |
| --- | --- |
| `Tools/LifecycleTests/ErrorReporterTests.cs` | 시나리오 20개(초기화 실패 보고는 대기자 0·1·3명으로 세 번 실행), 검증 항목 16개. Aggregate 분리, 보고 경계까지 온 취소 보고, 재수집 방지, UniTask 훅, 지문 규칙, 반복 제한, 큐·지문 상한, sink 격리, Update 예외 중 Flush, 종료 오류 1회 보고, 취소 예외 초기화 실패 전달, 초기화 실패 1회 보고, sink 중복 없음, 파일 회전, 일시적 잠금 복구 |

- 현재 기준선은 `Tools/run-tests.ps1`의 `ALL PASSED: 10 test runs`다. 실행 방법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.
- 미검증: 실제 Unity 스택의 지문, `logMessageReceivedThreaded`의 동기 호출 가정(Play Mode), 모바일 백그라운드 전환 시 Flush

### 남은 과제

- Crashlytics sink와 IL2CPP 심볼 업로드
- 문맥 정보(씬, 빌드, 매니저 상태)와 Analytics 오류율 지표
- Kind 이름 통일(`Report`는 전체 타입 이름, 로그 훅은 짧은 이름)
- (선택) 서버 sink
- 외부 sink에 `Global.LogError`로 남긴 처리된 오류까지 보낼지 정하지 않았다

전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
