# SceneManager

<aside>

Project J의 씬 관리를 확장성 있게 만드는 것을 목적으로 작업을 진행했다. 씬마다 `SceneBase`와 `ResourceScope`를 묶고, 전환 단계와 실패 시 롤백 순서를 고정했다.

</aside>

### 개요

- 씬 로직은 `SceneBase`를 상속해 작성한다. 상태는 Created → Entering → Prepared → Active → Stopped로 진행한다.
- 씬 경로는 `SceneData` 테이블(`Global.Table.SceneDataInfos`)에서 찾는다. Unity 6의 Addressable 씬 로딩 정책에 맞춘 구조다.
- Single 전환은 입력 차단 → 정지·풀 정리 → 언로드 → 새 Scope 생성·교체 → 로드 → 진입 → 활성 순서로 진행한다.
- 실패하면 Scope와 엔트리를 정리하고, 원래 오류와 정리 오류를 함께 전달한다.

### 기존 문제

- Project J는 씬 로딩, UI 관리, 플레이어·몬스터 로드 등 초기화가 한곳에 많아서 유지보수와 확장성이 떨어졌다.
- 씬을 전환할 때 이전 씬의 리소스가 해제되지 않아 메모리가 늘었다.
- 첫 개선판(`SceneBase` 상속, `OnTransitionTask`)은 다음 문제가 남아 있었다.
  - `OnEnter(float progress, ...)`, `SubScenes` 등 쓰지 않는 진입점이 있었다.
  - 전환 때 `ReleaseAllAsync()`로 `DontDestroy`가 아닌 리소스를 전부 해제했다. 씬 단위 소유 개념이 없었다.
  - 씬 정지, 풀 정리, 언로드, 리소스 해제의 순서가 계약으로 정해져 있지 않았고 실패 시 복구가 없었다.

### 현재 구조

| 구성 요소 | 역할 |
| --- | --- |
| `SceneManager` | 전환 진입점(`Transition`, `TransitionAsync`, `UnloadAdditiveAsync`), 조회(`GetScene<T>`, `HasScene<T>`, `CurrentScene`, `IsTransitioning`, `IsInputAllowed`, `PrevSceneName`), 전환 화면과 입력 차단 |
| `SceneEntry` | SceneManager 안의 타입별 엔트리. `Scene`, `Scope`, `Instance`(SceneInstance), `IsAddressable`, `IsAdditive` |
| `SceneBase` | 씬 컴포넌트. `LifetimeToken`과 `ResourceScope`를 받아 `OnInitialize` → `OnEnter` → `OnActivate` 순으로 호출된다. 정지할 때 `OnFinalize`가 호출된다 |
| `SceneTransitionView` | 전환 화면 Show/Hide |

```mermaid
flowchart LR
    A[입력 차단] --> B[전환 화면 표시]
    B --> C[씬 Stop + Pool.ClearScope]
    C --> D[임시 위젯·공간 음원 정리]
    D --> E[임시 씬 활성화 후 이전 씬 언로드]
    E --> F[새 Scope 생성·설정, 이전 Scope Dispose, UnloadUnusedAssets]
    F --> G[씬 로드]
    G --> H[AddComponent T → EnterAsync]
    H --> I[전환 화면 숨김 → Activate]
```

### 핵심 계약·흐름

