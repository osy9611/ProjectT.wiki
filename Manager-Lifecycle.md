# Manager Lifecycle

<aside>

`Global`이 소유하는 매니저들의 초기화·조회·종료 규칙을 `ManagerBase`/`ManagerHost`로 정리했다. 상태와 공유 종료 토큰을 도입해 등록 순서대로 초기화하고 역순으로 종료한다.

</aside>

### 개요

| 항목 | 내용 |
| --- | --- |
| 진입점 | `Global.GetManager<T>()`와 `Global.Resource`, `Global.Pool` 같은 정적 속성. 매니저를 인자로 넘기거나 필드에 캐싱하지 않는다 |
| 상태 | `ManagerState`: Created → Initializing → Ready → Stopping → Stopped / Failed |
| 초기화 | 등록 순서대로 하나씩 await한다. 앞서 Ready가 된 매니저는 초기화 도중에도 조회할 수 있다 |
| 종료 | 공유 lifetime 토큰을 먼저 취소한 뒤 시작한 매니저만 역순으로 `Shutdown`한다 |
| 전체 준비 | `Global.Instance.WhenReadyAsync(token)` |

### 기존 문제

- `Global`이 매니저를 필드에서 직접 `new`했고, 모든 매니저가 `OnEnter/OnLeave/OnAppStart/OnAppEnd/OnAppFocuse…` 9개 abstract 콜백을 빈 함수라도 구현해야 했다.
- 상태가 없어서 초기화가 끝났는지, 종료 중인지 구분할 수 없었다. 취소 개념도 없었다.
- 종료 순서가 일정하지 않았다. `OnLeave`는 역순으로 호출했지만 `OnAppEnd`는 생성 순서대로 호출했다.
- 데이터·로컬 저장소 로드를 `Forget()`으로 실행해서 실패를 받는 곳이 없었다.

### 현재 구조

| 구성 요소 | 역할 |
| --- | --- |
| `Global` | `[DefaultExecutionOrder(-10000)]` MonoBehaviour. Awake에서 `ManagerHost`를 만들고 매니저를 등록한 뒤 초기화를 시작한다. 중복 인스턴스는 스스로 파괴한다 |
| `ManagerHost` | 등록(타입 Dictionary + 실행 순서 List), 순차 초기화, 역순 종료, 공유 `WhenReady`, 프레임 콜백 전달 |
| `ManagerBase` | 매니저 상태와 `LifetimeToken`을 가진다. 구현은 `OnInitializeAsync(token)`과 `OnShutdown(reason)`만 재정의한다 |
| `ShutdownReason` | Normal / ApplicationExit / InitializationFailure |

등록 순서는 다음과 같다. 뒤에 등록된 매니저는 앞의 매니저에 의존할 수 있다.

```text
Input → Patch → Resource → Notification → ClientLocalStorage → Data → Pool → Scene → UI → Sound → Costume
```

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Initializing: InitializeAsync
    Initializing --> Ready: OnInitializeAsync 완료
    Initializing --> Stopping: 종료 요청 / 초기화 실패
    Ready --> Stopping: Shutdown
    Stopping --> Stopped
    Stopped --> [*]
