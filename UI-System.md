# UI System

<aside>

Project J의 Scene·Popup·Element UI를 하나의 `UIBase`로 통합하고 `eUIContainerType`으로 분류했다. 리팩토링에서는 생성·표시·제거 수명과 스택 소유권을 `UIContainer` 한 곳에 모으고, 씬 전환·입력 포커스와의 연동을 정리했다.

</aside>

### 개요

- 모든 UI는 `UIBase` 하나를 상속하고 `System / Dynamic / Static / HUD` 중 하나로 분류한다. 그리는 순서는 Static → HUD → Dynamic → System이다.
- Static UI는 스택으로 관리하며 보이는 것은 최상단 하나다. 닫으면 이전 UI가 다시 보인다.
- 같은 UI의 비동기 생성은 하나로 공유한다. 호출자가 취소하면 그 호출자의 대기만 끝난다.
- 씬이 바뀌면 System UI를 뺀 나머지를 정리한다. System UI는 앱 Scope로 로드해 씬 전환 뒤에도 남는다.
- Static UI가 보이는 최상단이면 게임 입력을 막고 패드 선택 대상을 지정한다([Input System](https://github.com/osy9611/ProjectT/wiki/Input-System)).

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
- `SetInputAllowed`는 `CanvasGroup`만 바꿨다. 진행 중인 드래그나 가상 컨트롤 값은 그대로 남았다.

### 현재 구조

| 구성 요소 | 책임 |
| --- | --- |
| `UIManager` | 공개 진입점(`Global.UI`). 생성·조회·제거, 씬 전환 정리, 입력 차단, HUD 대여·반납 |
| `UIContainer` | UI 저장소와 Static 스택 소유. 생성 공유(`PendingCreation`), 표시 순서, 이전 UI 복원, 포커스 갱신 |
| `UIBase` | `OnEnter/OnShow/OnHide/OnLeave` 훅, 필수 바인딩(`Bind<T>`), 패드 첫 선택 대상(`firstSelected`) |
| `UIEventHandler` | 포인터 ID·버튼별 Down 추적, 입력 차단·비활성화 시 진행 중 입력 취소, 가상 컨트롤(`OnScreenControl`) 값 전달 |
| `UISafeArea` | 노치·안전 영역을 패널 앵커로 적용 |
| `UIDefine` | `eUIType` → Addressable 경로. 정의되지 않은 타입은 예외 |

```text
UIManager (Global.UI)
 └─ UIContainer
     ├─ 2DUICam, Canvas2D (CanvasGroup으로 입력 차단)
     │   ├─ Static   ← 스택, 최상단만 표시
     │   ├─ HUD      ← Pool에서 대여
     │   ├─ Dynamic
     │   └─ System   ← 앱 Scope, 씬 전환 후에도 유지
     ├─ uiDatas : eUIType → UIBase
     └─ pending : eUIType → PendingCreation (공유 생성)
```

### 핵심 계약·흐름

| 단계 | 계약 |
| --- | --- |
| 생성 | 기존 인스턴스가 있으면 재사용한다. 새로 만든 UI는 비활성 상태이며 `OnEnter`(바인딩·초기화)가 성공한 뒤에 저장소에 등록한다. 실패하면 인스턴스를 파괴한다 |
| 동시 생성 | 같은 타입의 비동기 요청은 `UniTaskCompletionSource` 결과를 공유한다. 비동기 생성 중의 동기 `CreateWidget`과 잘못된 제네릭 타입 요청은 예외로 거절한다 |
| 실패 전달 | 대기자가 있으면 대기자에게만 전달한다. 모든 대기자가 취소한 뒤 생성이 실패하면 `Forget(Global.LogException)` 경계에서 한 번 보고한다 |
| 표시 | 표시 순서와 스택을 `OnShow`보다 먼저 반영한다. `OnShow` 안에서 다른 UI를 열어도 나중에 연 UI가 앞에 남는다. `OnShow`가 실패하면 스택에서 제거한다 |
| 닫기 | `Hide()`는 이전 Static UI를 다시 보여 준다(`OnShow`는 다시 실행하지 않음). `Hide(false)`는 복원하지 않고 이력에서만 뺀다 |
| 제거 | `RemoveWidget`, 외부 `Destroy`(`UIBase.OnDestroy`)는 등록과 스택을 정리하고 `OnHide/OnLeave`를 실행한다. 현재 UI였다면 이전 UI를 복원한다 |
| 씬 전환 | SceneManager가 언로드 전에 `ClearTransientWidgets()`를 호출한다. 진행 중인 생성 요청은 System UI 요청까지 모두 취소하고, 이미 등록된 System UI만 남긴다 |
| 입력 차단 | `SetInputAllowed(false)`는 `CanvasGroup`과 자식 `UIEventHandler`를 함께 막는다. 진행 중인 Down/Drag/Click과 이전 sender는 무효화되고, 해제 뒤에는 새 Down부터 받는다 |
| 종료 | 매니저 종료 토큰이 취소되면 새 생성을 거절한다. 종료 정리는 이전 화면을 복원하지 않는다 |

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
    // ...
    // OnShow에서 다른 UI를 열 수 있으므로 표시 순서와 이력을 먼저 반영해야 나중에 연 UI가 앞에 남는다.
    widget.ChangeFirstDepth();
    if (widget.Type != eUIContainerType.Static)
    {
        widget.ShowInternal();
        return;
    }

    var previous = GetCurrentStackUI();
    uiStack.Remove(widget);
    uiStack.Add(widget);

    bool shown = false;
    try
    {
        widget.ShowInternal();
        shown = true;
    }
    finally
    {
        if (!shown)
            uiStack.Remove(widget);

        // OnShow 중 다른 UI가 열리거나 표시가 실패해도 가장 위 UI만 보이도록 이전 UI를 정리한다.
        if (previous != null && previous != GetCurrentStackUI())
            previous.gameObject.SetActive(false);

        RefreshFocusInternal();
    }
}
```

HUD 대여 (`Client/Assets/Script/Managers/UIManager.cs`). HUD는 자주 생성·제거되므로 [Pool System](https://github.com/osy9611/ProjectT/wiki/Pool-System)에서 대여한다.

```csharp
public async UniTask<T> GetHudAsync<T>(HudDefine.eHudType type, PivotInfo pivotInfo) where T : ComHudAgent
{
    string path = HudDefine.GetPath(type);
    if (string.IsNullOrEmpty(path))
        return default(T);

    GameObject poolObj = await Global.Pool.GetAsync(path, cancelToken: LifetimeToken);

    T hud = poolObj.GetComponent<T>();

    if (hud == null)
    {
        Global.Pool.Return(poolObj);
        throw new InvalidOperationException($"HUD prefab has no {typeof(T).Name}.");
    }

    hud.RegisterInfo(pivotInfo);
    return hud;
}
```

### 리팩토링 기록

| 커밋 | 내용 |
| --- | --- |
| [`b12b7512`](https://github.com/osy9611/ProjectT/commit/b12b75121d94d78a16b66263077f2f35c67f9dec) | 스택을 `UIContainer` 내부로 옮기고 읽기 전용 뷰만 공개했다. `PendingCreation`으로 생성을 공유하고 취소·롤백을 넣었다. `Show/Hide`를 비가상 메서드로 바꿔 공통 계약을 보장했다. `RegisterStackUI/UnRegisterStackUI/ResetStackUI`와 오타 API를 정리했다. System UI만 앱 Scope로 로드한다 |
| [`94b1dea3`](https://github.com/osy9611/ProjectT/commit/94b1dea3dc25a0428e2b5f618bd9530575f13ff9) | 타입 루트를 표시 순서(Static → HUD → Dynamic → System)로 배치했다. `UIEventHandler`에 포인터별 입력 추적과 차단을 넣고, `UISafeArea`를 추가했다 |
| [`020a21ec`](https://github.com/osy9611/ProjectT/commit/020a21ec05acc22719c025863c13d100e82d437f) | 보이는 Static 최상단이 바뀔 때만 `Global.Input.SetUIFocused`를 호출하고 선택 대상을 옮긴다. `UIBase.firstSelected`와 마지막 선택 기억을 추가했다 |
| [`1341c564`](https://github.com/osy9611/ProjectT/commit/1341c564bb2bc94dfa13645fa719666019a343e4) | UI 표시 경로의 오류 집계(`AggregateException`, `ExceptionDispatchInfo`)를 없애고 첫 예외를 그대로 전파한다 |
| [`61799bd4`](https://github.com/osy9611/ProjectT/commit/61799bd49a14800aec579e398f635968dfe5e023) | 분류별 샘플 UI(SampleStaticA·B, SampleDynamic, SampleSystem)와 FeatureSample 씬을 추가해 Play Mode에서 스택·유지 계약을 확인할 수 있게 했다 |

**결정과 이유**
- **씬별 UI 소유권 설계는 폐기했다.** UI 분류에 따라 "앱 유지(System)"와 "전환 단위 제거(나머지)"로만 나눈다. 씬마다 UI를 소유시키면 공통 UI의 수명이 씬 전환 순서에 묶인다.
- **System UI의 앱 Scope 소유는 등록 직전에 추가한다.** 생성이 중간에 실패하면 참조가 남지 않게 하기 위해서다.
- **바인딩은 필수 참조다.** 누락된 객체는 `OnEnter`에서 예외로 드러나고, 모든 참조가 확인된 뒤에 등록하므로 실패 후 재시도할 수 있다.
- **기각: 선택 API를 InputManager로 옮기는 안.** 무엇을 선택할지는 UI의 책임이고, EventSystem은 공유 인프라이므로 소유를 나눴다.
- **기각: 입력 차단 소유권·공통 뒤로 가기·닫기 애니메이션 상태.** 실제 사용 사례가 생길 때 추가한다.

### 검증

| 대상 | 결과 (기록값) |
| --- | --- |
| `Tools/UITests` | 수명·스택 37/37, 입력 9/9, 바인딩 묶음. 실제 `UIManager/UIContainer/UIBase/UIEventHandler` 소스를 컴파일하고 엔진은 스텁으로 대체 |
| `Tools/PlayModeTests` (FeatureSample) | 107/107. UI 단계에서 Static 복원, UI 포커스 중 패드 South가 게임 Jump로 가지 않는 것 확인 |
| Unity 참조 컴파일 | 런타임·에디터 어셈블리 통과 |

### 남은 과제

- catch 규칙 미적용: `UIBase.ReleaseInternal`, `UIContainer.ClearWidgetsInternal`의 오류 집계
- 측정 후 결정: `UIBase` 바인딩 탐색 비용
- Title·Download 씬 버튼의 UIManager 위젯 이전