| 항목 | 계약 |
| --- | --- |
| 전환 조건 | 매니저가 Ready이고 전환 중이 아니어야 한다. 이미 Active인 같은 타입은 거부한다. Additive는 같은 타입이 등록돼 있으면 거부하고, Active인 주 씬이 있어야 한다 |
| 부트 씬 | Single이고 등록된 씬이 없으며 현재 활성 씬과 이름이 같으면(대소문자 무시, 또는 이름이 비었으면) 다시 로드하지 않는다. `SceneRoot` 아래 새 GameObject에 `T`를 붙이고, 현재 씬 Scope(`Global.Resource.SceneScope`)를 이어받는다 |
| 씬 Scope | Single 전환은 이전 씬 언로드가 끝난 뒤 새 Scope를 만들어 `Resource.SetSceneScope`로 교체한다. 이어서 이전 씬 엔트리의 Scope와 이전 씬 Scope를 Dispose하고 `UnloadUnusedAssetsAsync`를 기다린다. Additive 씬은 자기 Scope를 가지고, 언로드할 때 Dispose한다 |
| 정지 직후 풀 정리 | 씬 Scope는 언로드 뒤에 해제되므로, 그 사이 해당 Scope 풀의 객체가 동작하지 않도록 `Stop` 직후 `Pool.ClearScope`를 호출한다 |
| 조회 | `CurrentScene`, `GetScene<T>`, `HasScene<T>`는 Active인 씬만 본다. `OnUpdate`도 Active 씬에만, 전환 중이 아닐 때만 전달한다. `PrevSceneName`은 Single 전환 직전 주 씬의 타입 이름이다 |
| Stop | 토큰 Cancel → 진입했던 씬이면 `OnFinalize` → 코루틴 정지 → `SetActive(false)` → `Destroy`. 콜백 오류는 모아서 마지막에 던진다. 이미 Stopped면 무시한다 |
| 실패(언로드) | 이전 씬 언로드가 실패하면 Scope를 바꾸지 않는다. 이전 엔트리가 남아 다음 Single 전환이 언로드를 다시 시도한다 |
| 실패(로드 전) | 이전 Scope 반환이나 씬 로드에서 실패하면, Single은 이전 씬 Scope가 이미 반환되었으므로 새 빈 Scope를 씬 Scope로 설정한다. 이 전환용으로 만든 새 Scope는 Single·Additive 모두 Dispose한다 |
| 실패(로드 후) | 진입·활성화에서 실패하면 씬을 정지하고 풀을 정리한다. Additive는 엔트리를 닫아 언로드하고 Scope를 Dispose한다. Single은 정지된 엔트리를 남겨 다음 Single 전환이 언로드와 Scope 반환을 맡게 한다 |
| 종료 중 실패 | 종료 토큰이 취소됐으면 새 Scope를 만들거나 언로드를 시작하지 않고 매니저 종료 정리에 맡긴다 |
| 오류 전달 | 원래 오류와 정리 오류가 함께 있으면 `ErrorCollector.ThrowIfAny(error, errors)`가 원래 오류를 첫 번째로 둔 `AggregateException`을 던진다. 정리 오류가 없으면 원래 예외를 그대로 다시 던진다. `Transition`(콜백형)은 취소면 로그 없이 `Canceled`, 그 외 오류는 `Global.LogException`으로 한 번 보고하고 `Failure`를 전달한다 |
| 전환 종료 | finally에서 전환 플래그를 내리고, 종료 중이 아니면 전환 화면을 초기화하고 입력을 다시 허용한다 |

### 주요 코드

Single 전환의 단계. `TransitionInternalAsync`가 정지, 로드, 진입 단계를 차례로 호출한다. 정지와 풀 정리를 먼저 하고, 언로드가 끝난 뒤에 Scope를 교체·해제한다.

```csharp
// Client/Assets/Script/Managers/SceneManager.cs
// path가 null이면 활성 씬을 그대로 사용하므로 현재 씬 Scope를 이어받는다.
private async UniTask TransitionInternalAsync<T>(string path, LoadSceneMode mode, object[] data) where T : SceneBase
{
    if (mode == LoadSceneMode.Single)
        await StopScenesForSingleAsync();

    var entry = path == null
        ? new SceneEntry { Scope = Global.Resource.SceneScope }
        : await LoadEntryAsync(path, mode);

    await EnterEntryAsync<T>(entry, data);
}

private async UniTask StopScenesForSingleAsync()
{
    PrevSceneName = currentEntry?.Scene != null ? currentEntry.Scene.GetType().ToString() : PrevSceneName;

    StopScenes();

    // 씬 오브젝트를 참조한 UI와 씬 Scope 클립을 재생하는 공간 음원이 남지 않도록 언로드와 Scope 반환보다 먼저 정리한다.
    Global.UI.ClearTransientWidgets();
    Global.Sound.StopAllSpatialSounds();

    await UniTask.NextFrame(cancellationToken: LifetimeToken);
}
```

