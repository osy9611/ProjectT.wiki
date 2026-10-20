# Manager Lifecycle

<aside>

`Global`이 소유하는 매니저 9개의 초기화·조회·종료 규칙을 `ManagerBase`/`ManagerHost`로 정리했다. 등록 순서대로 초기화하고 역순으로 종료하며, 매니저 단위 Ready 상태와 공유 종료 토큰으로 조회와 새 작업 허용을 나눈다.

</aside>

### 개요

| 항목 | 내용 |
| --- | --- |
| 진입점 | `Global.GetManager<T>()`와 `Global.Resource`, `Global.Pool` 같은 정적 속성. 매니저를 인자로 넘기거나 필드에 캐싱하지 않는다 |
| 상태 | `ManagerState`: Created → Initializing → Ready → Stopping → Stopped / Failed |
| 초기화 | 등록 순서대로 하나씩 await한다. 앞서 Ready가 된 매니저는 초기화 도중에도 조회할 수 있다 |
| 종료 | 공유 lifetime 토큰을 먼저 취소한 뒤 시작한 매니저만 역순으로 `Shutdown`한다. 매니저별 오류는 모아서 `AggregateException`으로 던진다 |
| 전체 준비 | `Global.WhenReadyAsync(token)` (static). `Global`이 아직 없으면 생길 때까지 기다린다 |
| 프레임 콜백 | `Update`와 `Pause` 두 개 |

### 기존 문제

- `Global`이 매니저를 필드에서 직접 `new`했고, 모든 매니저가 `OnEnter/OnLeave/OnAppStart/OnAppEnd/OnAppFocuse…` 9개 abstract 콜백을 빈 함수라도 구현해야 했다.
- 상태가 없어서 초기화가 끝났는지, 종료 중인지 구분할 수 없었다. 취소 개념도 없었다.
- 종료 순서가 일정하지 않았다. `OnLeave`는 역순으로 호출했지만 `OnAppEnd`는 생성 순서대로 호출했다.
- 데이터·로컬 저장소 로드를 `Forget()`으로 실행해서 실패를 받는 곳이 없었다.

### 현재 구조

| 구성 요소 | 파일 | 역할 |
| --- | --- | --- |
| `Global` | `Common/Global.cs` | `[DefaultExecutionOrder(-10000)]` 싱글턴 MonoBehaviour. Unity 콜백을 host에 전달하고, 조회·대기 API와 로그 진입점을 제공한다. 중복 인스턴스는 스스로 파괴한다 |
| `Global` (partial) | `Common/Global.Managers.cs` | 매니저 접근자 9개, `Table`, 등록 목록 `RegisterManagers` |
| `ManagerHost` | `Managers/Base/ManagerHost.cs` | 등록(타입 Dictionary + 실행 순서 List), 순차 초기화, 역순 종료, 공유 `WhenReady`, `Update`·`Pause` 전달 |
| `ManagerBase` | `Managers/Base/ManagerBase.cs` | 매니저 상태와 `LifetimeToken`, 루트 오브젝트를 가진다. 구현은 `OnInitializeAsync(token)`과 `OnShutdown(reason)`을 재정의한다 |
| `ShutdownReason` | `Managers/Base/ManagerBase.cs` | Normal / ApplicationExit / InitializationFailure. InitializationFailure는 host만 쓴다 |

`Global`은 `Test.unity`, `Sample/FeatureSample.unity`, `Sample/TurnBattleSample.unity` 세 씬에 배치되어 있다.

등록 순서는 다음과 같다. 이 순서가 초기화 순서이고, 그 역순이 종료 순서다. `Update`와 `Pause`도 등록 순서로 전달한다. 뒤에 등록된 매니저는 앞의 매니저에 의존할 수 있다.

```text
Input → Patch → Resource → Notification → Data → Pool → Scene → UI → Sound
```

`InputManager`는 동기로 초기화되고 맨 앞에 있어서 `Global.Awake` 안에서 Ready가 된다. 그래서 다른 오브젝트의 `Awake`·`OnEnable`에서 별도 대기 없이 `Global.Input`을 쓸 수 있다.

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

`Failed`는 host 상태다. 초기화가 실패하면 host가 시작한 매니저를 `InitializationFailure`로 역순 종료하고 `Failed`가 된다.

