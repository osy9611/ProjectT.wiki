# Input System

입력 에셋, 유저-장치 페어링, UI와 게임 입력의 허용 판정을 `InputManager`(`Global.Input`) 하나가 소유하는 입력 시스템이다. 콘솔 패드와 주 유저 1명을 대상으로 하고, PC 키보드·마우스는 개발과 검증용으로 함께 지원한다.

## Project J에서 무엇이 문제였나

Actor마다 입력 에셋을 복제해서, Actor가 반납되거나 씬이 바뀌면 페어링과 연결 해제 상태가 사라졌다. UI는 EventSystem의 기본 액션을, 게임은 Actor의 복제 에셋을 따로 써서 패드 A 한 번에 `UI/Submit`과 `Player/Jump`가 함께 실행됐다. 씬의 입력 잠금은 Actor마다 구독해 따로 계산했고, 입력 콜백에는 우선순위나 소비 개념이 없었다.

## 구조

```text
Global.Input (InputManager, 가장 먼저 등록되어 Global.Awake 안에서 Ready)
 ├─ InputSystem.actions (프로젝트 전역 에셋, 복제하지 않음)
 ├─ InputUser 1명: 페어링, 자동 전환, 분실·복구, CurrentDevice
 ├─ EventSystem + InputSystemUIInputModule (같은 에셋의 UI 맵)
 ├─ ApplyInputStateInternal
 │    게임 입력 = 씬 허용 && !UI 포커스 && !장치 분실 && !전환 프레임
 │    UI 모듈   = 씬 허용
 │    UI 탐색   = UI 포커스 && 포커스 다음 프레임 && !전환 프레임
 └─ Controller (Player 맵, InputContext를 우선순위 순으로 호출)
        ▲ AddContext, RemoveContext (ComBaseActor가 활성화·비활성화에 맞춰 호출)
UIContainer  ── 보이는 Static 최상단 변화: SetUIFocused, 패드 선택 대상 지정
SceneManager ── 전환 잠금: SetInputAllowed
```