로드 단계와 로드 전 실패 처리. 이전 씬을 언로드한 뒤 새 Scope를 만들고, `ReleasePreviousScenesAsync`가 씬 Scope를 교체하고 이전 Scope를 반환한다.

```csharp
// Client/Assets/Script/Managers/SceneManager.cs
private async UniTask<SceneEntry> LoadEntryAsync(string path, LoadSceneMode mode)
{
    bool single = mode == LoadSceneMode.Single;

    if (single)
    {
        await UnloadPreviousScenesAsync();
        LifetimeToken.ThrowIfCancellationRequested();
    }

    var entry = new SceneEntry { Scope = Global.Resource.CreateScope(), IsAdditive = !single };

    try
    {
        if (single)
            await ReleasePreviousScenesAsync(entry.Scope);

        var handle = await Global.Resource.LoadSceneAsync(path, mode);
        entry.Instance = handle.Result;
        entry.IsAddressable = true;
    }
    // 종료 취소 중에는 새 Scope를 만들지 않고 매니저 종료 정리에 맡긴다.
    catch (Exception error) when (!LifetimeToken.IsCancellationRequested)
    {
        // 이전 씬 Scope는 이미 반환되었으므로 다음 전환이 사용할 빈 Scope로 교체한다.
        if (single)
            Global.Resource.SetSceneScope(Global.Resource.CreateScope());

        List<Exception> errors = null;
        ErrorCollector.Run(ref errors, entry.Scope, scope => scope.Dispose());
        ErrorCollector.ThrowIfAny(error, errors);
        throw;
    }

    return entry;
}
```

씬 정지와 해당 Scope 풀 정리.

```csharp
// Client/Assets/Script/Managers/SceneManager.cs
// 씬 Scope는 언로드 뒤에 해제되므로 그 사이 씬 Scope 풀에서 빌린 객체가 동작하지 않도록 정지 직후 풀을 정리한다.
private void StopEntryInternal(SceneEntry entry, ref List<Exception> errors)
{
    if (entry.Scene != null)
        ErrorCollector.Run(ref errors, entry.Scene, scene => scene.Stop());

    ErrorCollector.Run(ref errors, entry.Scope, scope => Global.Pool.ClearScope(scope));
}
```

`SceneBase` 진입. 매니저 토큰에 연결된 씬 토큰과 씬 Scope를 받는다.

```csharp
// Client/Assets/Script/Scene/SceneBase.cs
internal async UniTask EnterAsync(ResourceScope scope, CancellationToken token, params object[] data)
{
    if (State != SceneState.Created)
        throw new InvalidOperationException($"Scene is {State}.");

    ResourceScope = scope;
    lifetime = CancellationTokenSource.CreateLinkedTokenSource(token);
    LifetimeToken = lifetime.Token;
    State = SceneState.Entering;

    LifetimeToken.ThrowIfCancellationRequested();
    OnInitialize();
    LifetimeToken.ThrowIfCancellationRequested();

    await OnEnter(LifetimeToken, data).AttachExternalCancellation(LifetimeToken);

    LifetimeToken.ThrowIfCancellationRequested();
    State = SceneState.Prepared;
}
```

### 리팩토링 기록

