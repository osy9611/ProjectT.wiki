# UI System

모든 UI는 `UIBase` 하나를 상속하고 `eUIContainerType`(Static, Dynamic, System)으로 분류한다. 생성, 표시, 해제의 수명과 Static 스택은 `UIContainer`가 소유하고, 공개 진입점은 `UIManager`(`Global.UI`)다. 같은 UI의 비동기 생성은 하나로 공유하고, 씬이 바뀌면 System UI만 남기며, 보이는 Static 최상단이 있는 동안 게임 입력을 막는다.

이 페이지는 UI 시스템의 설계 이유와 UI를 만들고 여는 개발자가 알아야 할 계약을 요약한다. 위젯 종류, 공개 진입점, 바인딩·패드 선택 대상·프리팹 루트 규칙, HUD의 상세 문서는 [구조 문서의 UI](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#ui)다. 입력 포커스를 받는 쪽의 계약은 [Input System](https://github.com/osy9611/ProjectT/wiki/Input-System)에 있다.

## 이전 구조는 UI 종류마다 관리 코드가 따로 있고 스택과 수명을 호출자가 맞췄다

- Project J는 Scene, Popup, Element UI를 따로 관리해 코드가 많았다. UI가 씬 단위로 서로 묶여 있어 UI 하나만 따로 열거나 재사용하기 어려웠다.
- 첫 ProjectT 판은 스택이 공개 필드 `List<UIBase> UIStack`이었고, 호출자가 `UIManager.RegisterStackUI`로 직접 등록했다. `CreatWidgetAsync`, `FindWiget` 같은 오타가 공개 API에 남아 있었다.
- 같은 UI를 동시에 비동기로 요청하면 각각 로드하고 생성했다. 취소 토큰과 종료 확인이 없었다.
- 모든 UI 프리팹을 `dontDestroy: true`로 로드해 씬이 바뀌어도 해제되지 않았다.
- `RemoveWidget`은 `OnHide`만 호출하고 목록에서 뺐다. 오브젝트를 파괴하지 않았고 이전 UI도 복원하지 않았다.

## 모든 UI는 UIBase 하나이고 UIContainer가 저장소와 Static 스택을 소유한다

| 구성 요소 | 책임 |
| --- | --- |
| `UIManager` | 공개 진입점이다. 위젯 생성·조회·제거, 씬 전환 정리(`ClearTransientWidgets`), UI 입력 차단(`SetInputAllowed`), HUD 대여와 프레임별 위치 갱신을 맡는다 |
| `UIContainer` | `UIManager` 내부 객체다. UI 카메라와 2D 캔버스, 레이어 루트, 위젯 저장소(`uiDatas`), 진행 중 생성(`pending`), Static 스택, 포커스를 소유한다 |
| `UIBase` | 위젯의 기반 컴포넌트다. `OnEnter`, `OnShow`, `OnHide`, `OnLeave` 훅, 필수 바인딩(`Bind<T>`), 패드 첫 선택 대상(`firstSelected`)을 가진다 |
| `UIDefine` | `eUIType`마다 Addressables 경로를 정한다. 정의되지 않은 타입은 `ArgumentOutOfRangeException`이다 |
| `UISafeArea` | 안전 영역을 패널 앵커로 적용한다. 위젯 루트의 앵커는 `UIContainer`가 다시 설정하므로 루트 아래 패널에 붙인다 |
| `ComHudAgent` | 월드 pivot을 따라가는 HUD다. 앱 Scope 풀에서 대여하고 `Release()`로 반납한다 |

`UIContainer`는 2D 캔버스 아래에 레이어 루트를 Static, HUD, Dynamic, System 순서로 만든다. 뒤에 있는 루트가 앞에 그려지므로 System UI가 항상 맨 위에 보인다. HUD는 위젯 분류가 아니라 레이어 루트 하나다.

| 분류 | 스택 | 씬 전환 | 프리팹 소유 Scope |
| --- | --- | --- | --- |
| Static | 들어간다. 최상단만 보이고, 보이는 최상단이 입력 포커스를 갖는다 | 제거 | 씬 Scope |
| Dynamic | 들어가지 않는다. `Show()` 때 같은 레이어의 맨 앞으로 간다 | 제거 | 씬 Scope |
| System | 들어가지 않는다. `Show()` 때 같은 레이어의 맨 앞으로 간다 | 유지 | 씬 Scope와 앱 Scope |

## UI는 공유 생성, 등록, 표시 순서로 열리고 닫기와 정리는 해제 경로 하나를 지난다

아래 두 그림은 UI 하나를 만들어 보이고 닫아 정리할 때까지를 `UIContainer` 코드의 호출 순서대로 그렸다. 첫 그림은 `CreateWidget`과 `CreateWidgetAsync`의 생성이고, 둘째 그림은 표시부터 닫기, 제거, 씬 전환 정리, 매니저 종료까지 정리 범위가 넓어지는 순서다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![UI는 공유 생성, 등록, 표시 순서로 열리고 닫기와 정리는 해제 경로 하나를 지난다 1](images/ui-system-1.svg)

그림에 담지 않은 조건은 다음과 같다.

- 요청 검사는 매니저가 종료 중이거나 정리 중이면 생성을 거부한다. 수명 토큰이 취소됐으면 `OperationCanceledException`, 정리 중이면 `InvalidOperationException`이다.
- 동기 `CreateWidget`도 진행 중 생성으로 등록한다. 그래서 `OnEnter` 안에서 들어온 같은 타입의 비동기 요청이 그 결과에 합류하고, 제거와 정리가 등록 전에 생성을 취소할 수 있다.
- 비동기 생성의 결과가 요청한 제네릭 타입이 아니면 그 호출자는 `InvalidOperationException`을 받는다.
- 대기자가 모두 취소한 뒤 생성이 실패하면 `Forget(Global.LogException)` 경계가 한 번 보고한다. 취소로 끝나면 보고하지 않는다.

![UI는 공유 생성, 등록, 표시 순서로 열리고 닫기와 정리는 해제 경로 하나를 지난다 2](images/ui-system-2.svg)

그림에 담지 않은 조건은 다음과 같다.

- Dynamic과 System의 `Show()`는 스택과 포커스를 바꾸지 않는다. 이미 보이는 UI를 다시 `Show()`하면 맨 앞으로만 옮기고 `OnShow`를 다시 부르지 않는다.
- 정리 중이거나 종료된 컨테이너의 `Show()`는 예외다. 해제된 UI의 `Show()`도 예외다.
- `Hide(false)`는 이전 Static UI를 복원하지 않고 스택에서 빼기만 한다. 아래 UI는 비활성으로 남고 포커스는 해제된다.
- 제거, 씬 전환 정리, 종료, 생성 실패, 외부 `Destroy`는 모두 `ReleaseWidget` 하나를 지난다. 해제는 한 번만 실행되고, 해제된 UI의 `Hide()`는 아무것도 하지 않는다.
- 씬 전환 정리와 종료는 같은 정리 함수를 쓴다. 씬 전환 정리에서 콜백이 실패해도 나머지 UI를 파괴한 뒤 `AggregateException`을 던진다. 정리 중의 재진입은 무시한다.
- 매니저 종료는 HUD를 반납하지 않고 분리만 한다. 인스턴스는 루트 파괴와 풀 정리가 처리한다.

## 호출자는 Global.UI로 위젯을 만들고 Show와 Hide로 스택을 움직인다

- 위젯은 `Global.UI.CreateWidget<T>(type)`이나 `CreateWidgetAsync<T>(type, cancelToken)`로 만들고, `FindWidget<T>`로 찾고, `RemoveWidget(type)`으로 제거한다. 새로 만든 UI는 비활성 상태이고 `Show()`를 불러야 보인다.
- 같은 타입의 비동기 요청은 같은 인스턴스를 받는다. 호출자의 토큰을 취소하면 그 호출자의 대기만 끝나고 공유 생성은 계속된다. 비동기 생성이 진행 중인 타입을 동기 `CreateWidget`으로 요청하면 `InvalidOperationException`이다.
- 위젯 구현은 `OnShow`와 `OnHide`를 반드시 구현하고, 필요하면 `OnEnter`와 `OnLeave`를 재정의한다. `OnEnter`는 인스턴스마다 한 번, `OnLeave`는 해제될 때 한 번 호출된다. 가려진 Static UI는 `OnHide`를 받고, 복원될 때 `OnShow`를 다시 받는다.
- 바인딩은 `OnEnter`에서 `Bind<T>(typeof(eEnum))`로 한다. 대상이 하나라도 없으면 예외이고, 그 UI는 등록되지 않고 파괴된다.
- 프리팹 루트는 활성 상태로 저장한다. 비활성 루트는 인스턴스를 만들기 전에 거절한다.
- `WidgetStack`은 읽기 전용이고 `TopWidget`은 스택 최상단이다. 스택은 `Show()`, `Hide()`, 제거로만 바뀐다.
- `OnShow`가 실패하면 그 UI는 최상단에 열린 채 남고 예외가 전파된다. 호출자는 `Hide()`로 닫을 수 있다.
- 씬 전환은 `SceneManager`가 언로드 전에 `ClearTransientWidgets()`를 부른다. 이전 씬 오브젝트를 참조하는 UI는 Static이나 Dynamic으로 만든다. System UI는 씬 전환 뒤에도 남는다.
- `SetInputAllowed(false)`는 2D 캔버스의 `CanvasGroup`을 막아 UI 입력을 받지 않게 한다. 씬 전환이 이 값을 바꾸고, 전환이 끝나면 다시 허용한다.
- HUD는 `GetHud<T>`나 `GetHudAsync<T>`로 대여하고 그 Actor가 `ComHudAgent.Release()`로 반납한다. 씬 전환은 HUD를 반납하지 않는다.

위젯 종류별 동작, 바인딩 규칙, 패드 선택 대상 순서, 생성 실패 보고, HUD 위치 갱신은 [구조 문서의 UI](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#ui)를 따른다.

## 수명은 씬이 아니라 UI 분류로 나누고 상태를 콜백보다 먼저 바꾼다

- **씬마다 UI를 소유시키지 않는다.** System UI는 앱 동안 남기고 나머지는 씬 전환 때 지운다. 씬마다 UI를 소유시키면 공통 UI의 수명이 씬 전환 순서에 묶여서 이 설계는 버렸다.
- **System UI의 앱 Scope 소유는 등록 직전에 추가한다.** 실패할 수 있는 단계를 모두 지난 뒤에 추가해야 생성이 실패했을 때 앱 Scope에 참조가 남지 않는다.
- **같은 타입의 생성은 하나로 공유한다.** 결과는 여러 번 기다릴 수 있는 `UniTaskCompletionSource`로 넘기고, 호출자 취소는 공유 생성을 취소하지 않는다. 대기자가 모두 떠난 뒤의 실패는 결과를 받을 곳이 없으므로 `Forget(Global.LogException)` 경계가 한 번 보고하고, 취소는 보고하지 않는다.
- **표시 순서, 스택, 포커스를 `OnShow`보다 먼저 반영한다.** `OnShow`에서 다른 UI를 열 수 있으므로, 상태를 먼저 바꿔야 나중에 연 UI가 앞에 남는다. 가려진 UI도 숨김으로 보아 복원될 때 `OnShow`를 다시 받게 했다.
- **해제 경로는 `ReleaseWidget` 하나다.** 제거, 정리, 생성 실패, 외부 `Destroy`가 모두 이 함수를 지난다. 등록, 스택, 이전 UI 복원을 끝낸 뒤 `OnHide`와 `OnLeave`를 부르므로 콜백이 실패해도 스택과 포커스가 일관되게 남는다.
- **프리팹 루트는 활성이어야 한다.** `OnDestroy`는 활성화된 적 있는 오브젝트에서만 불리므로, 외부 `Destroy`에도 해제 경로가 돌게 하기 위해서다.
- **포커스는 보이는 Static 최상단이 생기거나 없어질 때만 알린다.** `Global.Input.SetUIFocused`는 그때만 호출하고, 최상단이 바뀌면 패드 선택 대상만 옮긴다. `Hide(false)`로 남은 비활성 UI는 포커스로 보지 않아 게임 입력을 막지 않는다.
- **HUD 반납은 Actor만 한다.** 씬 전환에서 `UIManager`가 HUD를 반납하면, 앱 Scope Actor가 반납된 HUD를 계속 쓰고 그 HUD가 다른 Actor에게 대여될 수 있다. 그래서 추적하지 않는 HUD를 반납하면 예외로 막는다.
- **HUD 컴포넌트는 대여 전에 검사한다.** 대여한 뒤 검사하면 실패할 때 반납하고 던져야 해서 부분 상태가 생긴다. 검사 순서를 바꿔 catch 없이 해결했다.
- **선택 대상 API는 InputManager로 옮기지 않았다.** 무엇을 선택할지는 UI의 책임이고 EventSystem은 공유 인프라라서 소유를 나눴다. 입력 차단 소유권, 공통 뒤로 가기, 닫기 애니메이션 상태도 실제 사용 사례가 생길 때 추가한다.

## UITests가 생성 공유, 스택 복원, 포커스, 정리 중 실패를 검사한다

이 동작을 확인하는 콘솔 테스트와 Unity 테스트, 실행 방법은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 생성 공유, 표시, 해제는 UIContainer의 세 함수에 있다

`UIContainer.CreateWidgetAsync()`는 같은 타입의 진행 중 생성에 합류하거나 새 생성을 시작하고, 호출자마다 따로 기다린다.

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
        if (result is T typed)
            return typed;

        throw new InvalidOperationException($"UI {type} is not {typeof(T).Name}.");
    }
    finally
    {
        creation.Waiters--;
    }
}
```

`UIContainer.ShowWidget()`은 `OnShow`보다 먼저 표시 순서, 스택, 포커스를 바꾸고 가려진 UI를 숨긴다. 등록 확인은 생략했다.

```csharp
internal void ShowWidget(UIBase widget)
{
    EnsureAvailable();
    // ...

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

`UIContainer.ReleaseWidget()`은 모든 해제 경로가 지나는 함수다. 상태를 모두 정리한 뒤 콜백을 부른다.

```csharp
// 모든 해제 경로(Remove, 정리, 생성 실패, 외부 Destroy)가 이 함수를 거친다.
internal void ReleaseWidget(UIBase widget)
{
    if (!widget.MarkReleasedInternal())
        return;

    bool wasCurrent = TopWidget == widget;
    uiStack.Remove(widget);
    if (uiDatas.TryGetValue(widget.UIType, out var registered) && ReferenceEquals(registered, widget))
        uiDatas.Remove(widget.UIType);

    widget.gameObject.SetActive(false);

    // 상태를 모두 정리한 뒤 콜백을 실행해 콜백이 실패해도 스택·포커스가 일관되게 남는다.
    if (wasCurrent)
        RestorePreviousInternal();

    widget.HideInternal();
    widget.LeaveInternal();
}
```
