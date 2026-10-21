# Manager Lifecycle

`Global`은 매니저 9개를 등록 순서대로 초기화하고 역순으로 종료하며, 매니저 단위 Ready 상태와 수명 토큰으로 조회와 새 작업을 따로 허용한다.

## Project J에서 무엇이 문제였나

- `Global`이 매니저를 필드에서 직접 `new`했고, 모든 매니저가 빈 함수라도 abstract 콜백 9개를 구현해야 했다.
- 상태와 취소 개념이 없어 초기화가 끝났는지, 종료 중인지 알 수 없었다. 종료 콜백의 호출 순서도 콜백마다 달랐다.
- 데이터 로드를 `Forget()`으로 실행해서 실패를 받는 곳이 없었다.

## 구조

등록 순서는 `Input`, `Patch`, `Resource`, `Notification`, `Data`, `Pool`, `Scene`, `UI`, `Sound`다. 이 순서가 초기화 순서이고 그 역순이 종료 순서다. 뒤에 등록된 매니저는 앞의 매니저에 의존할 수 있다. `InputManager`는 동기로 초기화되고 맨 앞에 있어서 `Global.Awake` 안에서 Ready가 된다.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Initializing: InitializeAsync
    Initializing --> Ready: OnInitializeAsync 완료
    Initializing --> Stopping: 종료 요청, 초기화 실패
    Ready --> Stopping: Shutdown
    Stopping --> Stopped
    Stopped --> [*]
```

| 구성 요소 | 파일 | 책임 |
| --- | --- | --- |
| `Global` | `Client/Assets/Script/Common/Global.cs` | `[DefaultExecutionOrder(-10000)]` 싱글턴 MonoBehaviour. Unity 콜백을 호스트에 전달하고, 조회·대기 API와 로그 진입점을 연다 |
| `Global` (partial) | `Client/Assets/Script/Common/Global.Managers.cs` | 매니저 접근자 9개와 등록 목록 `RegisterManagers` |
| `ManagerHost` | `Client/Assets/Script/Managers/Base/ManagerHost.cs` | 등록, 순차 초기화, 역순 종료, 공유 `WhenReady`, `Update`·`Pause` 전달 |
| `ManagerBase` | `Client/Assets/Script/Managers/Base/ManagerBase.cs` | 매니저 상태와 `LifetimeToken`. 구현은 `OnInitializeAsync(token)`과 `OnShutdown(reason)`만 재정의한다 |

초기화가 실패하면 호스트는 시작한 매니저를 역순으로 종료하고 `Failed`가 된다.

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| 조회 | `Global.GetManager<T>()`와 정적 접근자는 Ready인 매니저만 돌려주고, 그 밖의 상태에서는 예외를 던진다. 초기화 중에도 앞서 Ready가 된 매니저는 조회할 수 있다 |
| 전체 준비 | `Global.WhenReadyAsync(token)`은 성공이나 취소로만 끝난다. 초기화 실패는 `Global.InitializeAsync`가 한 번 보고한다 |
| 새 작업 | 종료가 시작되면 수명 토큰을 먼저 취소한다. 매니저는 `ThrowIfWorkUnavailableInternal`로 확인하고, 조회는 되더라도 새 로드나 대여를 시작하지 않는다 |
| 종료 | 시작한 매니저만 역순으로 `Shutdown`한다. 매니저별 오류는 모아 `AggregateException`으로 던지고, `Global.Shutdown`이 한 번 보고한다 |
| 프레임 콜백 | `Update`와 `Pause` 두 개뿐이다. 호스트가 Ready일 때만 등록 순서로 전달한다 |

Ready 계약, 종료 순서, 매니저별 등록 위치의 이유는 [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md)가 정본이다.

## 설계 결정

- **매니저는 `Global`로만 조회한다.** 인자로 넘기거나 필드에 캐싱하면 접근 경로가 여러 개가 되고, 종료 순서 문제를 캐시로 우회하게 된다. 버린 대안은 `ManagerContext`(`Context.Get<T>()`)와 Ready 인스턴스 필드 캐시다.
- **조회 기준은 호스트 전체가 아니라 매니저 단위 Ready다.** 그래야 초기화 중 의존 매니저 조회와 종료 중 정리 작업이 같은 진입점을 쓴다. 호스트 전체 Ready를 기준으로 하던 `TryGetReady`는 지웠다. 호출처가 실제로 묻던 것은 새 작업 허용 여부였으므로 `Global.IsReady`로 바꿨다.
- **조회 허용과 새 작업 허용을 나눈다.** 종료 중에도 Ready 매니저는 정리 작업에 쓸 수 있어야 하지만, 취소된 수명 토큰 아래에서 새 리소스 로드나 풀 대여가 시작되면 안 된다.
- **`WhenReady`는 성공과 취소로만 끝난다.** 초기화 오류를 대기자에게도 전달하면 대기자 수만큼 같은 오류가 보고된다.
- **매니저 접근자와 등록 목록은 partial 파일 `Global.Managers.cs`에 둔다.** 테스트가 실제 `Global.cs`를 컴파일하지 못한 원인은 접근자가 매니저 구체 타입을 이름으로 쓰는 컴파일 의존이었다. 버린 대안은 등록 목록을 별도 static 클래스로 옮기는 안(접근자의 의존이 남는다)과 internal 호스트 주입 API(제품 코드에 테스트 전용 진입점이 생긴다)다.

## 대표 코드

호스트 종료는 수명 토큰을 먼저 취소해 새 작업을 막고, 시작한 매니저만 역순으로 정리한 뒤 모은 오류를 던진다.

```csharp
// Client/Assets/Script/Managers/Base/ManagerHost.cs
public void Shutdown(ShutdownReason reason = ShutdownReason.Normal)
{
    // ... 예약된 사유와 이미 종료된 상태를 거른다.
    var errors = StopManagersInternal(reason);
    State = ManagerState.Stopped;
    // ... 대기자를 취소하고 수명 토큰을 해제한다.
    ErrorCollector.ThrowIfAny(errors);
}

