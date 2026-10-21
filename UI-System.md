# UI System

모든 UI를 `UIBase` 하나로 만들고 `eUIContainerType`(Static, Dynamic, System)으로 분류하는 UI 시스템이다. 생성, 표시, 제거의 수명과 Static 스택의 소유권은 `UIContainer` 한 곳에 있고, 공개 진입점은 `UIManager`(`Global.UI`)다. HUD는 위젯 분류가 아니라 레이어 루트이고, Actor가 대여하고 반납한다.

## Project J에서 무엇이 문제였나

Scene, Popup, Element UI가 따로 관리되어 코드가 많았고, UI가 씬 단위로 서로 묶여 있어 하나만 따로 열거나 재사용하기 어려웠다. Project T 초기 버전도 스택이 공개 필드여서 외부에서 직접 등록했고, 같은 UI를 동시에 요청하면 각각 로드·생성했다. 모든 UI 프리팹을 씬과 관계없이 남겨 해제하지 않았고, `RemoveWidget`은 오브젝트를 파괴하지도 이전 UI를 복원하지도 않았다.

## 구조

```text
UIManager (Global.UI)
 ├─ huds: 대여 중인 ComHudAgent 목록
 └─ UIContainer
     ├─ 2DUICam, Canvas2D (CanvasGroup으로 입력 차단)
     │   ├─ Static   ← 스택, 최상단만 표시
     │   ├─ HUD      ← AppScope 풀에서 대여
     │   ├─ Dynamic
     │   └─ System   ← 앱 Scope, 씬 전환 뒤에도 유지
     ├─ uiDatas: eUIType별 UIBase
     └─ pending: eUIType별 PendingCreation (생성 공유)
```

레이어 루트는 위 순서대로 놓이고, 뒤에 있는 루트가 앞에 그려진다.

| 분류 | 스택 | 씬 전환 | 프리팹 소유 Scope |
| --- | --- | --- | --- |
| Static | 들어간다. 최상단만 보이고 입력 포커스를 갖는다 | 제거 | 씬 Scope |
| Dynamic | 들어가지 않는다. `Show()` 때 같은 레이어의 맨 앞으로 간다 | 제거 | 씬 Scope |
| System | 들어가지 않는다. `Show()` 때 같은 레이어의 맨 앞으로 간다 | 유지 | 씬 Scope와 앱 Scope |

| 구성 요소 | 책임 |
| --- | --- |
| `UIManager` | 공개 진입점이다. 위젯 생성·조회·제거, 씬 전환 정리, 입력 차단, HUD 대여와 프레임별 위치 갱신 |
| `UIContainer` | 위젯 저장소와 Static 스택을 소유한다. 생성 공유, 레이어 루트, 표시 순서, 이전 UI 복원, 포커스 갱신 |
| `UIBase` | `OnEnter`, `OnShow`, `OnHide`, `OnLeave` 훅과 필수 바인딩, 패드 첫 선택 대상 |
| `ComHudAgent` | 월드 pivot을 따라가는 HUD다. `Release()`로 반납한다 |

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| 생성 | 기존 인스턴스가 있으면 재사용한다. 새 UI는 `OnEnter`가 성공한 뒤에 등록하고, 실패하면 파괴한다. 같은 타입의 동시 요청은 같은 인스턴스를 받고, 호출자 취소는 그 호출자의 대기만 끝낸다 |
| 표시 | 표시 순서, 스택, 포커스를 `OnShow`보다 먼저 반영한다. 가려진 Static UI는 `OnHide`를 받고, `Hide()`로 복원될 때 `OnShow`를 다시 받는다 |
| 씬 전환 | `SceneManager`가 언로드 전에 `ClearTransientWidgets()`를 호출한다. 진행 중인 생성은 모두 취소하고 이미 등록된 System UI만 남긴다. HUD는 건드리지 않는다 |
| 포커스 | 보이는 Static 최상단이 생기거나 없어질 때만 `Global.Input.SetUIFocused`를 호출하고 패드 선택 대상을 옮긴다 |
| HUD | 프리팹을 `AppScope`로 로드하고 풀에서 대여한다. 반납은 `ComHudAgent.Release()`로만 한다. 종료 때는 HUD를 분리만 한다 |