**Global을 partial로 나눈 이유.** 테스트가 실제 `Global`을 컴파일하지 못한 원인은 접근자가 매니저 구체 타입 9종과 `DesignTable.DataMgr`를 반환 타입으로 이름 붙이는 컴파일 의존이었다. 그래서 접근자와 등록 목록만 `Global.Managers.cs`로 옮겼다. 테스트는 `Global.cs`만 실물로 컴파일하고, 필요한 접근자와 등록은 테스트 쪽 partial로 제공한다. 공개 API, 초기화·종료 순서, 직렬화 필드는 바뀌지 않는다. Unity는 클래스 이름과 같은 파일(`Global.cs`)로 MonoScript를 연결하므로 partial 파일은 영향이 없다.

- 기각: 등록 목록을 별도 static 클래스로 옮기는 안. 파일만 늘고 접근자의 컴파일 의존이 남는다.
- 기각: internal host 주입 API를 추가하는 안. 컴파일 의존이 남고, 제품 코드에 테스트 전용 진입점이 생긴다.

### 핵심 계약·흐름

| 항목 | 계약 |
| --- | --- |
| 조회 | `GetManager<T>`는 해당 매니저가 Ready일 때만 반환한다(`ManagerHost.GetReadyManager<T>`). `Global`이 없거나, 미등록이거나, Ready가 아니면 `InvalidOperationException`을 던진다. host 전체 상태는 보지 않으므로 초기화 중에도 앞서 Ready가 된 매니저는 조회된다 |
| 전체 상태 | `Global.State`와 `Global.IsReady`는 host 전체 상태다. `IsReady`는 9개가 모두 Ready일 때만 true다 |
| 전체 준비 | `WhenReadyAsync`는 `Global`이 생길 때까지 기다린 뒤 host의 `WhenReady`를 기다린다. `WhenReady`는 성공이나 취소로만 끝난다. 호출자의 토큰 취소는 공유 Ready를 취소하지 않는다. 대기 후 host가 Ready가 아니면 `OperationCanceledException`을 던진다 |
| 초기화 실패 | 대기자에게 전달하지 않는다. 대기자마다 같은 오류를 다시 보고하지 않기 위해서다. 오류는 초기화를 시작한 `Global.InitializeAsync`에만 전달되고 `Forget(LogException)`이 한 번 보고한다. 정리 오류가 함께 났거나 원인이 취소 예외면 `AggregateException`으로 묶는다. UniTask가 취소 예외를 취소로 바꿔 메시지를 버리기 때문에 취소 예외도 감싼다 |
| 늦은 실패 | 초기화 중 종료된 뒤 늦게 실패한 매니저의 오류는 전달할 곳이 없어 `ManagerHost`의 `Forget(Global.LogException)`이 보고한다 |
| 종료 순서 | `StopManagersInternal`: host Stopping → lifetime 토큰 Cancel → `startedCount - 1`부터 역순 `Shutdown`. 각 단계의 예외는 `ErrorCollector.Run`으로 모으고 다음 매니저를 계속 종료한다 |
| 종료 오류 | `ManagerHost.Shutdown`은 모은 오류를 `ErrorCollector.ThrowIfAny`로 `AggregateException`으로 던지고, `Global.Shutdown`의 catch가 `LogException`으로 한 번 보고한다 |
| 종료 이유 | 외부에서 `Shutdown(ShutdownReason.InitializationFailure)`를 호출하면 `ArgumentException`이다 |
| 종료 중 조회 | 역순 종료라서 먼저 등록된 매니저는 아직 Ready다. 정리 작업에 필요한 의존 매니저는 `Global`로 조회한다. 이미 Stopping/Stopped인 매니저는 조회하지 않는다 |
| 매니저 종료 | `ManagerBase.Shutdown`은 `OnShutdown`이 실패해도 finally에서 RootObject를 파괴하고 Stopped가 된다 |
| 프레임 콜백 | `Update`와 `Pause`는 host가 Ready일 때만 전달한다. 순회 도중 종료되면 나머지 매니저는 건너뛴다 |

조회 허용과 새 작업 허용은 따로 판단한다. 토큰이 취소된 뒤에도 Ready 매니저는 조회되지만, 새 로드나 대여는 시작하지 않는다. `ManagerBase`가 검사 함수 세 개를 제공한다.

| 함수 | 허용 조건 | 쓰는 곳의 예 |
| --- | --- | --- |
| `ThrowIfWorkUnavailableInternal()` | 토큰 미취소 + Ready | `NotificationManager.Subscribe`, `PatchManager` 다운로드 |
| `ThrowIfWorkUnavailableDuringInitInternal()` | 토큰 미취소 + Initializing 또는 Ready | `ResourceManager.CreateScope`, `DataManager.GetTableDatas` |
| `CanAcceptWorkInternal()` | 토큰 미취소 + Ready를 bool로 반환 | `SoundManager.PlayAt`, `NotificationManager.Publish` 순회 |

