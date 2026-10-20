# Input System

<aside>

Actor마다 입력 에셋을 복제해 쓰던 Controller를 단일 `InputManager`(`Global.Input`)로 옮겼다. PS5·Xbox·Switch 대응을 목표로 유저-장치 페어링, 연결 해제 처리, UI/게임 입력 분리, Switch 확인/취소 규약을 넣었다.

</aside>

### 개요

- 입력은 `Global.Input` 하나가 소유한다. 대상은 콘솔 패드와 주 유저 1명이며, PC 키보드·마우스는 개발·검증용으로 함께 지원한다.
- Actor는 `RegisterInputContext`로 `InputContext`를 등록한다. Controller 추가와 분리는 활성화·비활성화, 풀 반납, 파괴에 맞춰 `ComBaseActor`가 한다. `OnInit`에서 만든 컨텍스트는 `OnDestroy`가 최종 분리하고, `OnEnter`에서 만든 컨텍스트는 같은 스폰의 `OnRelease`에서 `UnregisterInputContext`를 호출한다.
- 공개 진입점은 `Global.Input.AddContext`와 `Global.Input.RemoveContext`다. `InputManager.Controller`와 `Controller.AddContext`·`RemoveContext`는 internal이다.
- 컨텍스트는 우선순위 순으로 입력을 받고, `consume`이면 아래 컨텍스트에 전달하지 않는다.
- 모든 입력 허용 조건은 `ApplyInputStateInternal` 한 곳에서 계산한다.
  - 게임 입력 = 씬 허용 && !UI 포커스 && !장치 분실 && !전환 프레임
