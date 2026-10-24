# Input System

입력은 `InputManager`(`Global.Input`) 하나가 소유한다. 프로젝트 전역 입력 에셋, 주 유저 1명의 장치 페어링, EventSystem, 게임 입력과 UI 입력의 허용 판정이 모두 이 매니저에 있다. Actor는 `InputContext`를 등록만 하고, Actor가 `Active`인 동안에만 우선순위 순으로 입력을 받는다. 대상은 콘솔 패드이고, PC 키보드·마우스는 개발과 검증용으로 함께 지원한다.

이 페이지는 입력 시스템의 설계 이유와 호출자가 알아야 할 계약을 요약한다. 공개 진입점, 허용 조건 표, 장치 정책의 상세 문서는 [구조 문서의 Input](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#input)이다. Actor 쪽 등록 시점과 등록 수명, `onReset` 규칙은 [Actor 생명주기 문서의 입력 컨텍스트는 Actor가 Active인 동안만 입력을 받는다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#입력-컨텍스트는-actor가-active인-동안만-입력을-받는다)에 있다.

## 이전 구조는 Actor마다 입력 에셋을 복제하고 UI와 게임 입력을 따로 받았다

- `BaseActor.CreateController`가 Actor마다 입력 에셋을 `Instantiate`했다. Actor는 반납이나 씬 종료로 해제되므로 페어링과 연결 해제 상태가 함께 사라졌다.
- UI는 EventSystem의 기본 액션을, 게임은 Actor의 복제 에셋을 썼다. 패드 A 한 번에 `UI/Submit`과 `Player/Jump`가 함께 실행됐다.
- 씬의 입력 잠금(`SceneBase.InputAllowedChanged`)을 Actor마다 구독해 입력 허용을 따로 계산했다.
- `Controller.AddEvent`가 InputAction 이벤트에 콜백을 직접 붙여 우선순위나 소비 개념이 없었다. 잘못된 입력은 경고 로그만 남기고 진행했고, `SetRebind`는 본문이 없었으며 `InputUser`는 저장만 하고 쓰지 않았다.

## InputManager 하나가 입력 에셋, 유저, EventSystem, 허용 판정을 소유한다

| 구성 요소 | 책임 |
| --- | --- |
| `InputManager` | 공개 진입점은 `SetInputAllowed`, `AddContext`, `RemoveContext`, `CurrentDevice`, `IsDeviceLost`다. `InputSystem.actions`로 `Controller`와 EventSystem·`InputSystemUIInputModule`을 만들고, 주 유저의 페어링·장치 전환·분실 판정, Switch 확인·취소 교체, 입력 허용 판정(`ApplyInputStateInternal`)을 맡는다 |
| `Controller` | `Player` 맵 전용 sealed 클래스다. `InputManager`가 internal 속성으로 하나만 가진다. 등록된 컨텍스트에 우선순위와 소비 규칙으로 입력을 전달하고, 입력이 막히면 액션을 끄고 모든 컨텍스트를 리셋한다 |
| `InputContext` | 이름과 우선순위를 가진 행동 묶음이다. `Bind(actionPath, callback, events, consume, onReset)`와 `Unbind`로 정의한다 |
| `ComBaseActor` | 자기 컨텍스트 목록을 가진다. `RegisterInputContext`로 받은 컨텍스트를 활성화 때 `Global.Input.AddContext`로 붙이고, 비활성화·스폰 종료·파괴 때 붙은 Controller에서 분리한다 |
| `UIContainer` | 보이는 Static 최상단이 생기거나 없어지면 internal `SetUIFocused`로 알리고, 패드 선택 대상을 지정·복원한다 |
| `SceneManager` | 전환 중에 `Global.Input.SetInputAllowed(false)`로 씬 잠금을 건다 |

`InputManager`는 `Global`의 등록 목록 맨 앞에 있고 초기화가 동기라서 첫 비동기 대기 전, `Global.Awake` 안에서 Ready가 된다. 그래서 첫 씬의 Actor가 활성화될 때 `Global.Input`은 이미 Ready다.

## 컨텍스트는 Actor가 Active인 동안 Controller에 붙고 허용 판정은 상태가 바뀔 때마다 다시 계산한다

아래 두 그림은 입력 코드의 호출 순서대로 그렸다. 첫 그림은 Actor가 컨텍스트를 만들어 등록하고 해제할 때까지를 `ComBaseActor`와 `Controller` 기준으로, 둘째 그림은 `InputManager`가 입력 허용을 판정하는 경로를 그렸다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 요청이 거부되거나 입력이 막혔을 때의 결과다. 각 상자 아래 줄의 꼬리표는 검증 절 표의 꼬리표 열과 같고, 그 단계나 분기를 검사하는 시나리오를 가리킨다.

![컨텍스트는 Actor가 Active인 동안 Controller에 붙고 허용 판정은 상태가 바뀔 때마다 다시 계산한다 1](images/input-system-1.svg)

둘째 그림의 가운데 세 상자(씬 잠금·UI 포커스, 장치 전환, 분실·복구)는 순서가 아니라 판정을 다시 부르는 진입점이다. 어느 것이 일어나도 `ApplyInputStateInternal`로 간다.

![컨텍스트는 Actor가 Active인 동안 Controller에 붙고 허용 판정은 상태가 바뀔 때마다 다시 계산한다 2](images/input-system-2.svg)

그림에 담지 않은 조건은 다음과 같다.

- 비활성 Actor가 등록한 컨텍스트는 목록에만 기록되고, 없는 액션 같은 Controller 검증은 활성화 때 일어난다.
- 씬 잠금은 UI 입력 모듈과 게임 입력을 함께 막는다. UI 포커스와 장치 분실은 게임 입력만 막는다.
- 전환 프레임에는 게임 입력과 패드 탐색을 함께 막는다. 장치를 바꾼 그 입력이 게임 액션으로 전달되지 않는다.
- 장치 변경 통지는 모든 매니저가 Ready일 때만 보낸다.
- 씬 잠금 기본값은 허용이다.

조건별 허용 식과 장치 정책은 [구조 문서의 Input](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#input)을 따른다.

## 호출자는 Actor에 컨텍스트를 등록하고 장치 변경은 통지로 받는다

- Actor는 `OnInit`에서 만든 `InputContext`를 `RegisterInputContext`로 한 번 등록한다. 활성화·비활성화, 반납, 파괴에 맞춘 추가와 분리는 `ComBaseActor`가 한다. `OnEnter`에서 만든 컨텍스트는 같은 스폰의 `OnRelease`에서 `UnregisterInputContext`로 해제한다.
- Actor가 아닌 코드는 `Global.Input.AddContext`, `Global.Input.RemoveContext`로 직접 붙이고 뗀다. `InputManager.Controller`와 `InputContext.Owner`는 internal이다.
- 컨텍스트는 우선순위가 높은 것부터 입력을 받는다. `consume`이면 같은 액션의 같은 이벤트를 아래 컨텍스트에 전달하지 않고, 아래 컨텍스트의 눌린 바인딩을 리셋한다. `consume` 기본값은 true다.
- 바인딩 경로는 `Map/Action` 형식이다. 다른 Controller에 붙은 컨텍스트를 등록하면 예외다. 비활성 Actor의 컨텍스트는 붙어 있지 않아 공유를 막지 못하므로 컨텍스트를 Actor끼리 공유하지 않는다.
- 게임 입력이 막히면 Actor는 `Active`인 채로 `onReset`을 받는다. `onReset`은 쌓인 입력 값을 지우는 용도이고, 예외로 건너뛴 리셋이 그 컨텍스트의 다음 전체 리셋에서 다시 오므로 멱등이어야 한다.
- 장치 변경은 C# 이벤트 대신 [Notification](https://github.com/osy9611/ProjectT/wiki/Notification)의 `NotificationId.InputControlsChanged`, `InputDeviceLost`, `InputDeviceRegained`로 받는다. 현재 장치는 `CurrentDevice`, 분실 여부는 `IsDeviceLost`로 읽는다.
- Static UI가 최상단이 되면 패드 선택 대상은 그 UI의 마지막 선택, `UIBase`의 `firstSelected`, 첫 번째로 조작할 수 있는 `Selectable` 순으로 고른다.

등록 수명 표와 `onReset` 규칙의 세부는 [Actor 생명주기 문서의 입력 컨텍스트는 Actor가 Active인 동안만 입력을 받는다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#입력-컨텍스트는-actor가-active인-동안만-입력을-받는다)에 있다.

## 입력 에셋을 하나로 두고 허용 판정을 한 함수에 모았다

- **입력 에셋을 복제하지 않고 `InputSystem.actions`를 직접 쓴다.** 페어링 상태를 Actor와 씬보다 오래 유지하려면 에셋 소유자가 하나여야 한다. Actor마다 `Instantiate`하던 방식은 버렸다. UI 모듈도 같은 에셋의 `UI` 맵을 쓰므로 UI와 게임이 한 입력을 따로 받지 않는다.
- **Input을 가장 먼저 등록한다.** 별도 대기 로직 없이 Actor 활성화 시점에 `Global.Input`이 Ready임을 보장하는 가장 단순한 방법이다.
- **허용 판정은 `ApplyInputStateInternal` 한 곳에서 한다.** 씬 잠금, UI 포커스, 장치 분실, 전환 프레임이 서로 영향을 주므로 진입점마다 따로 계산하지 않는다. UI 상태를 먼저 반영하고 게임 입력을 마지막에 반영해, `onReset` 예외가 나도 UI 상태가 이전 값으로 남지 않는다.
- **패드 탐색은 UI 포커스를 얻은 다음 프레임부터 보낸다.** 게임 입력 콜백이 UI를 연 프레임에 같은 Submit이 새로 선택된 버튼을 누르지 않게 하기 위해서다.
- **분실은 페어링된 장치가 하나도 남지 않을 때만이고 게임 입력만 막는다.** 키보드가 남은 채 마우스만 빠진 경우는 입력을 막지 않는다. 분실 중에도 일시정지·재연결 UI는 조작할 수 있다.
- **장치 전환은 눌림 기준을 넘은 버튼으로만 한다.** 축·트리거의 미세 입력과 노이즈 컨트롤로 장치가 바뀌지 않게 한다. PC 포인터 이동으로 전환하는 방안은 개발 편의라서 넣지 않았다.
- **Switch에서는 UI의 패드 바인딩만 맞바꾼다.** 오른쪽 버튼(A)이 확인이 되도록 `UI/Submit`과 `UI/Cancel`의 `<Gamepad>` 바인딩만 교체하고, 키보드 바인딩과 `Player` 맵은 위치 기준을 유지한다.
- **씬 잠금 기본값은 허용이다.** 처음에는 차단으로 두었다가 바꿨다. 부팅 씬은 SceneManager 전환 없이 UI 버튼으로 다음 씬으로 넘어가므로, 기본값이 차단이면 부팅 씬을 빠져나갈 수 없었다.
- **상태 변경을 먼저 끝내고 `onReset`은 마지막에 부른다.** `Controller`와 Actor 경로에 오류 집계를 두지 않고, 모든 컨텍스트를 분리한 뒤 리셋한다. 한 컨텍스트의 `onReset`이 실패해도 나머지 컨텍스트가 비활성화된 Actor에 입력을 전달하지 않는다.
- **종료 경로에서는 `Global.Input`을 조회하지 않는다.** Actor의 `OnDestroy`가 `InputManager`의 Controller 해제 뒤에 올 수 있어, 비활성화와 스폰 종료는 컨텍스트가 붙은 Controller(`context.Owner`)에서만 분리한다.
- **장치 변경은 새 C# 이벤트를 만들지 않고 기존 Notification으로 통지한다.**
- **`InputManager`를 나누지 않았다.** 분실·포커스 상태를 공유하는 단일 판정이 핵심이라, 지금 나누면 연동 비용만 생긴다.
- **`UnregisterInputContext`를 남겼다.** 제품 코드에 호출하는 곳은 없지만 탑승처럼 런타임에 컨텍스트를 교체하는 파생 Actor가 쓰는 protected API다.

## ControllerTests, ActorInputTests, UITests가 컨텍스트 전달과 허용 판정을 검사한다

콘솔 테스트 `LifecycleTests`의 `Controller*Tests`, `ActorInputTests`, `ActorSpawnTests`는 제품의 `InputManager`, `Controller`, `InputContext`, `ComBaseActor`를 그대로 컴파일하고 Input System을 스텁으로 바꿔 실행한다. `UITests`는 제품의 `UIContainer`를 컴파일해 포커스 보고와 패드 선택을 검사한다. 이름 앞의 `input:`과 `actor:`는 출력에 붙는 접두어다. 주요 시나리오는 다음과 같다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `bind-invalid` | `input: invalid paths and duplicate ownership fail` | 맵 없는 경로와 없는 액션은 예외이고, 다른 Controller에 붙은 컨텍스트는 거부된다 |
| `register-now` | `actor: registration while enabled is immediate, idempotent and reversible` | 활성 Actor의 등록은 바로 붙고, 중복 등록은 무시되며, 해제한 컨텍스트는 재활성화에 돌아오지 않는다 |
| `register-invalid` | `actor: invalid registration leaves no partial state and disabled registration waits for enable` | 실패한 등록은 흔적을 남기지 않고, 비활성 Actor의 등록은 활성화 때 붙는다 |
| `shared-input` | `actor: one input context cannot be registered by two actors until the first unregisters or is destroyed` | 한 컨텍스트를 두 Actor가 등록할 수 없다 |
| `spawn-register` | `actor: contexts register on spawn of an active actor and share the project-wide actions without cloning` | 활성 Actor의 스폰에서 컨텍스트가 붙고 에셋을 복제하지 않는다 |
| `priority` | `input: priority consumes only the same action event` | `consume`은 같은 액션의 같은 이벤트만 아래 컨텍스트에서 막는다 |
| `pass-through` | `input: pass through and equal priority are deterministic` | 소비하지 않는 컨텍스트와 같은 우선순위의 전달 순서가 정해져 있다 |
| `pool-disable` | `actor: pool disable retains bindings and reenable respects the transition lock` | 비활성화는 컨텍스트를 떼고, 재활성화는 씬 잠금을 우회하지 않는다 |
| `disable-fail` | `actor: input reset failure on plain disable detaches every context, propagates unchanged, skips the disable hook and quarantines until destruction releases once` | 비활성화의 `onReset` 실패는 모든 컨텍스트를 분리하고 그대로 전파되며 Actor를 격리한다 |
| `destroy` | `actor: destroy detaches contexts once and keeps the shared controller for other actors` | 파괴는 컨텍스트를 한 번 분리하고 다른 Actor가 쓰는 Controller는 남긴다 |
| `destroy-fail` | `actor: input reset failure during destruction propagates unchanged, skips later resets and the release hook and still unregisters input` | 파괴 중 `onReset` 실패는 그대로 전파되고 입력 등록은 해제된다 |
| `release-reset` | `input: release detaches every context before a reset failure propagates unchanged` | Controller 해제는 모든 컨텍스트를 분리한 뒤 리셋 실패를 전파한다 |
| `input-shutdown` | `actor: input shutdown detaches contexts and later actor cleanup does not query the stopped manager` | `InputManager`가 먼저 종료되어도 뒤이은 스폰 종료와 파괴는 종료된 매니저를 조회하지 않는다 |
| `project-actions` | `input manager: uses project-wide actions without cloning and releases the controller on shutdown` | 프로젝트 전역 에셋을 복제하지 않고, 종료 때 Controller를 해제한다 |
| `event-system` | `input manager: owns one EventSystem whose UI module uses the shared asset's UI map` | EventSystem 하나를 만들고 UI 모듈이 같은 에셋의 `UI` 맵을 쓴다 |
| `pairing` | `input user: initial pairing prefers keyboard and mouse off console, a gamepad on console, and keeps an empty user without devices` | 시작 장치는 PC에서 키보드·마우스, 콘솔에서 패드다 |
| `switch` | `input user: Switch swaps only the gamepad submit and cancel bindings` | Switch에서는 패드의 Submit·Cancel 바인딩만 바뀐다 |
| `missing-actions` | `input manager: missing project-wide actions fails initialization` | 프로젝트 전역 에셋이 없으면 초기화가 실패한다 |
| `ui-focus` | `UI focus is reported only when the static stack top changes` | `UIContainer`가 보이는 Static 최상단이 생기거나 없어질 때만 포커스를 알린다 |
| `pad-select` | `Pad selection follows the visible stack top and restores the last selection` | 패드 선택이 보이는 최상단을 따르고 이전 선택을 복원한다 |
| `switch-press` | `input user: a pressed unpaired button switches the user to that device's scheme and other activity is ignored` | 눌림 기준을 넘은 버튼만 장치를 바꾸고 다른 입력은 무시한다 |
| `mouse-lost` | `input user: losing the mouse while the keyboard stays paired does not count as device loss` | 키보드가 남은 채 마우스만 빠지면 분실이 아니다 |
| `device-lost` | `input user: a lost device blocks gameplay but keeps the UI module and navigation, and regaining restores gameplay` | 분실은 게임 입력만 막고, 복구하면 게임 입력이 돌아온다 |
| `notify` | `input user: notifications are published once per edge only while all managers are ready` | 장치 변경 통지는 바뀔 때 한 번, 모든 매니저가 Ready일 때만 보낸다 |
| `ui-gates` | `input manager: UI module follows the scene lock, navigation follows UI focus, and gameplay requires scene input without UI focus` | UI 모듈은 씬 잠금을, 탐색은 UI 포커스를 따르고, 게임 입력은 씬 허용이면서 UI 포커스가 없을 때만 받는다 |
| `focus-reset` | `input manager: UI focus blocks actor input and resets held bindings` | UI 포커스가 Actor 입력을 막고 눌린 바인딩을 리셋한다 |
| `nav-next-frame` | `input manager: navigation starts the frame after UI focus is gained and stops immediately` | 탐색은 포커스를 얻은 다음 프레임부터 시작하고 포커스를 잃으면 바로 멈춘다 |
| `switch-frame` | `input user: the press that switches devices blocks gameplay and navigation until the next frame` | 장치를 바꾼 입력의 프레임에는 게임 입력과 탐색이 막힌다 |
| `user-shutdown` | `input user: shutdown removes the user, reverses the listen count and subscriptions, and frees the asset devices` | 종료 때 유저를 제거하고 구독과 공유 에셋의 장치 제한을 되돌린다 |

`UITests`는 `Global.Input`을 스텁으로 바꾸므로 `UIContainer`의 포커스 보고와 `InputManager`의 판정은 따로 검사된다. 둘을 함께 지나는 경로는 아래 Unity 테스트가 확인한다.

Unity에서는 `ProjectTSamplePlayModeTests.P0FeatureSample`의 `input` 검사 그룹이 가상 패드로 장치 전환, 전환 입력의 차단, `consume: false`인 여러 Actor의 입력, 차단 컨텍스트의 소비, 씬 잠금, 패드 분실과 복구를 확인하고, `ui` 검사 그룹이 포커스된 Static UI의 게임 입력 차단을 확인한다. 콘솔 실기에서의 패드 연결 해제·재연결과 Switch 버튼 위치는 확인하지 않았다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 허용 판정, 컨텍스트 등록, Controller 해제는 각각 한 함수에 있다

`InputManager.SetUIFocused()`는 포커스를 얻은 프레임을 기록하고, `InputManager.ApplyInputStateInternal()`은 모든 입력 허용을 한 번에 계산한다.

```csharp
internal void SetUIFocused(bool focused)
{
    if (focused && !uiFocused)
        focusFrame = Time.frameCount;

    uiFocused = focused;
    ApplyInputStateInternal();
}

// ...

// UI 상태를 먼저 반영해야 Controller의 onReset 예외가 UI 상태를 이전 값으로 남기지 않는다.
// 장치 연결 해제 중에도 일시정지·재연결 UI를 조작할 수 있도록 장치 상태는 게임 입력에만 반영한다.
private void ApplyInputStateInternal()
{
    // 게임 입력 콜백이 UI를 연 프레임에 같은 Submit이 새로 선택된 버튼을 누르지 않도록 탐색은 다음 프레임부터 보낸다.
    // 장치를 전환한 입력은 상태 반영 전에 전달되어 액션도 발동시키므로 전환 프레임에는 게임 입력과 탐색을 막는다.
    switchPending = Time.frameCount <= switchFrame;
    navigationAllowed = uiFocused && Time.frameCount > focusFrame && !switchPending;
    uiInputModule.enabled = sceneInputAllowed;
    eventSystem.sendNavigationEvents = navigationAllowed;
    Controller.SetInputAllowed(sceneInputAllowed && !uiFocused && !IsDeviceLost && !switchPending);
}
```

`ComBaseActor.RegisterInputContext()`는 Controller에 먼저 붙인 뒤 Actor 목록에 기록한다.

```csharp
protected void RegisterInputContext(InputContext context)
{
    if (state == ActorState.Destroying || state == ActorState.Destroyed)
        throw new ObjectDisposedException(GetType().Name);

    if (context == null)
        throw new ArgumentNullException(nameof(context));

    if (inputContexts.Contains(context))
        return;

    // 비활성 Actor가 가진 컨텍스트는 Controller에 등록되어 있지 않으므로 공유를 거부하지 못한다.
    if (context.Owner != null)
        throw new InvalidOperationException("Input context is already registered elsewhere.");

    // Controller 검증이 실패해도 Actor에 등록 흔적이 남지 않도록 Controller에 먼저 추가한다.
    if (state == ActorState.Active)
        Global.Input.AddContext(context);

    var updated = new List<InputContext>(inputContexts);
    updated.Add(context);
    inputContexts = updated;
}
```

`Controller.Release()`는 모든 컨텍스트를 분리한 뒤 리셋한다.

```csharp
internal void Release()
{
    // ...
    var map = actionMap;
    var previous = contexts;
    try
    {
        DisableActionsInternal(map);
    }
    finally
    {
        foreach (var action in map.actions)
        {
            action.started -= OnStartedInternal;
            action.performed -= OnPerformedInternal;
            action.canceled -= OnCanceledInternal;
        }

        contexts = new List<Registration>();
        inputActionAsset = null;
        actionMap = null;
        releasing = false;
        foreach (var entry in previous)
            entry.Context.DetachInternal();
    }

    // onReset 예외가 Controller를 해제 중 상태로 두거나 컨텍스트를 남기지 않도록 모든 컨텍스트를 분리한 뒤 리셋한다.
    foreach (var entry in previous)
        entry.Context.ResetAllInternal();
}
```
