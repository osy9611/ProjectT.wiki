# Error Reporter

오류는 `Global.LogException`, `Global.LogError`와 자동 수집 경로를 거쳐 정적 `ErrorReporter`의 큐에 들어간다. 어느 스레드에서 난 오류든 메인 스레드의 `Flush`가 지문으로 묶고 반복 전달을 제한한 뒤 교체할 수 있는 sink로 내보낸다. 한 오류는 큰 흐름의 경계에서 한 번만 보고된다.

이 페이지는 오류 보고의 설계 이유와 게임 코드가 알아야 할 계약을 요약한다. 수집 경로별 형식, 지문 규칙, 스레드 모델, catch 위치 목록과 알려진 한계의 정본은 [오류 보고 문서](https://github.com/osy9611/ProjectT/blob/main/Docs/error-reporting.md)이고, 오류 처리 규칙의 정본은 [AGENTS.md의 오류 처리](https://github.com/osy9611/ProjectT/blob/main/AGENTS.md#오류-처리)다.

## 이전 구조는 오류를 문자열로 바꾸고 경로마다 따로 보고했다

- `Global.LogException`이 예외를 문자열로 바꿔 `Debug.LogError`로 출력해서 예외 타입과 내부 예외 구조가 사라졌다.
- `Global.Instance.LogError`는 인스턴스 메서드라 인스턴스가 없는 종료 중이나 소켓 스레드에서 NRE를 냈다. 소켓 코드의 `Console.WriteLine`은 Unity 빌드에서 출력되지 않았다.
- 전역 예외 훅이 없어 Unity 콜백에서 빠져나간 예외와 외부 패키지의 `Debug.LogError`를 받을 곳이 없었다.
- Actor, UI, Pool, 입력 경로마다 try/catch와 `ErrorCollector` 집계가 있어 같은 오류가 중간 계층과 경계에서 여러 번 보고될 수 있었다.

## 보고는 정적 ErrorReporter 하나로 모이고 sink만 바꿔 끼운다

| 구성 요소 | 책임 |
| --- | --- |
| `Global` | 공개 진입점 `LogException`·`LogError`를 제공한다. `Init`에서 sink를 지정하고, `Update`와 일시정지에서 `Flush`하고, `Shutdown`에서 종료 오류를 보고한 뒤 sink를 해제한다 |
| `ErrorReporter` | 정적 클래스. 로그 훅과 UniTask 미관찰 예외 훅을 구독하고, 수집 큐, 지문별 횟수 집계, sink 전달을 맡는다. 호출할 수 있는 멤버는 모두 `internal`이다 |
| `ErrorEvent` | 오류 한 건의 데이터와 지문 계산 |
| `IErrorSink` | 전송 대상 계약. `Flush` 한 번에 묶음 하나를 `Write`로 받는다 |
| `FileErrorSink` | `persistentDataPath/ErrorReports/errors.log`에 묶음을 한 번에 추가한다. 1MB를 넘으면 `errors.1.log`로 회전하고 일시적 I/O 오류를 스스로 복구한다 |
| `ErrorCollector` | 보고하지 않는다. 여러 단계를 모두 실행해야 하는 정리 경로에서 예외를 모아 `AggregateException`으로 다시 던진다 |

자동 수집 대상은 Unity 콜백에서 빠져나간 예외, `Debug.LogError`·`LogException`·`LogAssert`, UniTask 미관찰 예외다. `Debug.Log`와 `LogWarning`은 보고하지 않는다.

## 오류는 아무 스레드에서 큐에 들어가고 메인 스레드의 Flush가 sink로 보낸다

아래 그림은 오류 한 건이 발생해서 파일에 기록되기까지를 `ErrorReporter`, `Global`, `FileErrorSink` 코드의 호출 순서대로 그렸다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 걸러지거나 실패했을 때의 결과다. 각 상자 아래 줄의 꼬리표는 검증 절 표의 꼬리표 열과 같고, 그 단계나 분기를 검사하는 시나리오를 가리킨다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    S1["오류 발생, 아무 스레드<br/>LogException · 로그 훅 · UniTask 훅<br/>unitask"]
    S2["Report가 콘솔에 한 번 쓰고<br/>Aggregate는 내부 예외마다 같은 id로 나눈다<br/>aggregate"]
    S3["큐에 넣는다<br/>queue-cap"]
    S4["Global.Update의 finally에서 Flush<br/>시작 시점의 개수만 꺼낸다<br/>update-flush"]
    S5["지문 계산, 지문별 횟수 집계<br/>fingerprint · fp-cap"]
    S6["sink마다 묶음 하나를 Write<br/>sink-fail"]
    S7["FileErrorSink가 errors.log에 추가<br/>1MB를 넘으면 errors.1.log로 회전<br/>rotate"]
    F2["수집하지 않음<br/>null, 자기 콘솔 출력,<br/>Exception·Error·Assert 밖의 로그<br/>cancel · recapture"]
    F3["큐 한도 1000 초과<br/>개수만 세고<br/>다음 Flush에서 한 건으로 보고<br/>queue-cap"]
    F5["반복 지문<br/>1~5번째와 10의 거듭제곱 번째만<br/>묶음에 넣는다<br/>repeat"]
    F6["sink 예외<br/>세션 동안 제외하고<br/>그 실패를 다시 보고<br/>sink-fail"]
    F7["일시적 I/O 실패<br/>회전을 건너뛰거나 묶음을 버리고<br/>다음 기록에 버린 수를 남긴다<br/>transient"]
    X["초기화·종료 경계<br/>Global이 초기화 실패와 종료 오류를<br/>한 번 보고하고, 종료 때 Flush한 뒤<br/>sink를 해제한다<br/>init-cancel · init-message · late-fail<br/>init-waiters · shutdown-once · sinks-once"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
    S2 -.-> F2
    S3 -.-> F3
    S5 -.-> F5
    S6 -.-> F6
    S7 -.-> F7
    S7 ~~~ X

    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#444441
    classDef step fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef fail fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef stop fill:#FFFFFF,stroke:#5F5E5A,color:#444441,stroke-dasharray:5 4
    class S1,S7 edge
    class S2,S3,S4,S5,S6 step
    class F2,F3,F5,F6,F7 fail
    class X stop
```

그림에 담지 않은 조건은 다음과 같다.

- 앱 시작의 `SubsystemRegistration` 시점에 `ErrorReporter.ResetStatics`가 상태를 비우고 로그 훅과 UniTask 훅을 다시 구독한다. 이때부터 sink 없이 오류를 큐에 받고, sink가 없으면 `Flush`는 큐를 비우고 횟수만 센다.
- `Global.Init`이 `ErrorReporter.SetSinks`로 `FileErrorSink`를 지정한다. `SetSinks`는 추가가 아니라 교체다.
- 지문 종류가 1000을 넘으면 새 지문은 `Overflow` 한 칸에서 센다(`fp-cap`).
- 제외된 sink의 실패는 다음 `Flush`에서 남은 sink로 전달된다.
- `OnApplicationPause(true)`도 `Flush`한다. 모바일은 백그라운드에서 종료 콜백 없이 프로세스가 끝날 수 있다.

초기화 실패는 `Global.Init`의 `InitializeAsync().Forget(LogException)` 경계에서 대기자 수와 관계없이 한 번 보고된다. 초기화 중 종료로 생긴 취소는 `InitializeAsync`가 삼키고, 종료 뒤 늦게 실패한 매니저의 오류는 `ManagerHost`의 `Forget(Global.LogException)`이 보고한다. `Global.Shutdown`은 매니저 종료 오류를 모은 `AggregateException`을 catch에서 `LogException`으로 한 번 보고하고, finally에서 `Flush`한 뒤 `SetSinks()`로 sink를 해제한다.

지문 규칙, 수집 경로별 `Kind`와 스택, 파일 형식과 회전 세부는 [오류 보고 문서의 지문은 예외를 위치로, 로그를 메시지와 위치로 묶는다](https://github.com/osy9611/ProjectT/blob/main/Docs/error-reporting.md#지문은-예외를-위치로-로그를-메시지와-위치로-묶는다)와 [Global 생명주기가 sink 지정과 Flush 시점을 정한다](https://github.com/osy9611/ProjectT/blob/main/Docs/error-reporting.md#global-생명주기가-sink-지정과-flush-시점을-정한다)를 따른다.

## 게임 코드는 catch하지 않고 경계에서 Global.LogException으로 한 번 보고한다

- 처리할 수 없는 예외는 catch하지 않고 호출자에게 전파한다. Actor 생명주기, 풀 Get/Return, 효과·스킬 등록, UI 표시 경로에는 롤백이나 집계용 catch를 두지 않는다.
- 최종 보고는 경계에서 한 번 일어난다. 비동기 실행은 `Forget(Global.LogException)`, Unity 콜백에서 빠져나간 예외는 로그 훅, 관찰되지 않은 UniTask 예외는 UniTask 훅, 매니저 초기화와 종료 오류는 `Global`이 보고한다.
- 예외를 잡고도 흐름을 이어가야 하는 경계에서만 catch 안에서 `Global.LogException`을 호출한다. `SceneManager`의 콜백형 `Transition`이 그 예다. 로그 후 계속 진행하거나 로그 후 다시 throw하지 않는다.
- 정상 취소는 호출 지점에서 `SuppressCancellationThrow`나 `catch (OperationCanceledException) when (...)`으로 거른다. `Report`까지 온 `OperationCanceledException`은 예상하지 못한 취소로 보고된다.
- 예외가 아닌 처리된 오류는 `Global.LogError`로 남긴다. 예외를 `ToString()`이나 스택 문자열로 `LogError`에 넘기지 않고 `Global.LogException`을 쓴다. `Console.WriteLine`은 쓰지 않는다.
- `ErrorCollector`는 모아서 다시 던지기만 하고 보고하지 않는다. 보고는 상위 경계가 한다.
- sink는 `Global.Init`의 `ErrorReporter.SetSinks` 호출 한 곳에서 지정한다. 새 sink는 `IErrorSink`를 구현하며, `Write`는 메인 스레드에서 호출되고 받은 묶음은 호출 뒤 재사용되므로 보관하지 않는다. 일시적 실패는 sink 안에서 복구하고, 밖으로 던진 예외는 그 sink를 세션 동안 제외시킨다.

catch를 둘 수 있는 위치와 오류 보고 코드의 catch 목록은 [오류 보고 문서의 catch 위치와 보고 경계](https://github.com/osy9611/ProjectT/blob/main/Docs/error-reporting.md#catch-위치와-보고-경계)에 있다.

## 보고를 매니저가 아닌 정적 클래스에 두고 집계를 메인 스레드로 모았다

- **`ErrorReporter`는 매니저가 아니라 정적 클래스다.** 매니저는 Ready일 때만 `Global`로 조회되므로 매니저로 만들면 초기화 실패와 종료 중 오류를 받을 수 없다.
- **생산자는 큐에 넣기만 하고 집계와 파일 I/O는 메인 스레드가 프레임당 한 번 한다.** Unity는 `logMessageReceivedThreaded`를 로그를 남긴 스레드에서 호출하고, `ContinueWith`처럼 스레드 풀에서 도는 코드도 로그를 남긴다. 집계 사전과 sink는 스레드에 안전할 필요가 없다.
- **`Global.LogError`는 `Debug.LogError`를 거친다.** Unity가 로그에 붙이는 호출 위치 스택을 그대로 받기 위해서다. 직접 큐에 넣으면 호출 위치가 사라진다.
- **`ErrorCollector`를 보고 시스템으로 키우지 않았다.** `ErrorCollector`는 실패를 모아 다시 던지는 제어 흐름 도구라 여기서 보고하면 상위 경계에서 또 보고된다. 대부분의 오류 경로는 이곳을 지나지도 않는다.
- **같은 지문은 횟수만 세고 일부만 전달한다.** 매 프레임 터지는 오류가 sink를 채우지 않게 한다. 전달된 이벤트의 발생 순번으로 반복 규모가 남으므로 세션 종료 요약을 따로 만들지 않고, 크래시로 끝나도 그때까지의 규모가 기록된다.
- **`SetSinks`는 추가가 아니라 교체다.** `Global`이 다시 생기거나 중복 인스턴스가 생겨도 sink가 겹치지 않는다.
- **Firebase Analytics는 sink로 쓰지 않는다.** 이벤트 파라미터의 길이와 개수 제한 때문에 스택 트레이스를 담을 수 없다. 운영 sink는 아직 `FileErrorSink` 하나이고, 다음 sink 후보는 Crashlytics다.
- **`Application.quitting`에서 한 번 더 `Flush`하지 않는다.** 늦게 온 오류는 프로세스 종료와 경쟁하므로 얻는 것이 적고 생명주기 연동만 늘어난다.

## ErrorReporterTests가 집계, sink 격리, 보고 경계를 검사한다

콘솔 테스트 `LifecycleTests`의 `ErrorReporterTests`는 제품의 `ErrorReport` 폴더 코드, `Global`, `ManagerHost`, `ErrorCollector`를 그대로 컴파일하고 Unity API만 스텁으로 바꿔 실행한다. 주요 시나리오는 다음과 같다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `aggregate` | `ErrorReporter: aggregate is split per inner with one event id and delivered once` | `AggregateException`을 내부 예외별로 나누고 같은 id로 한 번 전달하며 콘솔에는 한 번 쓴다 |
| `cancel` | `ErrorReporter: cancellation that reaches the reporter is reported and null is ignored` | 보고 경계까지 온 취소는 보고하고 null은 무시한다 |
| `recapture` | `ErrorReporter: own console writes are not recaptured while external Unity logs are` | 자신의 콘솔 출력은 다시 수집하지 않고 외부 로그는 수집한다. `LogError`의 지문은 호출 위치를 가리킨다 |
| `unitask` | `ErrorReporter: unobserved UniTask exception is routed to the reporter` | UniTask 미관찰 예외가 보고된다 |
| `fingerprint` | `ErrorReporter: hook fingerprints separate messages and source lines but not IL offsets` | 지문이 메시지와 줄을 구분하고 IL 오프셋은 무시한다 |
| `repeat` | `ErrorReporter: repeated fingerprint is capped and the occurrence count stays visible` | 같은 지문의 반복 전달 제한과 발생 순번 |
| `queue-cap` | `ErrorReporter: queue cap drops overflow and reports the dropped count` | 큐 상한을 넘은 이벤트를 버리고 개수를 보고한다 |
| `fp-cap` | `ErrorReporter: distinct fingerprints beyond the cap share one bucket` | 지문 종류 상한 뒤 새 지문은 `Overflow` 한 칸에서 센다 |
| `sink-fail` | `ErrorReporter: failing sink is removed without recursion and other sinks keep receiving` | 실패한 sink만 빠지고 실패가 순환하지 않는다 |
| `update-flush` | `ErrorReporter: Global.Update flushes even when a manager update throws` | 매니저 갱신이 예외를 던져도 `Flush`가 실행된다 |
| `shutdown-once` | `ErrorReporter: host shutdown errors are reported once` | 초기화 실패 정리와 종료 오류를 한 번만 보고한다 |
| `init-cancel` | `ErrorReporter: initialization failure by cancellation exception reaches the caller` | 취소 예외로 인한 초기화 실패가 호출자에게 전달된다 |
| `init-message` | `ErrorReporter: initialization failure by cancellation exception keeps its message` | 그 실패의 메시지가 보고에 남는다 |
| `late-fail` | `ErrorReporter: manager failing after shutdown during initialization is reported once` | 초기화 중 종료 뒤 늦게 실패한 매니저 오류를 한 번 보고한다 |
| `init-waiters` | `ErrorReporter: initialization failure is reported once with {waiters} readiness waiters` | 준비 대기자가 0명, 1명, 3명일 때 모두 초기화 실패를 한 번만 보고한다 |
| `sinks-once` | `ErrorReporter: recreated or duplicate Global does not duplicate sinks` | `Global` 재생성과 중복 인스턴스에서 sink가 겹치지 않는다 |
| `rotate` | `FileErrorSink: rotates once at the size cap` | 크기 상한에서 파일을 한 번 회전한다 |
| `transient` | `FileErrorSink: keeps working after a transient IO failure` | 일시적 파일 잠금 뒤 복구하고 버린 묶음 수를 남긴다 |

Unity 테스트에는 `ErrorReporter` 전용 테스트가 없다. `ProjectTSamplePlayModeTests.P0FeatureSample`은 `scene` 검사 그룹의 의도한 전환 실패(겹친 요청, 진입 실패)가 `Global.LogException`으로 예외 로그를 남기는지 `LogAssert.Expect`로 확인하고, `console` 검사 그룹이 그 밖의 Error·Exception 로그가 없는지 확인한다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 보고 진입, 반복 제한, 종료 보고는 각각 한 함수에 있다

`ErrorReporter.Report()`는 아무 스레드에서 호출된다. 콘솔 출력은 한 번만 하고, `AggregateException`은 내부 예외마다 같은 사건 id를 붙여 나눈다.

```csharp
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

`ErrorReporter.AddToBatchInternal()`은 메인 스레드의 `Flush`에서만 실행되며 지문별 횟수를 세고 전달할 이벤트만 묶음에 넣는다.

```csharp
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

`Global.Shutdown()`은 매니저 종료 오류를 한 번 보고하고, 그 오류까지 기록한 뒤 sink를 해제한다.

```csharp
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
```