- 장치 변경은 새 이벤트 대신 기존 [Notification](https://github.com/osy9611/ProjectT/wiki/Notification)으로 알린다(`InputDeviceLost / InputDeviceRegained / InputControlsChanged`).

### 기존 문제

- **Actor마다 입력 에셋 복제**: `BaseActor.CreateController`가 에셋을 `Instantiate`했다. Actor는 풀 반납·씬 종료로 해제되므로 페어링과 연결 해제 상태가 씬마다 사라졌다.
- **UI와 게임의 이중 경로**: UI는 EventSystem의 기본 액션, 게임은 Actor의 복제 에셋을 썼다. 패드 A 한 번에 `UI/Submit`과 `Player/Jump`가 함께 실행됐다.
- **씬 잠금 전달 분산**: `SceneBase.InputAllowedChanged`를 Actor마다 구독해 입력 허용을 계산했다.
- **Controller API**
  - `AddEvent`가 InputAction 이벤트에 콜백을 직접 붙여 우선순위나 소비 개념이 없었다.
  - 잘못된 입력은 경고 로그만 남기고 진행했다.
  - `SetRebind`는 본문이 없었고, `InputUser`는 저장만 하고 쓰지 않았다.
  - `IsPressed`/`WasPressedThisFrame`이 `ContainsKey` 뒤에 인덱서로 같은 키를 다시 찾았다(분석 R7).

### 현재 구조

| 구성 요소 | 책임 |
| --- | --- |
| `InputManager` | 공개 진입점 `AddContext`·`RemoveContext`·`SetInputAllowed`. `InputSystem.actions` 사용, 주 유저 `InputUser` 페어링·자동 전환·분실 판정, EventSystem과 `InputSystemUIInputModule` 소유, 입력 게이팅, Switch 확인/취소 교체 |
| `Controller` | `Player` 맵 전용 sealed 클래스. `InputManager`가 internal로 소유한다. 등록된 `InputContext`에 우선순위·소비 규칙으로 입력을 전달하고, 비활성화 시 `onReset`을 호출 |
| `InputContext` | 행동 묶음(이름·우선순위). `Bind(path, callback, events, consume, onReset)` |
| `ComBaseActor` | 자신의 컨텍스트 목록 보유. 활성화 시 `Global.Input.AddContext`로 추가, 비활성화·반납·파괴 시 `context.Owner`에서 분리 |
| `UIContainer` | 보이는 Static 최상단이 바뀌면 `SetUIFocused` 호출, 패드 선택 대상 지정·복원 |
| `SceneManager` | 전환 중 `Global.Input.SetInputAllowed(false)` |

```text
Global.Input (InputManager, 가장 먼저 등록 → Global.Awake 안에서 Ready)
 ├─ InputSystem.actions (프로젝트 전역 에셋, 복제·파괴하지 않음)
 ├─ InputUser 1명: 페어링 / 자동 전환 / 분실·복구 / CurrentDevice
 ├─ EventSystem + InputSystemUIInputModule (같은 에셋의 UI 맵)
 ├─ ApplyInputStateInternal
 │    게임 입력 = 씬 허용 && !UI 포커스 && !장치 분실 && !전환 프레임
 │    UI 모듈   = 씬 허용
 │    UI 탐색   = UI 포커스 && 포커스 다음 프레임 && !전환 프레임
 └─ Controller (Player 맵, InputContext 우선순위 전달)
        ▲ AddContext·RemoveContext (ComBaseActor 활성화 시 추가 / 비활성화·해제 시 context.Owner에서 제거)
UIContainer  ── 보이는 Static 최상단 변화 → SetUIFocused + 패드 선택
SceneManager ── 전환 잠금 → SetInputAllowed
```

### 핵심 계약·흐름

| 상황 | 동작 |
| --- | --- |
| 부팅 | Input은 초기화가 동기라 첫 번째로 등록하면 `Global.Awake` 안에서 Ready가 된다. 첫 씬 Actor가 비동기 초기화(Patch)보다 먼저 활성화되어도 안전하다 |
| 씬 전환 중 | 게임 입력과 UI 모듈을 모두 막는다. 씬 잠금 기본값은 "허용"이다 |
| Static UI가 보이는 최상단 | 게임 입력을 막고, 다음 프레임부터 패드 탐색을 허용한다. 첫 선택 대상을 지정한다 |
| UI 스택이 빔 | 게임 입력을 허용하고 탐색 이벤트를 끈다. HUD 버튼이 패드 Submit에 눌리지 않는다 |
| 다른 장치의 버튼 입력 | 눌림 기준을 넘은 버튼만 전환으로 본다. 그 프레임의 입력은 막고 `InputControlsChanged`를 통지한다 |
| 패드 분실 | 페어링된 장치가 하나도 남지 않았을 때만 분실로 본다. 게임 입력만 막아서 재연결 UI는 조작할 수 있다. `InputDeviceLost` 통지, `IsDeviceLost = true` |
| Switch | `UI/Submit`과 `UI/Cancel`의 패드 바인딩을 맞바꿔 오른쪽 버튼(A)이 확인이 된다. Player 맵은 위치 기준을 유지한다 |
| 종료 | 유저를 제거하고 공유 에셋의 장치 제한(`devices`)을 `null`로 되돌린다 |

**실패 처리 (catch 규칙)**
- Controller·InputContext·Actor 경로에는 오류 집계를 두지 않는다. 등록·소유·플래그 같은 상태 변경을 먼저 끝내고, 사용자 콜백(`onReset`)은 마지막에 실행한다.
- `onReset`이 예외를 던지면 첫 예외를 원래 스택 그대로 전파하고 남은 리셋은 건너뛴다. 건너뛴 리셋은 그 컨텍스트의 다음 전체 리셋에서 전달된다.
- 그래서 `onReset`은 **멱등이어야 한다**(이동 벡터를 0으로, 눌림 여부를 false로).

### 주요 코드

입력 게이팅 (`Client/Assets/Script/Managers/InputManager.cs`)

```csharp
internal void SetUIFocused(bool focused)
{
    if (focused && !uiFocused)
        focusFrame = Time.frameCount;

    uiFocused = focused;
    ApplyInputStateInternal();
}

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

Actor 사용 예 (`Client/Assets/Script/Sample/SampleActor.cs`)

```csharp
protected override void OnInit()
{
    // 여러 Actor가 같은 입력을 함께 받도록 consume을 끈다. 상위 우선순위 컨텍스트가 consume하면 이 컨텍스트는 받지 못한다.
    context ??= new InputContext($"SampleActor{GetInstanceID()}", 0)
        .Bind("Player/Move", OnMoveInternal, eInputEvent.Performed | eInputEvent.Cancel, consume: false, onReset: () => MoveDirection = Vector2.zero)
        .Bind("Player/Jump", OnJumpInternal, eInputEvent.Performed, consume: false);

    RegisterInputContext(context);
    // ...
}
```

상태를 먼저 확정하고 리셋은 나중에 실행하는 해제 (`Client/Assets/Script/Input/Controller.cs`)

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

### 리팩토링 기록

| 커밋 | 내용 |
| --- | --- |
| [`156ecc82`](https://github.com/osy9611/ProjectT/commit/156ecc8287008e77f4b6ee363fa2e0bb34fd3d34) | R7: 입력 조회의 이중 Dictionary 검색을 `TryGetValue` 한 번으로 바꿨다. 이 조회 API는 다음 커밋에서 우선순위 디스패치로 대체됐다 |
| [`56e18d35`](https://github.com/osy9611/ProjectT/commit/56e18d35a17374b08fa238accb30a41045d9b838) | Controller에 `EventBinding` 기반 우선순위 디스패치를 넣었다. 콜백이 true를 반환하면 입력이 소비된다 |
| [`4ccef66e`](https://github.com/osy9611/ProjectT/commit/4ccef66ed37998b092205e88ed693f525d855e6e) | `InputContext.Bind`와 우선순위·소비 구조로 바꾸고, Actor 생명주기에 컨텍스트 등록을 연결했다 |
| [`e891bba5`](https://github.com/osy9611/ProjectT/commit/e891bba58c134494dd5de51f370720265be11340) | 1단계: `InputManager`가 단일 Controller를 소유한다. `CreateController`·에셋 복제와 `SceneBase`의 입력 허용 이벤트를 제거하고, 씬 잠금은 `Global.Input.SetInputAllowed`로 옮겼다 |
| [`020a21ec`](https://github.com/osy9611/ProjectT/commit/020a21ec05acc22719c025863c13d100e82d437f) | 2단계: EventSystem과 UI 모듈을 InputManager로 통합하고 Title·Download·Test 씬의 EventSystem을 제거했다. UI 포커스로 게임 입력을 막고, `firstSelected`와 `sendNavigationEvents`를 적용했다 |
| [`4bcdd06c`](https://github.com/osy9611/ProjectT/commit/4bcdd06c6aaa36aa2d6889fefd0a6f37309e708e) | 3·4단계: `InputUser` 페어링, 장치 자동 전환과 전환 프레임 차단, 분실·복구 통지, Switch 확인/취소 교체. 키보드까지 바뀌지 않도록 UI Submit/Cancel에 패드 전용 바인딩을 따로 뺐다 |
| [`9be754d1`](https://github.com/osy9611/ProjectT/commit/9be754d1b8f8849b1ff8848eca5d8ffc114e84bb) | catch 규칙 적용: `ErrorCollector`/`AggregateException`을 없애고 "상태 먼저, 콜백 나중" 순서로 일관성을 지켰다. 공개 API는 바뀌지 않았다 |
| [`d23c453d`](https://github.com/osy9611/ProjectT/commit/d23c453db96b1cc1877789c96c4337d6bd92771f) | P0 프로브가 게임 뷰 포커스와 관계없이 Gamepad 입력을 처리하도록 고쳤다 |
| [`988dc96e`](https://github.com/osy9611/ProjectT/commit/988dc96e01710306946edfa8d99704b347bad1b7) | 공개 진입점을 `Global.Input.AddContext`/`RemoveContext`로 옮기고 `Controller`의 같은 메서드를 internal로 내렸다. `InputContext.Actor`를 지우고 다른 곳에 등록된 컨텍스트는 `Owner`로 판정한다. `Controller`를 sealed로 바꿨다 |
| [`0c5c65a7`](https://github.com/osy9611/ProjectT/commit/0c5c65a74fc59e301a222b4e7bd2de955792cddc) | Input 테스트의 리플렉션 단언을 등록 여부와 입력 전달 관찰로 바꿨다 |

**결정과 이유**
- **Input을 가장 먼저 등록했다.** 별도 대기 로직 없이 Actor 활성화 시점에 `Global.Input`이 Ready임을 보장하는 가장 단순한 방법이다.
- **에셋을 복제하지 않고 `InputSystem.actions`를 직접 쓴다.** 페어링 상태를 Actor·씬보다 오래 유지하려면 에셋 소유자가 하나여야 한다.
- **씬 잠금 기본값을 "허용"으로 바꿨다(1단계 판단 번복).** 기본값이 차단이면 부팅 씬이 SceneManager 전환 없이 UI 버튼으로만 나가기 때문에 빠져나갈 수 없었다.
- **이미 Controller에 붙은 컨텍스트(`context.Owner != null`)의 등록은 예외로 막는다.** 한쪽 해제가 다른 쪽 입력을 조용히 지우는 버그를 막는다. 비활성 Actor의 컨텍스트는 Controller에 붙어 있지 않으므로 비활성 Actor끼리의 공유는 막지 못한다. 컨텍스트를 Actor끼리 공유하지 않는다.
- **기각: InputManager 분리(현재 245줄).** 분실·포커스 상태를 공유하는 단일 게이팅이 핵심이라 지금 나누면 연동 비용만 생긴다.
- **기각: `UnregisterInputContext` 제거.** 탑승처럼 런타임에 컨텍스트를 교체하는 Actor 작성자용 공개 API다.
- **기각: PC 포인터 이동으로 장치 전환.** PC 개발용 편의라 넣지 않았다.

### 검증

| 대상 | 결과 (현재 기준선) |
| --- | --- |
| `Tools/run-tests.ps1` | ALL PASSED: 10 test runs. `Tools/LifecycleTests`는 실제 Controller·InputContext·Actor 소스를 컴파일한다 |
| Unity Test Runner `P0FeatureSample` (가상 Gamepad) | pass=103. 포커스된 Static UI에서 Gamepad South가 게임 Jump로 가지 않는지 검사한다 |

새로 보장한 동작마다 이전 순서로 되돌렸을 때 테스트가 실패하는지 확인했다(뮤테이션 검증). 실행 방법과 전체 수치는 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

### 남은 과제

- 콘솔 실기 미검증: 패드 연결 해제·재연결, Switch 버튼 위치
- 플랫폼 유저 연동(PS5·Xbox 초기 유저, Switch 컨트롤러 설정 화면)
- 분실 시 일시정지 UI, 장치별 버튼 아이콘
- Title·Download 씬에 직접 배치한 버튼은 Static UI가 아니어서 패드로 조작할 수 없다.
- P0 프로브는 컨텍스트 누수를 Actor 기준으로 센다. Actor 밖에서 등록한 컨텍스트의 누수는 잡지 못한다.
- 부팅 씬 구성(Global이 `Test.unity`, `FeatureSample.unity`, `TurnBattleSample.unity`에 있음)

전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
