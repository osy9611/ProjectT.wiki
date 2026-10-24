# Error Reporter

어느 스레드에서 난 오류든 정적 `ErrorReporter`의 큐에 들어가고, 메인 스레드의 `Flush`가 지문으로 묶고 반복을 제한해 교체할 수 있는 sink로 내보낸다. 한 오류는 큰 흐름의 경계에서 한 번만 보고된다.

세부 규칙은 [오류 보고 문서](https://github.com/osy9611/ProjectT/blob/main/Docs/error-reporting.md)와 [AGENTS.md의 오류 처리](https://github.com/osy9611/ProjectT/blob/main/AGENTS.md#오류-처리)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 오류를 문자열로 바꾸고 경로마다 따로 보고했다

- `Global.LogException`이 예외를 문자열로 바꿔 출력해서 예외 타입과 내부 예외 구조가 사라졌다.
- 전역 예외 훅이 없어 Unity 콜백에서 빠져나간 예외와 외부 패키지의 `Debug.LogError`를 받을 곳이 없었다.
- 경로마다 try/catch와 `ErrorCollector` 집계가 있어 같은 오류가 여러 번 보고될 수 있었다.

## 보고는 정적 ErrorReporter 하나로 모이고 sink만 바꿔 끼운다

| 구성 요소 | 책임 |
| --- | --- |
| `Global` | 공개 진입점 `LogException`·`LogError`. sink 지정, 프레임마다 `Flush`, 종료 오류 보고 |
| `ErrorReporter` | 로그 훅과 UniTask 훅 구독, 수집 큐, 지문별 집계, sink 전달 |
| `ErrorEvent` | 오류 한 건의 데이터와 지문 계산 |
| `IErrorSink` | `Flush` 한 번에 묶음 하나를 받는 전송 대상 계약 |
| `FileErrorSink` | `persistentDataPath/ErrorReports/errors.log`에 기록하는 현재 유일한 sink |

## 오류는 아무 스레드에서 큐에 들어가고 메인 스레드의 Flush가 sink로 보낸다

왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 걸러지거나 실패했을 때의 결과다.

![오류 보고 흐름](images/error-reporter-1.svg)

- `Debug.Log`와 `LogWarning`은 보고하지 않고, 지문 종류가 1000을 넘으면 새 지문은 `Overflow` 한 칸에서 센다.
- `OnApplicationPause(true)`에서도 `Flush`한다.

## 게임 코드는 catch하지 않고 경계에서 Global.LogException으로 한 번 보고한다

- 처리할 수 없는 예외는 전파하고, `Forget(Global.LogException)`, Unity 콜백, `Global`의 초기화·종료 경계가 한 번 보고한다.
- 흐름을 이어가야 하는 경계에서만 catch 안에서 `Global.LogException`을 호출하고, 로그 후 계속하거나 다시 throw하지 않는다.
- 정상 취소는 호출 지점에서 거르며, `Report`까지 온 `OperationCanceledException`은 오류로 보고된다.
- 예외가 아닌 처리된 오류만 `Global.LogError`로 남긴다.
- sink는 `Global.Init`의 `ErrorReporter.SetSinks` 한 곳에서 지정하고, `Write`가 던지면 그 sink는 세션 동안 제외된다.

## 보고를 매니저가 아닌 정적 클래스에 두고 집계를 메인 스레드로 모았다

- **`ErrorReporter`는 매니저가 아니라 정적 클래스다.** 매니저는 Ready일 때만 조회되므로 초기화 실패와 종료 중 오류를 받을 수 없다.
- **생산자는 큐에 넣기만 하고 집계와 파일 I/O는 메인 스레드가 한다.** Unity 로그 훅은 로그를 남긴 스레드에서 호출되기 때문이다.
- **`Global.LogError`는 `Debug.LogError`를 거친다.** Unity가 붙이는 호출 위치 스택을 그대로 받기 위해서다.
- **`ErrorCollector`에서 보고하지 않는다.** 다시 던지는 제어 흐름 도구라 여기서 보고하면 상위 경계에서 또 보고된다.
- **Firebase Analytics는 sink로 쓰지 않는다.** 이벤트 파라미터 제한 때문에 스택 트레이스를 담을 수 없어 다음 sink 후보는 Crashlytics다.

## 보고 진입은 Report 한 함수에 있다

`ErrorReporter.Report()`는 `AggregateException`을 내부 예외마다 같은 사건 id를 붙여 나눈다.

```csharp
internal static void Report(Exception error)
{
    // ...
    var id = Guid.NewGuid();
    var inners = error is AggregateException aggregate ? aggregate.Flatten().InnerExceptions : null;
    // ...
    WriteExceptionInternal(error);
    foreach (var inner in inners)
        EnqueueInternal(new ErrorEvent(id, inner.GetType().FullName, inner.Message, inner.StackTrace, inner));
}
```