```

`Failed`는 host 상태다. 초기화가 실패하면 host가 `InitializationFailure`로 스스로 종료하고 `Failed`가 된다.

### 핵심 계약·흐름

| 항목 | 계약 |
| --- | --- |
| 조회 | `GetManager<T>`는 해당 매니저가 Ready일 때만 반환한다. 미등록이거나 Ready가 아니면 `InvalidOperationException`을 던진다. host 전체 상태는 보지 않으므로, 초기화 중에도 앞서 Ready가 된 매니저는 조회된다 |
| 전체 준비 | `WhenReadyAsync`는 host의 공유 `UniTaskCompletionSource`를 기다린다. 종료되면 취소, 초기화가 실패하면 원래 예외로 끝난다. 호출자의 토큰 취소는 공유 Ready를 취소하지 않는다. 대기 후 재개 시점에 이미 종료됐으면 `OperationCanceledException`을 던진다 |
| `TryGetReady<T>` | host 전체가 Ready일 때만 성공한다 |
| 종료 순서 | host Stopping → lifetime 토큰 Cancel → `startedCount - 1`부터 역순 `Shutdown`. 매니저별 예외는 모아 두고 다음 매니저를 계속 종료한다 |
| 종료 중 조회 | 역순 종료라서 먼저 등록된 매니저는 아직 Ready다. 정리 작업에 필요한 의존 매니저는 `Global`로 조회한다. 이미 Stopping/Stopped인 매니저는 조회하지 않는다 |
| 새 작업 거부 | 조회 허용과 새 작업 허용은 따로 판단한다. 토큰이 취소된 뒤에는 리소스 로드·풀 대여를 시작하지 않는다(`ThrowIfWorkUnavailableInternal`, `LifetimeToken` 확인) |
| 매니저 종료 | `ManagerBase.Shutdown`은 `OnShutdown`이 실패해도 finally에서 RootObject를 파괴하고 Stopped가 된다 |
| 프레임 콜백 | Update/FixedUpdate/LateUpdate/Focus/Pause는 host가 Ready일 때만 전달한다. 순회 도중 종료되면 나머지 매니저는 건너뛴다 |
| 오류 보고 | 초기화 실패는 `Forget(LogException)` 경계에서 한 번, 종료 오류는 `Global.Shutdown`에서 `ShutdownErrors`를 한 번 보고한다 |

부팅과 종료 흐름:
1. `Awake` → `Init`: 중복 Global이면 파괴한다. `AfterSceneLoad`에서 Awake가 실행되지 않은 Global이 있으면 다시 부팅한다.
2. 매니저를 등록하고 `InitializeAsync(host).Forget(LogException)`을 실행한다. 초기화가 동기로 끝나는 매니저는 Awake 안에서 Ready가 된다.
3. 모두 Ready가 되면 현재 Focus·Pause 상태를 한 번 전달한다.
4. `OnApplicationQuit`(ApplicationExit) 또는 `OnDestroy`(Normal)에서 `Shutdown`을 호출한다. 두 번째 호출은 아무 일도 하지 않는다.

### 주요 코드

`ManagerHost`의 역순 종료. 토큰을 먼저 취소해서 새 작업을 막고, 시작한 매니저만 역순으로 정리한다.

```csharp
// Client/Assets/Script/Managers/Base/ManagerHost.cs
public void Shutdown(ShutdownReason reason = ShutdownReason.Normal)
{
    if (State == ManagerState.Stopping || State == ManagerState.Stopped || State == ManagerState.Failed)
        return;

    State = ManagerState.Stopping;

    try
    {
        lifetime.Cancel();
    }
    catch (Exception error)
    {
        shutdownErrors.Add(error);
    }

    for (int i = startedCount - 1; i >= 0; --i)
    {
        try
        {
            managers[i].Shutdown(reason);
        }
        catch (Exception error)
        {
            shutdownErrors.Add(new Exception($"{managers[i].Name} shutdown failed.", error));
        }
    }

    State = reason == ShutdownReason.InitializationFailure ? ManagerState.Failed : ManagerState.Stopped;
    // ...
}
```

조회와 전체 준비 대기. 조회는 매니저 단위 Ready, 대기는 host 전체 Ready를 기준으로 한다.

```csharp
// Client/Assets/Script/Common/Global.cs
public async UniTask WhenReadyAsync(CancellationToken cancellationToken = default)
{
    if (host == null)
        throw new InvalidOperationException("Global has not awakened.");

    await host.WhenReady.AttachExternalCancellation(cancellationToken);

    cancellationToken.ThrowIfCancellationRequested();

    if (!IsReady)
        throw new OperationCanceledException("Global stopped before the caller resumed.");
}

public static T GetManager<T>() where T : ManagerBase
{
    if (s_instance == null || s_instance.host == null)
        throw new InvalidOperationException("Global is not available.");

    return s_instance.host.GetInitialized<T>();
}
```

매니저 안에서 새 작업을 받기 전에 확인하는 공통 함수.

```csharp
// Client/Assets/Script/Managers/Base/ManagerBase.cs
protected void ThrowIfWorkUnavailableInternal()
{
    LifetimeToken.ThrowIfCancellationRequested();

    if (State != ManagerState.Ready)
        throw new InvalidOperationException($"{Name} cannot accept work from {State}.");
}
```

### 리팩토링 기록

- [`8673dbc0`](https://github.com/osy9611/ProjectT/commit/8673dbc06d8e2217e0a714d8e4a448e203401e42): `ManagerHost`를 추가했다. 매니저 콜백을 `OnInitializeAsync`/`OnShutdown` 두 개로 줄이고, 상태·lifetime 토큰·역순 종료를 도입했다.
- [`35a9613d`](https://github.com/osy9611/ProjectT/commit/35a9613df4086a9b4c0b1524d57d80ad5d6efe27): Global에 Ready 인스턴스 필드 캐시(`ReadyInstance`)를 두고 host 전체가 Ready일 때만 매니저를 반환하게 했다.
- [`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1275e3fb4f9864d67695eecf6137b856c): `ManagerContext`(`Context.Get<T>()`)와 필드 캐시를 제거하고 `GetManager<T>`로 통일했다. 조회 기준을 매니저 단위 Ready로 바꿔서 초기화 중 의존 매니저 조회와 종료 중 정리 작업을 같은 진입점으로 처리했다.
- 기각한 대안
  - 매니저를 인자로 넘기거나 필드에 캐싱: 접근 경로가 여러 개가 되고, 종료 순서 문제를 캐시로 우회하게 된다.
  - `SceneBase` 등에 매니저 기능을 다시 노출하는 전달용 API: 같은 기능의 진입점이 둘이 된다.
- 데이터 로드처럼 실패를 받을 곳이 없던 `Forget()`은 매니저의 `OnInitializeAsync` 안으로 옮겨서, 실패하면 host 초기화 실패로 전달되게 했다.

### 검증

- `Tools/LifecycleTests`: Unity 스텁 위에서 실제 `Global`/`ManagerHost`를 .NET으로 컴파일해 검증한다. 준비 전 Update 차단, 복수 대기, 역순 종료, 부분 초기화 실패 복구, 초기화 중 종료 후 늦은 완료가 Ready로 돌아가지 않음, 취소 콜백 예외, 개별 대기자 취소가 공유 Ready에 영향 없음 등을 포함한다. 최종 기록값은 246 통과다.
- 새로 보장한 순서는 이전 순서로 되돌렸을 때 테스트가 실패하는지 확인했다.

### 남은 과제

- 부팅 씬 구성 결정 (현재 Global은 `Test.unity`에만 배치)
- `Managers/*`의 catch 규칙 미적용 부분 정리