- [`d1167faa`](https://github.com/osy9611/ProjectT/commit/d1167faabb739870c1a0771205651510f0be4f54): Unity 6의 Addressable 씬 로딩 방식 변경에 맞춰 `SceneData` 테이블에서 씬 경로를 찾도록 구조를 바꿨다.
- [`1006153e`](https://github.com/osy9611/ProjectT/commit/1006153e9c17a6527b1c6491e3defb255bb7e6aa): SceneManager와 SceneBase를 리팩토링했다. `SceneEntry`별 Scope, `SetSceneScope` 교체, SceneBase의 상태와 수명 토큰, 실패 시 Scope 롤백과 `AggregateException` 전달을 도입했다.
- [`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1275e3fb4f9864d67695eecf6137b856c): Scene·Resource·Pool 매니저를 함께 정리했다.
- [`b12b7512`](https://github.com/osy9611/ProjectT/commit/b12b75121d94d78a16b66263077f2f35c67f9dec): UI 리팩토링과 함께 Single 전환에서 임시 위젯을 언로드 전에 정리하도록 했다.
- [`61799bd4`](https://github.com/osy9611/ProjectT/commit/61799bd49a14800aec579e398f635968dfe5e023): Actor 통합 때 씬 정지 직후 해당 Scope의 풀을 정리하는 `StopEntryInternal`을 추가했다.
- [`c0c95bd8`](https://github.com/osy9611/ProjectT/commit/c0c95bd8766e2b0ae6f6791fd32566bb492bc58b) (10-13): 전환 처리를 단계별 함수(`StopScenesForSingleAsync`, `LoadEntryAsync`, `ReleasePreviousScenesAsync`, `EnterEntryAsync`)로 나누고 활성 씬 사용 조건을 명시했다.
- [`f23f29ca`](https://github.com/osy9611/ProjectT/commit/f23f29caed859252c2f76a4c2ac72c4cd5b395b3) (10-13): `HasScene`을 추가하고 전환 결과에 `Canceled`를 구분했다. SceneBase 훅을 protected로 바꾸고 `OnLoadingAnimEnd`, `OnExit`를 지웠다.
- [`4107515f`](https://github.com/osy9611/ProjectT/commit/4107515f374224603836ceb83f00e7c0ddb267ab) (10-18): 씬 언로드 실패를 버리지 않고 전파하도록 `ResourceManager.ReleaseScene`을 고쳤다.
- [`5c1d4f28`](https://github.com/osy9611/ProjectT/commit/5c1d4f28bbf3a32991edc0a711f0970db1be87f2) (10-18): `LoadEntryAsync`와 `EnterEntryAsync`의 손 오류 합치기를 `ErrorCollector.ThrowIfAny(primary, errors)`로 바꿨다.
- 제거한 것: `SubScenes`, `OnEnter(float progress)`. `Stopped` 이벤트와 `BindScene`은 Actor 통합 때, `OnLoadingAnimEnd`와 `OnExit`은 `f23f29ca`에서 제거했다.
- 결정과 이유
  - **언로드 후 Scope 해제**: 씬 오브젝트가 살아 있는 동안 원본 에셋이 해제되지 않게 한다. 대신 그 사이 풀 객체가 동작하지 않도록 정지 직후 `ClearScope`로 대여를 막는다.
  - **SceneBase에 매니저 기능을 다시 노출하지 않음**: 풀·리소스는 사용 지점에서 `Global.Pool`, `Global.Resource`로 직접 호출하고, 씬은 `ResourceScope`와 `LifetimeToken`만 제공한다.

### 검증

- `Tools/LifecycleTests`의 씬 시나리오: 전환 순서, 실패 롤백, 종료 중 전환, Additive 언로드, 콜백형 전환의 `Canceled` 보고, 씬 배치 Actor의 정지~언로드 계약. main `e6847f1d`에서 LifecycleTests는 PASS 252, FAIL 0이다.
- Unity Test Runner: `ProjectTSamplePlayModeTests.P0FeatureSample`이 FeatureSample 씬에서 전환 거부와 `OnEnter` 실패 경로를 포함해 `pass=103 fail=0`을 단언한다(현재 기준선). 테스트 목록은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

### 남은 과제

- `EnterEntryAsync`가 `scenes.Add`를 GameObject 생성 뒤에 해서 catch에 `ContainsKey` 분기가 생겼다. `SceneEntry.IsAddressable`은 `Instance`에서 알 수 있는 값이다.
- 콜백형 `Transition<T>`과 `eSceneTransitionResult`가 `TransitionAsync`와 함께 공개 진입점을 둘로 만든다. `PrevSceneName`은 샘플 라벨에만 쓰인다. 공개 API 변경이다.
- `ResolvePath`는 `Global.Table`을 읽는데 테이블 로드는 `TitleScene.OnEnter`가 한다. 테이블이 있어야 씬 이름 전환이 된다는 전제가 한 씬 구현에 숨어 있다.
- Title·Download 씬 버튼의 씬 이동 진입점이 테스트 클래스(`Test.cs`)에 있다.

자세한 근거는 [Open-Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)의 "씬과 코어"에 있다.