private List<Exception> StopManagersInternal(ShutdownReason reason)
{
    State = ManagerState.Stopping;
    List<Exception> errors = null;
    ErrorCollector.Run(ref errors, lifetime, source => source.Cancel());

    for (int i = startedCount - 1; i >= 0; --i)
        ErrorCollector.Run(ref errors, managers[i], manager => manager.Shutdown(reason));

    return errors;
}
```

매니저는 새 작업을 받기 전에 공통 함수로 수명 토큰과 상태를 확인한다.

```csharp
// Client/Assets/Script/Managers/Base/ManagerBase.cs
protected void ThrowIfWorkUnavailableInternal()
{
    LifetimeToken.ThrowIfCancellationRequested();

    if (State != ManagerState.Ready)
        throw new InvalidOperationException($"{Name} cannot accept work from {State}.");
}

protected bool CanAcceptWorkInternal()
{
    return State == ManagerState.Ready && !LifetimeToken.IsCancellationRequested;
}
```

## 이력

- 2026-09-09 `ManagerHost`를 추가했다. 매니저 콜백을 `OnInitializeAsync`와 `OnShutdown` 두 개로 줄이고 상태, 수명 토큰, 역순 종료를 도입했다([`8673dbc0`](https://github.com/osy9611/ProjectT/commit/8673dbc0)).
- 2026-09-20 `ManagerContext`와 필드 캐시를 지우고 `GetManager<T>`로 통일했다. 조회 기준을 매니저 단위 Ready로 바꿨다([`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1)).
- 2026-10-17 매니저 접근자와 등록 목록을 `Global.Managers.cs`로 나눴다([`25f7b303`](https://github.com/osy9611/ProjectT/commit/25f7b303)).
- 2026-10-18 쓰지 않는 Costume·로컬 저장 매니저와 매니저 훅 3종을 지웠다. 매니저는 9개, 프레임 콜백은 `Update`와 `Pause`만 남았다([`dfceb73a`](https://github.com/osy9611/ProjectT/commit/dfceb73a), [`a671c180`](https://github.com/osy9611/ProjectT/commit/a671c180)).
- 2026-10-18 `WhenReady`를 성공과 취소로만 끝내고, 초기화 오류는 `Global`에만 전달했다([`8b6dc913`](https://github.com/osy9611/ProjectT/commit/8b6dc913)).

## 검증과 남은 과제

`Tools/LifecycleTests`와 `Tools/NotificationTests`가 실제 `Global`, `ManagerHost`, `ManagerBase`를 컴파일해 검증한다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

초기화가 `OperationCanceledException` 하나로 실패하면 원래 스택을 복구할 수 없고, `Update`와 `Pause` 순회 루프는 따로 남아 있다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