진입점 요약은 [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md)의 UI 절에, 입력 포커스 쪽 계약은 [Input System](https://github.com/osy9611/ProjectT/wiki/Input-System)에 있다.

## 설계 결정

**씬마다 UI를 소유시키지 않고 분류로 수명을 나눈다.** System은 앱 동안 유지하고 나머지는 전환 단위로 지운다. 씬마다 UI를 소유시키면 공통 UI의 수명이 씬 전환 순서에 묶여서 이 설계는 버렸다.

**System UI의 앱 Scope 소유는 등록 직전에 추가한다.** 생성이 중간에 실패하면 앱 Scope에 참조가 남지 않게 하기 위해서다.

**바인딩은 필수 참조다.** 이름이 맞는 자식이 없으면 `OnEnter`에서 예외로 드러난다. 모든 참조를 확인한 뒤에 등록하므로 실패한 뒤 다시 시도할 수 있다.

**HUD 반납은 Actor만 한다.** 씬 전환에서 `UIManager`가 반납하자, 앱 Scope Actor가 반납된 HUD를 계속 쓰고 그 HUD가 다른 Actor에게 대여된 뒤 잘못 반납됐다. 지금은 추적하지 않는 HUD를 반납하면 예외다.

**HUD 컴포넌트는 대여 전에 검사한다.** 대여한 뒤 검사하면 실패할 때 반납하고 던져야 해서 부분 상태가 생겼다. 검증 순서를 바꿔 catch 없이 해결했다.

**선택 대상 API는 InputManager로 옮기지 않았다.** 무엇을 선택할지는 UI의 책임이고, EventSystem은 공유 인프라라서 소유를 나눴다. 입력 차단 소유권, 공통 뒤로 가기, 닫기 애니메이션 상태도 실제 사용 사례가 생길 때 추가한다.

## 대표 코드

Static 스택 표시다. 등록 확인은 생략했다. `Client/Assets/Script/UGUI/UI/UIContainer.cs`

```csharp
internal void ShowWidget(UIBase widget)
{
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

HUD 대여다. 프리팹을 먼저 검사해 실패할 때 반납할 인스턴스가 생기지 않게 한다. `Client/Assets/Script/Managers/UIManager.cs`

```csharp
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

## 이력

- 2026-09-21 스택을 `UIContainer` 안으로 옮기고 읽기 전용 뷰만 공개했다. `PendingCreation`으로 생성을 공유하고, System UI만 앱 Scope로 로드하게 했다([`b12b7512`](https://github.com/osy9611/ProjectT/commit/b12b75121d94d78a16b66263077f2f35c67f9dec)).
- 2026-10-03 보이는 Static 최상단이 바뀔 때만 입력 포커스를 알리고 패드 선택 대상을 옮기게 했다([`020a21ec`](https://github.com/osy9611/ProjectT/commit/020a21ec05acc22719c025863c13d100e82d437f)).
- 2026-10-18 HUD 반납을 Actor의 `ComHudAgent.Release()`로 일원화했다([`91f5d572`](https://github.com/osy9611/ProjectT/commit/91f5d57242836c5bd019f7346c606075f236574e)).
- 2026-10-18 `eUIContainerType`에서 HUD를 빼고 표시 레이어를 `UIContainer`의 private enum으로 분리했다. 프리팹에 저장된 값은 그대로다([`7c839659`](https://github.com/osy9611/ProjectT/commit/7c839659462f562324086177321b04b35e6d6bf7)).

## 검증과 남은 과제

- 검증: 콘솔 테스트 `UITests`와 Unity 테스트 `P0FeatureSample`의 `ui` 검사 그룹, `UIContainerStackAndNativeActivation`이 다룬다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)과 [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)에 있다.
- 남은 과제: HUD API가 pivot 하나를 쓰려고 `PivotInfo` 전체를 받고, pivot이 Actor 반납보다 먼저 파괴되면 위치 갱신이 매 프레임 예외를 낸다. `UIManager`의 위젯 API 전달과 `AttachWidget`의 롤백 catch는 판단 후 유지했다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
