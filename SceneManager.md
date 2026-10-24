# SceneManager

`SceneManager`는 씬마다 `SceneBase` 컴포넌트와 `ResourceScope`를 묶어 전환한다. 전환은 한 번에 하나만 진행하고, 진행 중에는 입력을 막는다. Single 전환은 이전 씬을 정지하고 그 씬 Scope의 풀을 정리한 뒤 언로드하고, 언로드가 끝난 다음에 씬 Scope를 교체한다.

이 페이지는 씬 전환의 설계 이유와 호출자가 알아야 할 계약을 요약한다. 공개 진입점, 전환 단계, 시작 씬 재사용, 씬 정지, 콜백형 `Transition`의 정본은 [구조 문서의 Scene](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#scene)이다. 씬 정지 직후의 풀 정리는 [Actor 생명주기 문서의 씬 Scope 풀은 씬 정지 직후 정리된다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#씬-scope-풀은-씬-정지-직후-정리된다)에 있다.

## 이전 구조는 씬 초기화가 한곳에 몰리고 씬 단위 소유가 없었다

- Project J는 씬 로딩, UI 관리, 플레이어·몬스터 로드 같은 초기화가 한곳에 몰려 있어 유지보수와 확장이 어려웠다. 씬을 바꿔도 이전 씬의 리소스가 해제되지 않아 메모리가 늘었다.
- 첫 개선판은 `SceneBase` 상속을 도입했지만, 전환 때 `ReleaseAllAsync()`로 `DontDestroy`가 아닌 리소스를 전부 해제할 뿐 씬 단위 소유 개념이 없었다.
- `OnEnter(float progress, ...)`, `SubScenes`처럼 쓰지 않는 진입점이 남아 있었다.
- 씬 정지, 풀 정리, 언로드, 리소스 해제의 순서가 정해져 있지 않았고, 실패하면 복구하지 않았다.

## 씬마다 SceneBase와 ResourceScope를 SceneEntry 하나로 묶는다

| 구성 요소 | 책임 |
| --- | --- |
| `SceneManager` | 전환과 조회의 공개 진입점이다. 씬 타입별 `SceneEntry`, 현재 주 씬, 전환 화면, 입력 차단을 관리한다 |
| `SceneEntry` | `SceneManager` 내부 클래스다. 씬 컴포넌트(`Scene`), 씬 Scope(`Scope`), Addressables 씬 핸들(`Instance`), Additive 여부를 묶는다 |
| `SceneBase` | 씬 로직의 기반 컴포넌트다. 진입할 때 씬 Scope와 매니저 수명 토큰에 연결된 씬 수명 토큰을 받는다 |
| `SceneTransitionView` | 전환 화면이다. 맨 위 오버레이 캔버스를 페이드로 보이고 숨기며, 보이는 동안 레이캐스트를 막는다 |

씬 컴포넌트는 `SceneRoot` 아래 새 GameObject에 붙는다. 씬 경로는 `Global.Table.SceneDataInfos`에서 찾는다. `SceneBase`의 상태는 다음 순서로 진행하고, 어느 상태에서든 `Stop`으로 `Stopped`가 된다.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Entering: EnterAsync, OnInitialize, OnEnter
    Entering --> Prepared
    Prepared --> Active: Activate, OnActivate
    Created --> Stopped: Stop
    Entering --> Stopped: Stop, OnFinalize
    Prepared --> Stopped: Stop, OnFinalize
    Active --> Stopped: Stop, OnFinalize
```

## Single 전환은 정지, 언로드, Scope 교체, 로드, 진입 순서로 진행한다

아래 그림은 `TransitionAsync<T>`의 Single 전환을 `SceneManager` 코드의 호출 순서대로 그렸다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다. 각 상자 아래 줄의 꼬리표는 검증 절 표의 꼬리표 열과 같고, 그 단계나 분기를 검사하는 시나리오를 가리킨다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    S1["요청 검사<br/>overlap · bad-target"]
    S2["입력 차단, 전환 화면 표시<br/>show-fail"]
    S3["이전 씬 정지, 씬 풀 정리<br/>pool · stop-fail"]
    S4["임시 위젯, 공간 음원 정리<br/>widgets"]
    S5["언로드, Scope 교체, 에셋 정리<br/>sweep"]
    S6["새 씬 로드<br/>load-fail"]
    S7["진입, 화면 숨김, 활성화<br/>primary-fail"]
    S8["입력 허용, 완료<br/>order"]
    F1["거부<br/>현재 씬은 그대로"]
    F2["전환 화면 실패<br/>이전 씬 유지, 입력 허용"]
    F6["네이티브 로드 실패<br/>빈 Scope로 교체 후 예외"]
    F7["진입·활성화 실패<br/>새 씬 정지, 다음 전환이 복구"]
    X["어느 단계에서든 매니저 종료<br/>취소로 끝나고 새 Scope와 언로드를 시작하지 않는다<br/>late-load · late-enter · late-hide · canceled"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
    S1 -.-> F1
    S2 -.-> F2
    S6 -.-> F6
    S7 -.-> F7
    S8 ~~~ X

    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#444441
    classDef step fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef fail fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef stop fill:#FFFFFF,stroke:#5F5E5A,color:#444441,stroke-dasharray:5 4
    class S1,S8 edge
    class S2,S3,S4,S5,S6,S7 step
    class F1,F2,F6,F7 fail
    class X stop
```

그림에 담지 않은 조건은 다음과 같다.

- 요청 검사는 입력 차단보다 먼저 끝난다. 매니저가 Ready가 아니거나 전환 중이면, 또는 대상 타입·모드·테이블 키가 맞지 않으면 아무것도 바꾸지 않는다.
- 실패한 분기도 마지막의 `ResetView`와 입력 허용은 거친다. 종료 중일 때만 건너뛴다.
- 시작 씬처럼 이미 로드된 활성 씬을 첫 Single 전환의 대상으로 쓰면 언로드부터 로드까지 건너뛰고 현재 씬 Scope를 이어받는다(`bootstrap`).

Additive 전환은 이전 씬 정지부터 미사용 에셋 정리까지 없이 자기 Scope를 새로 만들어 로드하고, 현재 주 씬은 바꾸지 않는다. `UnloadAdditiveAsync<T>`는 입력을 막은 채 그 씬을 정지하고 풀을 정리한 뒤, 한 프레임 뒤 언로드하고 Scope를 해제한다. 매니저 종료(`OnShutdown`)는 모든 씬을 정지하고 풀을 정리한다.

## 호출자는 전환을 하나씩 요청하고 Active인 씬만 조회한다

- 전환은 `TransitionAsync<T>(resourceName, mode, data)`나 콜백형 `Transition<T>`로, Additive 씬 언로드는 `UnloadAdditiveAsync<T>`로 요청한다. `resourceName`은 `SceneData` 테이블 키다.
- 전환 중에 다른 전환이나 언로드를 요청하면 `InvalidOperationException`을 던지고, 진행 중인 전환은 그대로 끝난다. `IsTransitioning`으로 확인할 수 있다.
- Single은 이미 Active인 같은 타입을, Additive는 이미 등록된 같은 타입을 거부한다. Additive는 Active인 주 씬이 있어야 한다.
- 거부된 요청은 현재 씬을 정지하지 않는다. 검사가 입력 차단과 씬 정지보다 먼저 끝나기 때문이다.
- 전환 중에는 `IsInputAllowed`가 false이고 UI와 `Global.Input`의 입력이 막힌다.
- `CurrentScene`은 Active인 주 씬을, `GetScene<T>`와 `HasScene<T>`는 Active인 씬만 반환한다. 진입 중이거나 정지된 씬은 조회되지 않는다. 씬의 `OnUpdate`도 전환 중이 아닐 때 Active인 씬에만 전달된다.
- 씬 구현은 `OnInitialize`와 `OnFinalize`를 반드시 구현하고, 필요하면 `OnEnter`, `OnActivate`, `OnUpdate`를 재정의한다. 비동기 작업은 `OnEnter`가 받는 토큰이나 `LifetimeToken`으로 취소한다. 이 토큰은 씬이 정지하거나 매니저가 종료되면 취소된다.
- `OnFinalize`는 진입을 시작한 씬이 정지할 때 한 번 호출된다. 진입 전에 정지한 씬에는 호출되지 않는다.
- 씬 수명 리소스와 Actor는 씬 Scope로 로드·대여한다. 씬이 정지하면 씬 Scope 풀의 Actor는 반납·파괴되고, 앱 Scope 풀의 Actor는 남는다.
- 전환이 실패하면 `TransitionAsync`는 예외를 던지고 입력은 다시 허용된다. 이번 전환에서 만든 Scope와 엔트리는 정리되고, 진입에 실패한 Single 씬은 정지된 채 남아 다음 Single 전환이 정리한다.

콜백형 `Transition`의 결과 전달, 시작 씬 재사용 조건, 씬 정지 단계의 오류 처리는 [구조 문서의 Scene](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#scene)을 따른다.

## 언로드가 끝난 뒤 Scope를 해제하고 그 사이 풀은 정지 직후 닫는다

- **이전 씬을 언로드한 뒤에 Scope를 해제한다.** 씬 오브젝트가 살아 있는 동안 그 씬이 쓰는 원본 에셋이 해제되지 않게 하기 위해서다. 대신 정지부터 언로드까지 씬 Scope 풀의 Actor가 입력과 프레임 처리를 계속하지 않도록 정지 직후 `ClearScope`로 그 Scope의 풀을 정리하고 새 대여를 막는다.
- **씬 오브젝트를 참조하는 UI와 공간 음원은 언로드 전에 정리한다.** 언로드 뒤에 남으면 파괴된 오브젝트나 해제된 클립을 참조한다. Additive 전환은 주 씬이 남으므로 정리하지 않는다.
- **소유는 씬 Scope로 정한다.** `DontDestroy`가 아닌 리소스를 전부 해제하던 방식을 버리고, 씬마다 Scope를 두어 그 씬이 소유한 리소스만 해제한다. 앱 Scope가 함께 소유한 리소스는 남는다.
- **실패하면 이번 전환에서 만든 것만 되돌린다.** Single 전환이 로드에서 실패하면 이전 씬 Scope는 이미 해제됐으므로 빈 Scope를 씬 Scope로 지정해 다음 전환이 쓸 수 있게 한다. 진입이나 활성화에서 실패한 Single 씬은 정지된 엔트리로 남겨 다음 Single 전환이 언로드와 Scope 해제를 맡는다. 매니저가 종료 중이면 새 Scope를 만들거나 언로드를 시작하지 않고 종료 정리에 맡긴다.
- **`SceneBase`에 매니저 기능을 다시 노출하지 않는다.** 씬은 `ResourceScope`와 수명 토큰만 제공하고, 풀과 리소스는 사용 지점에서 `Global.Pool`, `Global.Resource`로 직접 호출한다. 씬 기반 클래스에 전달용 함수를 두는 방식은 버렸다.
- **씬 경로는 테이블에서 찾는다.** Unity 6의 Addressables 씬 로딩 방식에 맞춰 씬 이름 대신 `SceneData` 테이블 키로 경로를 찾는다.
- **쓰지 않는 진입점을 지웠다.** `OnEnter(float progress, ...)`와 `SubScenes`를 지웠고, `Stopped` 이벤트와 `BindScene`은 Actor 통합 때 지웠다.

## SceneTests와 SceneContractTests가 전환 순서와 실패 정리를 검사한다

콘솔 테스트 `LifecycleTests`의 `SceneTests`와 `SceneContractTests`는 제품의 `SceneManager`, `SceneBase`, `ResourceManager`, `PoolManager`를 그대로 컴파일하고, `SceneTransitionView`, UI·Sound·Data 매니저, Addressables와 Unity 씬 로드를 스텁으로 바꿔 실행한다. 주요 시나리오는 다음과 같다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `order` | `contract: show, initialize, prepare, hide, ready, input and completion are ordered` | 전환 화면 표시, 진입, 숨김, 활성화, 입력 허용, 완료 통지가 정해진 순서로 일어난다 |
| `pool` | `scenes: single transition returns scene pool objects at stop before unload and scope disposal` | Single 전환이 언로드와 Scope 해제 전, 정지 직후에 씬 Scope 풀 객체를 반납한다 |
| `stop-fail` | `scenes: stop failure and scene pool cleanup failure both reach the close boundary` | 정지 실패와 풀 정리 실패가 함께 씬 종료 경계로 전달된다 |
| `widgets` | `scenes: only single transitions clear transient widgets and spatial sounds` | 임시 위젯과 공간 음원은 Single 전환에서만 정리한다 |
| `sweep` | `scenes: scene resources released and sweep completed before next load` | 이전 씬 리소스 해제와 미사용 에셋 정리가 다음 씬 로드 전에 끝난다 |
| `overlap` | `scenes: overlapping requests rejected; original transition remains intact` | 겹친 요청은 거부되고 진행 중인 전환은 그대로 끝난다 |
| `bad-target` | `scenes: bad target does not stop active scene` | 잘못된 대상 요청이 현재 씬을 정지하지 않는다 |
| `show-fail` | `contract: failed presentation does not stop primary and releases input lock` | 전환 화면 실패가 주 씬을 정지하지 않고 입력 차단을 푼다 |
| `load-fail` | `scenes: native load failure leaves holding scene after old ownership is released` | 로드 실패 시 이전 소유는 해제되고 임시 씬이 남는다 |
| `primary-fail` | `scenes: failed primary initialization stays tracked and next single recovers` | 진입에 실패한 주 씬은 등록된 채 남고 다음 Single 전환이 복구한다 |
| `late-load` | `scenes: native load finishing after shutdown is unloaded without scene initialization` | 종료 뒤 늦게 끝난 로드는 씬을 초기화하지 않고 언로드된다 |
| `late-enter` | `scenes: late OnEnter completion after shutdown cannot initialize or become active` | 종료 뒤 늦게 끝난 `OnEnter`는 씬을 활성화하지 못한다 |
| `late-hide` | `contract: shutdown during presentation cannot activate after late hide` | 전환 화면 도중 종료되면 늦게 끝난 숨김 뒤에도 활성화하지 않는다 |
| `canceled` | `scenes: completion reports shutdown cancellation as Canceled` | 콜백형 `Transition`이 종료로 인한 취소를 Canceled로 전달한다 |
| `bootstrap` | `scenes: bootstrap binding retains local assets until first replacement` | 시작 씬을 재사용하면 첫 교체 전까지 현재 씬 Scope의 에셋이 남는다 |
| `additive-dup` | `scenes: additive requires primary and rejects duplicate type` | Additive는 주 씬이 필요하고 같은 타입을 거부한다 |
| `additive-scope` | `scenes: additive scope unloads independently and type can be loaded again` | Additive 씬은 자기 Scope와 함께 따로 언로드되고 다시 로드할 수 있다 |
| `additive-fail` | `scenes: failed additive initialization unloads native scene and returns scope` | 진입에 실패한 Additive 씬은 언로드되고 Scope가 해제된다 |
| `update` | `scenes: update reaches primary and additive only while active` | `OnUpdate`는 Active인 주 씬과 Additive 씬에만 전달된다 |

Unity에서는 `ProjectTSamplePlayModeTests.P0FeatureSample`의 `scene` 검사 그룹이 실제 씬에서 Single·Additive 전환과 Additive 언로드, 앱 Scope Actor 유지와 씬 Scope Actor 해제, 겹친 요청 거부, 진입 실패 보고를 확인한다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 전환 단계, Scope 교체, 씬 정지는 각각 한 함수에 있다

`SceneManager.TransitionInternalAsync()`는 Single 정지, 로드, 진입을 차례로 부른다.

```csharp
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
```

`SceneManager.ReleasePreviousScenesAsync()`는 이전 씬 언로드가 끝난 뒤 새 Scope를 씬 Scope로 지정하고 이전 Scope를 해제한다.

```csharp
private async UniTask ReleasePreviousScenesAsync(ResourceScope nextScope)
{
    var previousScope = Global.Resource.SceneScope;
    var previousScenes = new List<SceneEntry>(scenes.Values);

    scenes.Clear();
    currentEntry = null;
    Global.Resource.SetSceneScope(nextScope);

    List<Exception> errors = null;
    foreach (var previous in previousScenes)
    {
        ErrorCollector.Run(ref errors, previous.Scope, scope => scope.Dispose());
    }

    ErrorCollector.Run(ref errors, previousScope, scope => scope.Dispose());
    ErrorCollector.ThrowIfAny(errors);

    await Global.Resource.UnloadUnusedAssetsAsync();
}
```

`SceneManager.StopEntryInternal()`은 모든 씬 종료 경로에서 씬 정지 직후 그 Scope의 풀을 정리한다.

```csharp
// 씬 Scope는 언로드 뒤에 해제되므로 그 사이 씬 Scope 풀에서 빌린 객체가 동작하지 않도록 정지 직후 풀을 정리한다.
private void StopEntryInternal(SceneEntry entry, ref List<Exception> errors)
{
    if (entry.Scene != null)
        ErrorCollector.Run(ref errors, entry.Scene, scene => scene.Stop());

    ErrorCollector.Run(ref errors, entry.Scope, scope => Global.Pool.ClearScope(scope));
}
```