부팅과 종료 흐름:
1. `Awake` → `Init`: 중복 Global이면 컴포넌트를 파괴한다. `AfterSceneLoad`에서 활성 Global마다 `Init`을 다시 호출하고, 이미 등록된 인스턴스는 바로 돌아온다.
2. `ErrorReporter`에 `FileErrorSink`를 지정하고 `DontDestroyOnLoad`를 호출한다.
3. `ManagerHost`를 만들고 `RegisterManagers(host)`를 동기로 실행한 뒤 `InitializeAsync().Forget(LogException)`을 실행한다. 초기화가 동기로 끝나는 매니저는 Awake 안에서 Ready가 된다.
4. 모두 Ready가 되면 현재 Pause 상태를 한 번 전달한다.
5. `OnApplicationQuit`(ApplicationExit) 또는 `OnDestroy`(Normal)에서 `Shutdown`을 호출한다. 두 번째 호출은 아무 일도 하지 않는다.

### 주요 코드

`ManagerHost`의 종료. 토큰을 먼저 취소해서 새 작업을 막고, 시작한 매니저만 역순으로 정리한 뒤 모은 오류를 던진다.

```csharp
// Client/Assets/Script/Managers/Base/ManagerHost.cs
public void Shutdown(ShutdownReason reason = ShutdownReason.Normal)
{
    if (reason == ShutdownReason.InitializationFailure)
        throw new ArgumentException("InitializationFailure is reserved for the host.", nameof(reason));

    if (State == ManagerState.Stopping || State == ManagerState.Stopped || State == ManagerState.Failed)
        return;

    var errors = StopManagersInternal(reason);
    State = ManagerState.Stopped;
    ready.TrySetCanceled();
    initialization.TrySetCanceled();
    lifetime.Dispose();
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

조회와 전체 준비 대기. 조회는 매니저 단위 Ready, 대기는 host 전체 Ready를 기준으로 한다.

```csharp
// Client/Assets/Script/Common/Global.cs
public static async UniTask WhenReadyAsync(CancellationToken cancellationToken = default)
{
    // Global보다 먼저 활성화된 호출자는 Global이 Awake할 때까지 기다린다.
    if (s_instance == null)
        await UniTask.WaitUntil(() => s_instance != null, cancellationToken: cancellationToken);

    await s_instance.host.WhenReady.AttachExternalCancellation(cancellationToken);

    cancellationToken.ThrowIfCancellationRequested();

    if (!IsReady)
        throw new OperationCanceledException("Global stopped before the caller resumed.");
}