| 구성 요소 | 책임 |
| --- | --- |
| `InputManager` | 공개 진입점 `AddContext`, `RemoveContext`, `SetInputAllowed`, `CurrentDevice`, `IsDeviceLost`. 페어링, 분실 판정, EventSystem 소유, 입력 허용 판정, Switch 확인·취소 교체 |
| `Controller` | `Player` 맵 전용 sealed 클래스이고 `InputManager`가 internal로 소유한다. 등록된 컨텍스트에 우선순위와 소비 규칙으로 입력을 전달한다 |
| `InputContext` | 이름과 우선순위를 가진 행동 묶음. `Bind(path, callback, events, consume, onReset)`로 정의한다 |
| `ComBaseActor` | 자기 컨텍스트 목록을 갖고, 활성화 때 `Global.Input.AddContext`로 추가하고 비활성화·반납·파괴 때 분리한다 |
| `UIContainer` | 보이는 Static 최상단이 바뀌면 `SetUIFocused`로 알리고 패드 선택 대상을 지정·복원한다 |

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| 부팅 | `InputManager`는 동기로 초기화되고 맨 앞에 등록되어 `Global.Awake` 안에서 Ready가 된다. 다른 오브젝트의 `Awake`·`OnEnable`에서 바로 쓸 수 있다 |
| 허용 판정 | 모든 입력 허용 조건은 `ApplyInputStateInternal` 한 곳에서 계산한다. Static UI가 보이면 게임 입력을 막고, 다음 프레임부터 패드 탐색을 허용한다 |
| 컨텍스트 | 우선순위가 높은 컨텍스트부터 입력을 받고, `consume`이면 아래 컨텍스트에 전달하지 않는다. 이미 다른 곳에 등록된 컨텍스트를 다시 등록하면 예외다 |
| 장치 | 페어링된 장치가 하나도 남지 않을 때만 분실로 보고 게임 입력만 막는다. 장치 변경은 [Notification](https://github.com/osy9611/ProjectT/wiki/Notification)으로 통지한다 |
| 리셋 | 등록·소유 같은 상태를 먼저 확정하고 `onReset`은 마지막에 실행한다. 예외가 나면 남은 리셋은 다음 전체 리셋에서 전달되므로 `onReset`은 멱등이어야 한다 |

장치 정책과 허용 조건의 세부는 [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md)의 Input 절에, Actor 쪽 등록 시점은 [actor-lifecycle.md](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md)에 있다.

## 설계 결정

**입력 에셋을 복제하지 않고 `InputSystem.actions`를 직접 쓴다.** 페어링 상태를 Actor와 씬보다 오래 유지하려면 에셋 소유자가 하나여야 한다. Actor마다 `Instantiate`하던 방식은 버렸다.

**Input을 가장 먼저 등록한다.** 별도 대기 로직 없이 Actor 활성화 시점에 `Global.Input`이 Ready임을 보장하는 가장 단순한 방법이다.

**장치 변경은 새 C# 이벤트를 만들지 않고 기존 Notification으로 통지한다.** `InputControlsChanged`, `InputDeviceLost`, `InputDeviceRegained` 세 id를 쓴다.

**씬 잠금 기본값은 허용이다.** 처음에는 차단으로 두었다가 바꿨다. 부팅 씬은 SceneManager 전환 없이 UI 버튼으로 다음 씬으로 넘어가므로, 기본값이 차단이면 부팅 씬을 빠져나갈 수 없었다.

**전환 프레임에는 게임 입력과 탐색을 함께 막는다.** 장치를 바꾼 입력은 상태가 반영되기 전에 전달되어 액션도 발동시킨다. 그 프레임을 막지 않으면 장치 전환 한 번이 의도하지 않은 입력이 된다.

**`InputManager`를 나누지 않았다.** 분실·포커스 상태를 공유하는 단일 판정이 핵심이라, 지금 나누면 연동 비용만 생긴다. PC 포인터 이동으로 장치를 전환하는 방안도 개발 편의라서 넣지 않았다.

## 대표 코드

입력 허용 판정이다. `Client/Assets/Script/Managers/InputManager.cs`

```csharp
internal void SetUIFocused(bool focused)
{
    if (focused && !uiFocused)
        focusFrame = Time.frameCount;

    uiFocused = focused;
    ApplyInputStateInternal();
}

private void ApplyInputStateInternal()
{
    switchPending = Time.frameCount <= switchFrame;
    navigationAllowed = uiFocused && Time.frameCount > focusFrame && !switchPending;
    uiInputModule.enabled = sceneInputAllowed;
    eventSystem.sendNavigationEvents = navigationAllowed;
    Controller.SetInputAllowed(sceneInputAllowed && !uiFocused && !IsDeviceLost && !switchPending);
}
```

Actor는 컨텍스트를 만들어 등록만 한다. 추가와 분리는 `ComBaseActor`가 생명주기에 맞춰 한다. `Client/Assets/Script/Sample/SampleActor.cs`

```csharp
protected override void OnInit()
{
    context ??= new InputContext($"SampleActor{GetInstanceID()}", 0)
        .Bind("Player/Move", OnMoveInternal, eInputEvent.Performed | eInputEvent.Cancel, consume: false, onReset: () => MoveDirection = Vector2.zero)
        .Bind("Player/Jump", OnJumpInternal, eInputEvent.Performed, consume: false);

    RegisterInputContext(context);
    // ...
}
```

## 이력

- 2026-10-03 `InputContext`의 우선순위·소비 구조를 넣고 Actor 생명주기에 컨텍스트 등록을 연결했다([`4ccef66e`](https://github.com/osy9611/ProjectT/commit/4ccef66ed37998b092205e88ed693f525d855e6e)).
- 2026-10-03 `InputManager`가 Controller 하나를 소유하고, EventSystem과 UI 포커스, `InputUser` 페어링, 분실 통지, Switch 확인·취소 교체를 차례로 넣었다([`e891bba5`](https://github.com/osy9611/ProjectT/commit/e891bba58c134494dd5de51f370720265be11340), [`4bcdd06c`](https://github.com/osy9611/ProjectT/commit/4bcdd06c6aaa36aa2d6889fefd0a6f37309e708e)).
- 2026-10-04 입력 경로의 오류 집계를 없애고 상태를 먼저 확정한 뒤 콜백을 실행하는 순서로 바꿨다([`9be754d1`](https://github.com/osy9611/ProjectT/commit/9be754d1b8f8849b1ff8848eca5d8ffc114e84bb)).
- 2026-10-18 공개 진입점을 `Global.Input.AddContext`·`RemoveContext`로 옮기고, `Controller`의 같은 메서드를 internal로 내리고 클래스를 sealed로 바꿨다([`988dc96e`](https://github.com/osy9611/ProjectT/commit/988dc96e01710306946edfa8d99704b347bad1b7)).

## 검증과 남은 과제

- 검증: 콘솔 테스트 `LifecycleTests`의 `Controller*Tests`, `ActorInputTests`와 Unity 테스트 `P0FeatureSample`의 `input` 검사 그룹이 다룬다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)과 [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)에 있다.
- 남은 과제: 콘솔 실기에서 패드 연결 해제·재연결과 Switch 버튼 위치를 확인하지 않았고, 씬에 직접 배치한 버튼은 패드로 조작할 수 없다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
