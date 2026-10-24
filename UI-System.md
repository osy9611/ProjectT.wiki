# UI System

UI의 수명과 Static 스택은 `UIContainer`가 소유하고, 공개 진입점은 `UIManager`(`Global.UI`)다. 씬이 바뀌면 System UI만 남고, 보이는 Static 최상단이 있는 동안 게임 입력이 막힌다.

세부 규칙은 [구조 문서의 UI](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#ui)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 스택과 수명을 호출자가 맞췄다

- Project J는 UI가 씬 단위로 묶여 따로 열거나 재사용하기 어려웠다.
- 첫 ProjectT 판은 공개 필드 `UIStack`에 호출자가 `RegisterStackUI`로 직접 등록했다.
- 프리팹을 모두 `dontDestroy: true`로 로드해 씬이 바뀌어도 해제되지 않았다.
- `RemoveWidget`은 `OnHide`만 부르고 목록에서 뺄 뿐 파괴도 이전 UI 복원도 하지 않았다.

## UIContainer가 위젯 저장소와 Static 스택을 소유한다

| 구성 요소 | 책임 |
| --- | --- |
| `UIManager` | 공개 진입점. 씬 전환 정리, UI 입력 차단, HUD 대여와 위치 갱신도 맡는다 |
| `UIContainer` | 캔버스, 레이어 루트, 위젯 저장소, 진행 중 생성, 스택, 포커스 |
| `UIBase` | 위젯의 기반 컴포넌트. 수명 훅과 필수 바인딩을 가진다 |
| `ComHudAgent` | 월드 pivot을 따라가는 HUD. 앱 Scope 풀에서 대여한다 |

| 분류 | 스택 | 씬 전환 | 프리팹 소유 Scope |
| --- | --- | --- | --- |
| Static | 최상단만 보이고 입력 포커스를 갖는다 | 제거 | 씬 |
| Dynamic | 밖 | 제거 | 씬 |
| System | 밖 | 유지 | 씬과 앱 |

## UI는 공유 생성, 등록, 표시 순서로 열리고 모든 해제는 ReleaseWidget을 지난다

왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![UI 생성 흐름](images/ui-system-1.svg)

![UI 표시와 해제 흐름](images/ui-system-2.svg)

- 동기 생성도 진행 중 생성으로 등록해, `OnEnter` 안의 같은 타입 비동기 요청이 그 결과에 합류한다.
- 씬 전환 정리와 종료는 같은 정리 함수를 쓰며 그 안의 재진입은 무시한다.

## 호출자는 Global.UI로 만들고 Show와 Hide로 스택을 움직인다

- 새로 만든 UI는 비활성이라 `Show()`해야 보인다.
- 같은 타입의 비동기 요청은 같은 인스턴스를 받고, 호출자 취소는 그 호출자의 대기만 끝낸다.
- 바인딩은 `OnEnter`에서 `Bind<T>(typeof(eEnum))`로 한다.
- 프리팹 루트는 활성 상태로 저장한다.
- 이전 씬 오브젝트를 참조하는 UI는 Static이나 Dynamic으로 만든다.

## 수명은 UI 분류로 나누고 상태를 콜백보다 먼저 바꾼다

- **씬이 UI를 소유하지 않는다.** 소유하면 공통 UI의 수명이 씬 전환 순서에 묶인다.
- **표시 순서, 스택, 포커스를 `OnShow`보다 먼저 바꾼다.** `OnShow`에서 연 UI가 앞에 남아야 한다.
- **`ReleaseWidget`은 등록, 스택, 복원을 정리한 뒤 콜백을 부른다.** 콜백이 실패해도 스택과 포커스가 맞는다.
- **포커스는 보이는 Static 최상단이 생기거나 없어질 때만 알린다.** 최상단이 바뀔 때마다 게임 입력을 다시 판정하지 않게 한다.
- **HUD는 Actor만 반납한다.** 씬 전환이 반납하면 앱 Scope Actor가 쓰는 HUD가 다른 Actor에게 대여될 수 있다.

## 표시 상태는 OnShow보다 먼저 바뀐다

`UIContainer.ShowWidget()`은 표시 순서, 스택, 포커스를 바꾸고 가려진 UI를 숨긴 뒤 `OnShow`를 부른다.

```csharp
internal void ShowWidget(UIBase widget)
{
    // ...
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

        if (covered != null)
            covered.HideInternal();
    }

    widget.ShowInternal();
}
```