public static T GetManager<T>() where T : ManagerBase
{
    if (s_instance == null)
        throw new InvalidOperationException("Global is not available.");

    return s_instance.host.GetReadyManager<T>();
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

protected void ThrowIfWorkUnavailableDuringInitInternal()
{
    LifetimeToken.ThrowIfCancellationRequested();

    if (State != ManagerState.Initializing && State != ManagerState.Ready)
        throw new InvalidOperationException($"{Name} cannot accept work from {State}.");
}

protected bool CanAcceptWorkInternal()
{
    return State == ManagerState.Ready && !LifetimeToken.IsCancellationRequested;
}
```

### 리팩토링 기록

- [`8673dbc0`](https://github.com/osy9611/ProjectT/commit/8673dbc06d8e2217e0a714d8e4a448e203401e42): `ManagerHost`를 추가했다. 매니저 콜백을 `OnInitializeAsync`/`OnShutdown` 두 개로 줄이고, 상태·lifetime 토큰·역순 종료를 도입했다.
- [`35a9613d`](https://github.com/osy9611/ProjectT/commit/35a9613df4086a9b4c0b1524d57d80ad5d6efe27): Global에 Ready 인스턴스 필드 캐시(`ReadyInstance`)를 두고 host 전체가 Ready일 때만 매니저를 반환하게 했다. (이후 변경: [`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1275e3fb4f9864d67695eecf6137b856c))
- [`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1275e3fb4f9864d67695eecf6137b856c): `ManagerContext`(`Context.Get<T>()`)와 필드 캐시를 제거하고 `GetManager<T>`로 통일했다. 조회 기준을 매니저 단위 Ready로 바꿔서 초기화 중 의존 매니저 조회와 종료 중 정리 작업을 같은 진입점으로 처리했다.
- [`3f65463d`](https://github.com/osy9611/ProjectT/commit/3f65463dd9507bcf7f9e93823d029c4ed76e7e24): `WhenReadyAsync`를 static으로 바꾸고, `Global`이 생기기 전에 호출해도 기다리게 했다.
- [`25f7b303`](https://github.com/osy9611/ProjectT/commit/25f7b303e57eb6717f666732008a538c8bf1121b) (10-17): 매니저 접근자와 등록 목록을 `Global.Managers.cs`로 분리했다.
- [`c6d3e487`](https://github.com/osy9611/ProjectT/commit/c6d3e48743ca912a2e6cefa597870e17857e6e6d), [`dfceb73a`](https://github.com/osy9611/ProjectT/commit/dfceb73ad0d34cb220b0a1eac4810bbf0d9d35eb) (10-18): 쓰지 않는 Costume 모듈과 ClientLocalStorage 저장 엔진을 지웠다. 등록 매니저가 11개에서 9개가 됐다.
- [`a671c180`](https://github.com/osy9611/ProjectT/commit/a671c180eb9c047c3fff5a5382104169ad12a8d5) (10-18): 프로덕션 override가 없는 `OnFixedUpdate`·`OnLateUpdate`·`OnAppFocus`와 host 루프, Global의 Unity 메시지를 지웠다. `Update`·`Pause`만 남았다.
- [`8b8103a6`](https://github.com/osy9611/ProjectT/commit/8b8103a63a97e34b4c637b28c9a882d1620d51c6) (10-18): host 전체 Ready를 기준으로 하던 `TryGetReady`를 지웠다. 두 호출처는 새 작업 허용 여부를 묻고 있었으므로 `Global.IsReady`로 바꿨다.
- [`a0a40780`](https://github.com/osy9611/ProjectT/commit/a0a40780cd9ee32af4c43dfae92840f34b3dd4d7) (10-18): host 종료 오류를 `AggregateException`으로 던지고 `Global.Shutdown`의 catch가 보고하게 했다.
- [`f39b4ada`](https://github.com/osy9611/ProjectT/commit/f39b4adaef90683ac890a555c458c9a1078e98f5) (10-18): 취소 예외로 인한 초기화 실패의 메시지를 `AggregateException`으로 감싸 보존하고, 종료 뒤 늦게 실패한 매니저 오류를 보고하게 했다.
- [`8b6dc913`](https://github.com/osy9611/ProjectT/commit/8b6dc913da74d6f69573421786a67d527f5d372f) (10-18): `WhenReady`를 성공·취소로만 끝내고 초기화 오류는 `Global`에만 전달하게 했다. 대기자 수만큼 같은 오류가 보고되던 문제를 없앴다.
- 기각한 대안
  - 매니저를 인자로 넘기거나 필드에 캐싱: 접근 경로가 여러 개가 되고, 종료 순서 문제를 캐시로 우회하게 된다.
  - `SceneBase` 등에 매니저 기능을 다시 노출하는 전달용 API: 같은 기능의 진입점이 둘이 된다.
- 데이터 로드처럼 실패를 받을 곳이 없던 `Forget()`은 매니저의 `OnInitializeAsync` 안으로 옮겨서, 실패하면 host 초기화 실패로 전달되게 했다.

### 검증

- `Tools/LifecycleTests`: `UseRealGlobal`로 실제 `Global.cs`·`ManagerHost`·`ManagerBase`를 Unity 스텁 위에서 .NET으로 컴파일해 검증한다. Global 생성 전 대기, 준비 전 Update 차단, 복수 대기, 역순 종료, 부분 초기화 실패 복구, 정리 오류 전달, 초기화 중 종료 후 늦은 완료가 Ready로 돌아가지 않음, 취소 콜백 예외, 외부의 InitializationFailure 종료 거부, 개별 대기자 취소가 공유 Ready에 영향 없음 등을 포함한다.
- 현재 기준선은 `Tools/run-tests.ps1`의 `ALL PASSED: 10 test runs`다. 실행 방법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.
- 새로 보장한 순서는 이전 순서로 되돌렸을 때 테스트가 실패하는지 확인했다.

### 남은 과제

- 초기화가 `OperationCanceledException` 하나로 실패하면 메시지는 보존하지만 원래 스택은 UniTask 특성상 복구할 수 없다.
- `ManagerHost`의 `Update`·`Pause` 루프 두 개는 합치지 않았다.
- `DataManager`에 같은 일을 하는 catch가 2개 있다. `Global.cs`의 `Log` 주석이 삭제된 "소켓 스레드"를 적고 있다.

전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
