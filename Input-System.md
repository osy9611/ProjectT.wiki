# Input System

입력 에셋, 장치 페어링, EventSystem, 입력 허용 판정은 `InputManager`(`Global.Input`) 하나가 소유한다. Actor는 `InputContext`를 등록만 하고, `Active`인 동안에만 우선순위 순으로 입력을 받는다.

세부 규칙은 [구조 문서의 Input](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#input)과 [Actor 생명주기 문서의 입력 컨텍스트](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#입력-컨텍스트는-actor가-active인-동안만-입력을-받는다)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 Actor마다 입력 에셋을 복제하고 UI와 게임 입력을 따로 받았다

- Actor마다 에셋을 `Instantiate`해서, Actor가 반납되거나 씬이 바뀌면 페어링 상태가 사라졌다.
- UI는 EventSystem의 기본 액션을, 게임은 복제 에셋을 써서 패드 A 한 번에 `UI/Submit`과 `Player/Jump`가 함께 실행됐다.
- 씬의 입력 잠금(`SceneBase.InputAllowedChanged`)을 Actor마다 구독해 따로 계산했다.
- `Controller.AddEvent`는 콜백을 액션에 직접 붙여 우선순위와 소비가 없었다.

## InputManager 하나가 에셋, 유저, EventSystem, 허용 판정을 소유한다

| 구성 요소 | 책임 |
| --- | --- |
| `InputManager` | 공개 진입점. 페어링, 장치 전환·분실 판정, 허용 판정을 맡는다 |
| `Controller` | 등록된 컨텍스트에 우선순위와 소비 규칙으로 입력을 전달한다 |
| `InputContext` | 이름과 우선순위를 가진 행동 묶음 |
| `ComBaseActor` | 자기 컨텍스트를 생명주기에 맞춰 붙이고 분리한다 |
| `UIContainer` | 보이는 Static 최상단이 바뀌면 UI 포커스를 알린다 |
| `SceneManager` | 전환 중에 `SetInputAllowed(false)`로 씬 잠금을 건다 |

## 컨텍스트는 Active인 동안 붙고 허용 판정은 상태가 바뀔 때마다 다시 계산한다

왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 요청이 거부되거나 입력이 막혔을 때의 결과다.

![입력 컨텍스트 흐름](images/input-system-1.svg)

둘째 그림의 가운데 세 상자는 순서가 아니라 `ApplyInputStateInternal`을 다시 부르는 진입점이다.

![입력 허용 판정 흐름](images/input-system-2.svg)

## 호출자는 Actor에 컨텍스트를 등록하고 장치 변경은 통지로 받는다

- Actor는 `OnInit`에서 만든 컨텍스트를 `RegisterInputContext`로 한 번 등록한다.
- Actor가 아닌 코드는 `Global.Input.AddContext`와 `RemoveContext`로 직접 붙이고 뗀다.
- 우선순위가 높은 컨텍스트부터 입력을 받고, `consume`이면 아래 컨텍스트에 전달하지 않는다.
- 게임 입력이 막히면 Actor는 `Active`인 채로 `onReset`을 받으므로 `onReset`은 멱등이어야 한다.
- 장치 변경은 [Notification](https://github.com/osy9611/ProjectT/wiki/Notification)의 `InputControlsChanged`, `InputDeviceLost`, `InputDeviceRegained`로 받는다.

## 입력 에셋을 하나로 두고 허용 판정을 한 함수에 모았다

- **`InputSystem.actions`를 복제하지 않고 직접 쓴다.** 페어링 상태를 Actor와 씬보다 오래 유지하려면 에셋 소유자가 하나여야 한다.
- **허용 판정은 `ApplyInputStateInternal` 한 곳에서 한다.** 씬 잠금, UI 포커스, 장치 분실, 전환 프레임이 서로 영향을 준다.
- **장치 전환은 눌림 기준을 넘은 버튼으로만 한다.** 노이즈 컨트롤과 미세 입력으로 장치가 바뀌지 않게 한다.
- **Switch에서는 UI의 패드 바인딩만 맞바꾼다.** 오른쪽 버튼(A)을 확인으로 하면서 키보드 바인딩과 `Player` 맵은 위치 기준을 유지한다.

## 모든 허용 판정은 한 함수에서 계산한다

`InputManager.ApplyInputStateInternal()`이 그 함수다.

```csharp
private void ApplyInputStateInternal()
{
    switchPending = Time.frameCount <= switchFrame;
    navigationAllowed = uiFocused && Time.frameCount > focusFrame && !switchPending;
    uiInputModule.enabled = sceneInputAllowed;
    eventSystem.sendNavigationEvents = navigationAllowed;
    Controller.SetInputAllowed(sceneInputAllowed && !uiFocused && !IsDeviceLost && !switchPending);
}
```
