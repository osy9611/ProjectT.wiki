# UI System

<aside>

Project J의 Scene·Popup·Element UI를 하나의 `UIBase`로 통합하고 `eUIContainerType`으로 분류했다. 리팩토링에서는 생성·표시·제거 수명과 스택 소유권을 `UIContainer` 한 곳에 모으고, 씬 전환·입력 포커스와의 연동을 정리했다. HUD는 위젯 분류가 아니라 레이어 루트이고, Actor가 빌리고 반납한다.

</aside>

### 개요

- 모든 UI는 `UIBase` 하나를 상속하고 `eUIContainerType`의 `System / Dynamic / Static` 중 하나로 분류한다. 분류는 프리팹의 직렬화 필드 `type`으로 정한다.
- 캔버스에는 레이어 루트 4개가 Static → HUD → Dynamic → System 순서로 있다. 뒤에 있는 루트가 앞에 그려진다. HUD 루트는 `GetHud`로 빌린 HUD만 붙는다.
- Static UI는 스택으로 관리하며 보이는 것은 최상단 하나다. 가려진 UI는 `OnHide`를 받고, 다시 보일 때 `OnShow`를 받는다.
- 같은 UI의 생성은 하나로 공유한다. 호출자가 취소하면 그 호출자의 대기만 끝난다.
- 씬이 바뀌면 System UI를 뺀 나머지 위젯을 정리한다. System UI는 앱 Scope로 로드해 씬 전환 뒤에도 남는다. HUD는 씬 전환과 관계없이 Actor가 반납할 때까지 남는다.
- 보이는 Static 최상단이 있으면 게임 입력을 막고 패드 선택 대상을 지정한다([Input System](https://github.com/osy9611/ProjectT/wiki/Input-System)).

### 기존 문제

**Project J**
- Scene, Popup, Element UI로 나뉘어 관리할 코드가 많고 유지보수가 어려웠다.
- UI가 Scene 단위로 구성되어 서로 종속적으로 연결되어 있었다. 특정 UI를 독립적으로 활성화하거나 재사용하기 어려웠다.

**리팩토링 전 ProjectT** (`b12b7512` 이전)
- 스택이 공개 필드 `List<UIBase> UIStack`이었고, `UIManager.RegisterStackUI`를 통해 외부에서 직접 등록했다.
- `CreatWidgetAsync`/`FindWiget` 같은 오타가 공개 API에 남아 있었다.
- 같은 UI를 동시에 비동기로 요청하면 각각 로드·생성했다. 취소 토큰과 종료 확인이 없었다.
- 모든 UI 프리팹을 `dontDestroy: true`로 로드해 씬이 바뀌어도 해제되지 않았다.
- `RemoveWidget`은 `OnHide`만 호출하고 목록에서 뺐다. 오브젝트 파괴와 이전 UI 복원은 하지 않았다.

### 현재 구조

| 구성 요소 | 책임 |
| --- | --- |
| `UIManager` | 공개 진입점(`Global.UI`). 위젯 생성·조회·제거, 씬 전환 정리, 입력 차단, HUD 대여와 프레임별 위치 갱신 |
| `UIContainer` (internal) | 위젯 저장소와 Static 스택 소유. 생성 공유(`PendingCreation`), 레이어 루트, 표시 순서, 이전 UI 복원, 포커스 갱신 |
| `UIBase` | `OnEnter/OnShow/OnHide/OnLeave` 훅, 필수 바인딩(`Bind<T>`/`Get<T>`), 패드 첫 선택 대상(`firstSelected`) |
| `ComHudAgent` | 월드 pivot을 따라가는 HUD. `Release()`로 반납 |
| `UISafeArea` | 노치·안전 영역을 패널 앵커로 적용 |
| `UIDefine` / `HudDefine` | `eUIType`·`eHudType` → Addressable 경로. 정의되지 않은 타입은 `ArgumentOutOfRangeException` |

```text
UIManager (Global.UI)
 ├─ huds : 대여 중인 ComHudAgent 목록
 └─ UIContainer
     ├─ 2DUICam, Canvas2D (CanvasGroup으로 입력 차단)
     │   ├─ Static   ← 스택, 최상단만 표시
     │   ├─ HUD      ← AppScope 풀에서 대여
     │   ├─ Dynamic
     │   └─ System   ← 앱 Scope, 씬 전환 후에도 유지
     ├─ uiDatas : eUIType → UIBase
     └─ pending : eUIType → PendingCreation (공유 생성)
```

**공개 API** (`Global.UI`)

| API | 설명 |
| --- | --- |
| `CreateWidget<T>(type)` / `CreateWidgetAsync<T>(type, cancelToken)` | 생성하거나 기존 인스턴스를 반환한다. 반환된 UI는 비활성이며 호출자가 `Show()`한다 |
| `FindWidget<T>(type)` | 등록된 UI를 반환한다. 없으면 null, 타입이 다르면 예외 |
| `RemoveWidget(type)` | 진행 중인 생성을 취소하고 등록된 UI를 파괴한다 |
| `ClearTransientWidgets()` | System을 뺀 위젯을 정리한다. SceneManager가 호출한다 |
| `SetInputAllowed(bool)` | 캔버스 `CanvasGroup`의 `interactable`·`blocksRaycasts`를 바꾼다 |
| `WidgetStack` / `TopWidget` | Static 스택의 읽기 전용 뷰와 최상단 |
| `GetHud<T>(type, pivotInfo)` / `GetHudAsync<T>(type, pivotInfo, cancelToken)` | HUD를 풀에서 빌려 pivot에 붙인다 |

### 분류별 사용법

| 분류 | 레이어 | 스택 | 씬 전환 | 프리팹 Scope |
| --- | --- | --- | --- | --- |
| Static | Static | 들어간다. 최상단만 보이고 포커스를 받는다 | 제거 | 씬 Scope |
| Dynamic | Dynamic | 들어가지 않는다. `Show()` 때 같은 레이어의 맨 앞으로 간다 | 제거 | 씬 Scope |
| System | System | 들어가지 않는다. `Show()` 때 같은 레이어의 맨 앞으로 간다 | 유지 | 씬 Scope + 등록 직전 앱 Scope 추가 |

- 열기는 `Global.UI.CreateWidget<T>(type).Show()`다. 비동기는 `CreateWidgetAsync`를 기다린 뒤 `Show()`한다. 이미 열린 UI에 `Show()`를 다시 호출하면 앞 순서만 갱신하고 `OnShow`는 실행하지 않는다.
- 닫기는 `Hide()`다. `Hide()`는 Static 최상단이었다면 이전 Static UI를 다시 보여 주고, `Hide(false)`는 스택에서 빼기만 한다. `Hide(false)` 뒤 아래 UI는 비활성 상태로 남고 포커스는 해제된다.
- 바인딩은 `OnEnter`에서 `Bind<T>(typeof(eEnum))`로 한다. enum 이름과 같은 이름의 자식(루트 포함)을 찾는다. enum 값은 0부터 연속이어야 하고, 하나라도 없으면 예외다. 같은 `T`를 두 번 바인딩해도 예외다. 조회는 `Get<T>(idx)`, `GetText`, `GetButton`이다.
- 패드 선택 대상은 마지막 선택, `firstSelected`, 상호작용 가능한 첫 자식 `Selectable` 순서로 정한다.
- 같은 타입을 동시에 `CreateWidgetAsync`로 요청하면 같은 인스턴스를 받는다. 호출자 취소는 그 호출자만 끝내고 공유 생성은 계속된다.
- 프리팹 루트는 활성 상태로 저장한다. 비활성 루트는 생성 전에 거절한다.

`Client/Assets/Script/Sample/SampleUI.cs`는 같은 스크립트를 세 분류의 프리팹에 함께 쓴다.

```csharp
protected override void OnEnter()
{
    Bind<Text>(typeof(eText));
    Bind<Button>(typeof(eButton));
    GetButton((int)eButton.CloseButton).onClick.AddListener(() => Hide());
    GetButton((int)eButton.NextButton).onClick.AddListener(OpenNextInternal);
    // ...
}

private void OpenNextInternal()
{
    Global.UI.CreateWidget<SampleUI>(UIDefine.eUIType.SampleStaticB).Show();
}
```

### 핵심 계약·흐름

| 단계 | 계약 |
| --- | --- |
| 생성 | 기존 인스턴스가 있으면 재사용한다. 새로 만든 UI는 비활성 상태이며 `OnEnter`(바인딩·초기화)가 성공한 뒤에 저장소에 등록한다. 실패하면 인스턴스를 파괴한다 |
| 동시 생성 | 같은 타입 요청은 `UniTaskCompletionSource` 결과를 공유한다. 동기 `CreateWidget`도 `PendingCreation`을 등록해 `OnEnter` 안에서 들어온 같은 타입 비동기 요청이 결과에 합류한다. 생성 중의 동기 `CreateWidget`과 잘못된 제네릭 타입 요청은 예외로 거절한다 |
| 실패 전달 | 대기자가 있으면 대기자에게만 전달한다. 모든 대기자가 취소한 뒤 생성이 실패하면 `Forget(Global.LogException)` 경계에서 한 번 보고한다 |
| 표시 | 표시 순서·스택·포커스를 `OnShow`보다 먼저 반영한다. `OnShow` 안에서 다른 UI를 열어도 나중에 연 UI가 앞에 남는다. 가려진 Static UI는 비활성화한 뒤 `OnHide`를 받는다. `OnShow`가 실패해도 UI는 스택 최상단에 남고, 이후 `Hide`나 씬 정리로 닫는다 |
| 닫기 | `Hide()`는 이전 Static UI에 `Show()`를 호출해 복원한다. 복원된 UI는 `OnShow`를 다시 받는다. `Hide(false)`는 복원하지 않는다 |
| 제거 | `RemoveWidget`, 외부 `Destroy`(`UIBase.OnDestroy`)는 등록과 스택을 정리하고, 현재 UI였다면 이전 UI를 복원한 뒤 `OnHide/OnLeave`를 실행한다 |
| 씬 전환 | SceneManager가 언로드 전에 `ClearTransientWidgets()`를 호출한다. 진행 중인 생성 요청은 System UI 요청까지 모두 취소하고, 이미 등록된 System UI만 남긴다. HUD는 건드리지 않는다 |
| 입력 차단 | `SetInputAllowed(false)`는 `CanvasGroup.interactable`과 `blocksRaycasts`를 끈다 |
| 포커스 | 보이는 Static 최상단이 생기거나 없어질 때만 `Global.Input.SetUIFocused`를 호출하고, 선택 대상을 옮긴다 |
| HUD | `GetHud`는 프리팹을 `AppScope`로 로드하고 컴포넌트를 확인한 뒤 풀에서 빌린다. `UIManager`가 프레임마다 위치를 갱신하고, 메인 카메라가 없는 프레임은 건너뛴다. 카메라 뒤의 대상은 숨긴다. 반납은 `ComHudAgent.Release()`로만 한다 |
| 종료 | 매니저 종료 토큰이 취소되면 새 생성을 거절한다. 종료 정리는 System UI까지 파괴하고 이전 화면을 복원하지 않는다. HUD는 분리만 하고, 분리된 HUD의 `Release()`는 아무것도 하지 않는다 |

### 주요 코드

같은 타입의 비동기 생성 공유 (`Client/Assets/Script/UGUI/UI/UIContainer.cs`)

```csharp
public async UniTask<T> CreateWidgetAsync<T>(UIDefine.eUIType type, string path, CancellationToken token) where T : UIBase
{
    EnsureAvailable();
    token.ThrowIfCancellationRequested();

    bool started = false;
    if (!pending.TryGetValue(type, out var creation))
    {
        var widget = FindWidget<T>(type);
        if (widget != null)
            return widget;

        creation = new PendingCreation(lifetimeToken);
        pending.Add(type, creation);
        started = true;
    }

    // 생성을 시작하기 전에 올려야 동기로 끝난 실패도 이 호출자에게 전달된다.
    creation.Waiters++;
    if (started)
        CreateWidgetInternalAsync<T>(type, path, creation).Forget(Global.LogException);

    try
    {
        // CompletionSource는 복수 대기를 지원한다. 호출자 취소는 공유 생성을 취소하지 않는다.
        var result = await creation.Completion.Task.AttachExternalCancellation(token);
        // ...
    }
    finally
    {
        creation.Waiters--;
    }
}
```

Static 스택 표시 (`Client/Assets/Script/UGUI/UI/UIContainer.cs`)

```csharp
internal void ShowWidget(UIBase widget)
{
    // ... 등록 확인

    // OnShow에서 다른 UI를 열 수 있으므로 표시 순서·이력·포커스를 먼저 반영해야 나중에 연 UI가 앞에 남는다.
    widget.BringToFrontInternal();
    widget.gameObject.SetActive(true);

    if (widget.Type == eUIContainerType.Static)
    {
        var previous = TopWidget;
        uiStack.Remove(widget);
        uiStack.Add(widget);

        var covered = previous != null && previous != widget ? previous : null;
        if (covered != null)
            covered.gameObject.SetActive(false);

        RefreshFocusInternal();

        // 가려진 UI도 숨김으로 보아 복원될 때 OnShow를 다시 받게 한다.
        if (covered != null)
            covered.HideInternal();
    }

    widget.ShowInternal();
}
```

HUD 대여 (`Client/Assets/Script/Managers/UIManager.cs`). HUD는 자주 생성·제거되므로 [Pool System](https://github.com/osy9611/ProjectT/wiki/Pool-System)에서 대여한다.

```csharp
public async UniTask<T> GetHudAsync<T>(HudDefine.eHudType type, PivotInfo pivotInfo, CancellationToken cancelToken = default) where T : ComHudAgent
{
    using (var linked = CancellationTokenSource.CreateLinkedTokenSource(LifetimeToken, cancelToken))
    {
        var original = await Global.Resource.LoadAndGetAsync<GameObject>(HudDefine.GetPath(type), linked.Token, Global.Resource.AppScope);
        return RentHudInternal<T>(original, pivotInfo);
    }
}

// 대여 전에 프리팹을 검사해야 실패 시 반납할 인스턴스가 생기지 않는다.
private T RentHudInternal<T>(GameObject original, PivotInfo pivotInfo) where T : ComHudAgent
{
    if (original.GetComponent<T>() == null)
        throw new InvalidOperationException($"HUD prefab has no {typeof(T).Name}.");

    var hud = Global.Pool.Get(original, uiContainer.HudRoot, Global.Resource.AppScope).GetComponent<T>();
    hud.AttachInternal(pivotInfo);
    huds.Add(hud);

    // 다음 갱신까지 풀에서 꺼낸 위치에 한 프레임 보이지 않도록 바로 배치한다.
    var worldCamera = Camera.main;
    if (worldCamera != null)
        hud.UpdatePositionInternal(worldCamera, uiContainer.HudRoot, uiContainer.UICamera);

    return hud;
}
```

HUD 반납 (`Client/Assets/Script/UGUI/HUD/ComHudAgent.cs`). Actor는 `OnRelease`에서 `Release()`를 호출한다(`Sample/SampleActor.cs`).

```csharp
public void Release()
{
    // UIManager가 먼저 종료되어 분리된 HUD는 루트 파괴와 풀 정리가 처리하므로 반납하지 않는다.
    if (pivotInfo == null)
        return;

    Global.UI.ReturnHudInternal(this);
}
```

### 리팩토링 기록

| 커밋 | 내용 |
| --- | --- |
| [`b12b7512`](https://github.com/osy9611/ProjectT/commit/b12b75121d94d78a16b66263077f2f35c67f9dec) | 스택을 `UIContainer` 내부로 옮기고 읽기 전용 뷰만 공개했다. `PendingCreation`으로 생성을 공유하고 취소·롤백을 넣었다. `Show/Hide`를 비가상 메서드로 바꿔 공통 계약을 보장했다. `RegisterStackUI/UnRegisterStackUI/ResetStackUI`와 오타 API를 정리했다. System UI만 앱 Scope로 로드한다 |
| [`94b1dea3`](https://github.com/osy9611/ProjectT/commit/94b1dea3dc25a0428e2b5f618bd9530575f13ff9) | 타입 루트를 표시 순서(Static → HUD → Dynamic → System)로 배치했다. `UIEventHandler`에 포인터별 입력 추적과 차단을 넣고, `UISafeArea`를 추가했다 (이후 변경: `UIEventHandler` 삭제 [`06141ddb`](https://github.com/osy9611/ProjectT/commit/06141ddb644ac216dfeb322f555785ecb16bb458), HUD 분류 삭제 [`7c839659`](https://github.com/osy9611/ProjectT/commit/7c839659462f562324086177321b04b35e6d6bf7)) |
| [`020a21ec`](https://github.com/osy9611/ProjectT/commit/020a21ec05acc22719c025863c13d100e82d437f) | 보이는 Static 최상단이 바뀔 때만 `Global.Input.SetUIFocused`를 호출하고 선택 대상을 옮긴다. `UIBase.firstSelected`와 마지막 선택 기억을 추가했다 |
| [`1341c564`](https://github.com/osy9611/ProjectT/commit/1341c564bb2bc94dfa13645fa719666019a343e4) | UI 표시 경로의 오류 집계(`AggregateException`, `ExceptionDispatchInfo`)를 없애고 첫 예외를 그대로 전파한다 |
| [`61799bd4`](https://github.com/osy9611/ProjectT/commit/61799bd49a14800aec579e398f635968dfe5e023) | 분류별 샘플 UI(SampleStaticA·B, SampleDynamic, SampleSystem)와 FeatureSample 씬을 추가해 Play Mode에서 스택·유지 계약을 확인할 수 있게 했다 |
| [`3abb5835`](https://github.com/osy9611/ProjectT/commit/3abb583573b7752a3a286dde8e62e86b60288448) | UI F3. 가려진 Static UI에 `HideInternal`을 실행해, 복원될 때 `OnShow`를 다시 받게 했다 |
| [`06141ddb`](https://github.com/osy9611/ProjectT/commit/06141ddb644ac216dfeb322f555785ecb16bb458) | UI F1. 프리팹·씬 어디에도 붙어 있지 않은 `UIEventHandler`, `BindEvent`, `eUIEvent`와 InputTests를 삭제했다. `SetInputAllowed`는 `CanvasGroup`만 갱신한다 |
| [`f5507ad6`](https://github.com/osy9611/ProjectT/commit/f5507ad609e63751751e0dd47e7b7ea844465b5f) | `RectTransformExtensions`를 `UIContainer`의 private `StretchInternal`로 축소했다 |
| [`91f5d572`](https://github.com/osy9611/ProjectT/commit/91f5d57242836c5bd019f7346c606075f236574e) | UI F2. HUD 반납을 Actor의 `ComHudAgent.Release()`로 일원화했다. 씬 전환은 HUD를 반납하지 않고, 종료는 분리만 한다. 추적하지 않는 HUD 반납은 예외다 |
| [`7c839659`](https://github.com/osy9611/ProjectT/commit/7c839659462f562324086177321b04b35e6d6bf7) | UI F4. `eUIContainerType`에서 HUD를 빼고, 표시 레이어를 `UIContainer`의 private `eUILayer`로 분리했다. 프리팹 직렬화 값 0~2는 그대로다 |
| [`d424aefd`](https://github.com/osy9611/ProjectT/commit/d424aefd33337dfb6b5563e4c3107b48e19c70bd) | UI F8. `objects`·`isActive`를 private으로 바꾸고, 호출처가 없는 `Get<T>()`, `Bind<T>(string[])`, `GetObject`, `GetImage`, `GetTextMeshPro`를 지웠다 |
| [`ad7be349`](https://github.com/osy9611/ProjectT/commit/ad7be349c97b704f37c685e7d082cf6e8e675f7a) | UI F7. HUD 컴포넌트 검사를 풀 대여 앞으로 옮겨, 대여 후 반납하고 던지던 부분 상태를 없앴다 |
| [`dd29930c`](https://github.com/osy9611/ProjectT/commit/dd29930c248de20dff0cb2c9ebc22a5098d07c34) | UI F6. 동기 `CreateWidget`이 `PendingCreation`을 쓰는 이유를 주석으로 남겼다 |
| [`9ffdcfa7`](https://github.com/osy9611/ProjectT/commit/9ffdcfa7ee843c5cacace8c9b3a5a3c607b40c90) | UI F9. `UIDefine`의 미사용 using을 지웠다. enum + switch 경로 정의는 현재 규모에서 유지한다 |
| [`4a3c4ed6`](https://github.com/osy9611/ProjectT/commit/4a3c4ed6155a22635fc7a8484d217b082b890ee1) | `PoolManager`의 scope 인자를 필수로 바꿨다. HUD는 `Global.Resource.AppScope`를 넘긴다 |

**결정과 이유**
- **씬별 UI 소유권 설계는 폐기했다.** UI 분류에 따라 "앱 유지(System)"와 "전환 단위 제거(나머지)"로만 나눈다. 씬마다 UI를 소유시키면 공통 UI의 수명이 씬 전환 순서에 묶인다.
- **System UI의 앱 Scope 소유는 등록 직전에 추가한다.** 생성이 중간에 실패하면 참조가 남지 않게 하기 위해서다.
- **바인딩은 필수 참조다.** 누락된 객체는 `OnEnter`에서 예외로 드러나고, 모든 참조가 확인된 뒤에 등록하므로 실패 후 재시도할 수 있다.
- **HUD 반납은 Actor만 한다.** 씬 전환에서 UIManager가 반납하면 앱 Scope Actor가 반납된 HUD를 계속 쓰고, 그 HUD가 다른 Actor에게 대여된 뒤 잘못 반납됐다.
- **유지: UI F5·F7a.** `UIManager`의 위젯 API 전달, HUD의 `UIContainer` 내부 루트 의존, `AttachWidget`의 롤백 catch는 판단 후 유지했다. 등록 전 인스턴스는 정리할 상위 생명주기가 없다.
- **기각: 선택 API를 InputManager로 옮기는 안.** 무엇을 선택할지는 UI의 책임이고, EventSystem은 공유 인프라이므로 소유를 나눴다.
- **기각: 입력 차단 소유권·공통 뒤로 가기·닫기 애니메이션 상태.** 실제 사용 사례가 생길 때 추가한다.

### 검증

실행 방법과 전체 기준선은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

| 대상 | 현재 기준선 |
| --- | --- |
| `Tools/UITests` (`Program.cs`, `BindingTests.cs`) | 42/42. 생성 공유·취소, 스택·복원·`OnShow` 재실행, 포커스·선택, HUD 대여·반납, 바인딩. 실제 `UIManager/UIContainer/UIBase/UIDefine` 소스를 컴파일하고 엔진, `Global`, `ComHudAgent`는 스텁으로 대체 |
| `ProjectTSamplePlayModeTests.P0FeatureSample` | `pass=103 fail=0`(기록값). UI 단계에서 Static 복원, UI 포커스 중 패드 South가 게임 Jump로 가지 않는 것 확인 |
| `ProjectTUIPlayModeTests.UIContainerStackAndNativeActivation` | 빈 씬에서 `ProjectTUIPlayProbe.Verify()`를 끝까지 실행 |
| `Tools/run-tests.ps1` | 10 test runs 통과(기록값) |

### 남은 과제

자세한 내용은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)의 "UI와 Sound"와 "보류 결정과 알려진 위험"에 있다.

- `GetHud`·`GetHudAsync`·`AttachInternal`이 `PivotTr` 하나를 쓰려고 `PivotInfo` 전체를 받는다(공개 API 변경).
- `UIContainer` 정리: `uiDatas`만 `readonly`가 없고, `AttachWidget`이 같은 부모를 두 번 지정한다.
- Title·Download 씬에 직접 배치한 버튼은 Static UI가 아니어서 패드로 조작할 수 없다.
- 보류(UI F5·F7a): 위젯 API 전달과 `AttachWidget`의 롤백 catch는 UI 계층을 다시 나눌 때 다시 본다.
- 보류(15 HUD 소유권): pivot이 Actor 반납보다 먼저 파괴되면 `UpdatePositionInternal`이 매 프레임 `MissingReferenceException`을 낸다. 반납 순서는 계약으로만 있다.
