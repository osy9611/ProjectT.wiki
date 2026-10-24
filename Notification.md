# Notification

`NotificationManager`는 통지 id별로 구독 목록을 두고, 통지할 때 그 id의 리스너 델리게이트를 등록 순서대로 직접 호출한다. 공개 API는 `Subscribe(id, listener, ownerToken)`와 `Publish(id)` 두 개이고, 구독 수명은 소유자의 취소 토큰이 정한다. 소유자 토큰이 취소된 구독은 그 순간부터 통지를 받지 않는다.

이 페이지는 통지 시스템의 설계 이유와 호출자가 알아야 할 계약을 요약한다. 공개 진입점과 구독·통지 계약의 상세 문서는 [구조 문서의 Notification](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#notification)이고, 수명 토큰 취소 뒤 새 작업을 거부하는 규칙은 [구조 문서의 종료](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#종료)에 있다.

## 이전 구조는 문자열로 메서드를 찾아 모든 핸들러를 호출했다

- 통지할 때마다 `NotifyToEventHandler("메서드명", ...)`가 연결된 모든 핸들러에서 `GetMethod`로 메서드를 찾아 `Invoke`했다. 메서드 이름이 틀리면 런타임에야 드러났고, 이름을 바꿔도 호출처를 검색할 수 없었다.
- 통지와 관계없는 핸들러까지 모두 순회했다.
- 리스너 예외는 잡아서 `InnerException`을 로그로 남기고 다음 핸들러로 진행했다.
- 핸들러가 `ConnectHandler`와 `DisconnectHandler`를 직접 호출해야 했고, `SceneBase`에도 핸들러 목록과 전달용 `ConnectHandler` API가 있었다.
- 예약 통지는 `WaitForNotifyInfo` 목록을 매 프레임 검사했고 취소할 수단이 없었다.

## NotificationManager 하나가 통지 id별 구독 목록을 가진다

| 구성 요소 | 책임 |
| --- | --- |
| `NotificationManager` | `Global.Notify`로 접근하는 공개 진입점이다. `NotificationId`별 `Subscription` 목록을 갖고, 종료할 때 모든 목록을 비운다 |
| `Subscription` | `NotificationManager` 내부의 `readonly struct`다. 리스너(`Action`)와 소유자 토큰만 담는다 |
| `NotificationId` | 통지 id enum이다. 지금은 입력 장치 통지 `InputDeviceLost`, `InputDeviceRegained`, `InputControlsChanged` 세 개만 정의한다. `None`은 공개 API에서 거부한다 |
| `InputManager` | 지금 유일한 통지처다. 장치 분실·복구와 장치 전환 때 `Global.IsReady`인 경우에만 통지한다 |

별도 이벤트 버스나 전달용 계층은 두지 않는다. 구독자는 `Global.Notify`를 직접 호출한다.

## 구독은 검사 뒤 목록 끝에 붙고 통지는 스냅샷을 순회한다

아래 두 그림은 `Subscribe`와 `Publish`를 `NotificationManager` 코드의 순서대로 그렸다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 갈라졌을 때의 결과다. 각 상자 아래 줄의 꼬리표는 검증 절 표의 꼬리표 열과 같다.

![구독은 검사 뒤 목록 끝에 붙고 통지는 스냅샷을 순회한다 1](images/notification-1.svg)

![구독은 검사 뒤 목록 끝에 붙고 통지는 스냅샷을 순회한다 2](images/notification-2.svg)

그림에 담지 않은 조건은 다음과 같다.

- 검사는 목록을 바꾸기 전에 끝난다. 잘못된 id는 `ArgumentOutOfRangeException`, null 리스너는 `ArgumentNullException`, Ready가 아닌 매니저는 `InvalidOperationException`, 수명 토큰이나 소유자 토큰이 이미 취소됐으면 `OperationCanceledException`이다.
- 소유자 토큰이 취소되면 그 구독은 즉시 통지를 받지 않고, 목록에서는 같은 id의 다음 `Subscribe`나 `Publish`에서 빠진다. 소유자가 취소된 리스너를 새 토큰으로 다시 구독하면 목록 끝에 새로 등록된다.
- 통지 중에 추가한 구독은 다음 통지부터 받는다. 리스너 안에서 같은 id를 다시 통지하면 안쪽 통지가 자기 스냅샷을 끝까지 돈 뒤 바깥 순회가 이어진다.

## 호출자는 소유자 토큰으로 구독 수명을 정하고 메인 스레드에서 통지한다

- 구독은 `Global.Notify.Subscribe(id, listener, ownerToken)`, 통지는 `Global.Notify.Publish(id)`로 한다. 둘 다 Unity 메인 스레드에서 호출한다.
- 소유자 토큰은 필수 인자다. 수동 해제 API는 없고, 구독을 끝내려면 그 토큰을 취소한다. 토큰은 어느 스레드에서 취소해도 된다. MonoBehaviour는 `GetCancellationTokenOnDestroy()`, 씬은 `SceneBase.LifetimeToken`처럼 소유자의 수명 토큰을 넘긴다.
- 같은 리스너를 다시 구독하면 무시한다. 델리게이트 비교라서 매번 새로 만드는 람다는 다른 리스너로 본다.
- 리스너는 인자를 받지 않는다. 필요한 상태는 리스너가 담당 매니저에서 읽는다. 예를 들어 `InputControlsChanged`를 받으면 `Global.Input.CurrentDevice`를 읽는다.
- 리스너 예외는 `Publish` 호출자에게 그대로 전파되고, 같은 통지의 남은 리스너는 호출되지 않는다.
- 매니저가 Ready가 아니거나 수명 토큰이 취소된 뒤에는 `Subscribe`와 `Publish`가 예외를 던진다. 매니저가 Ready가 되기 전일 수 있는 통지처는 `InputManager`처럼 `Global.IsReady`를 먼저 확인한다.

세부 계약은 [구조 문서의 Notification](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#notification)을 따른다.

## 해제는 소유자 토큰 취소 하나로 하고 쓰지 않는 기능은 두지 않는다

- **문자열 메서드 이름 대신 id와 델리게이트를 쓴다.** 리플렉션 탐색을 없애 이름 오류가 컴파일 때 드러나고 호출처를 검색할 수 있다. 통지는 그 id를 구독한 리스너만 호출한다.
- **구독 해제는 소유자 토큰 취소 하나로만 한다.** `Unsubscribe`를 따로 두지 않으므로 구독자가 해제 호출을 빠뜨릴 수 없고, 소유자의 수명이 곧 구독 수명이다.
- **취소 콜백을 등록하지 않고 취소된 구독을 메인 스레드에서 지운다.** 취소 콜백에서 목록을 바꾸면 작업 스레드에서 취소될 때를 대비해 잠금과 취소 등록 회수가 필요했다. 지금은 취소된 리스너가 호출되지 않고, 목록에서 빠지는 시점만 다음 `Subscribe`나 `Publish`로 늦어진다.
- **리스너 예외를 잡지 않는다.** 중간에서 로그를 남기고 계속하면 같은 오류가 여러 번 보고되고 실패가 가려진다. 예외는 통지처의 실행 경계에서 한 번 보고한다.
- **쓰지 않는 API를 남기지 않는다.** 우선순위, `object[]` 인자, 수동 해제, 다음 프레임·지연 통지, 활성 구간마다 구독하던 `NotifyHandlerBehaviour`는 사용처가 없어 지웠다. 필요해지면 그 기능과 함께 추가한다.
- **사용처 없는 id를 미리 선언하지 않는다.** 데미지 같은 콘텐츠 통지는 그 기능을 추가할 때 선언한다.
- **`SceneBase`에 전달용 API를 두지 않는다.** 씬은 자기 수명 토큰을 소유자 토큰으로 넘기고 `Global.Notify`를 직접 호출한다.

## NotificationTests가 구독 거부, 스냅샷 순회, 통지 중 취소와 종료를 검사한다

콘솔 테스트 `NotificationTests`는 제품의 `NotificationManager`, `NotificationId`와 실제 `Global`, `ManagerHost`, `ManagerBase`를 그대로 컴파일하고, 취소 토큰과 작업 스레드는 실제 .NET 구현으로 실행한다. 시나리오는 다음과 같다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `lifecycle` | `ready lifecycle gates new operations and shutdown clears subscriptions` | Ready 전과 종료 뒤에는 `InvalidOperationException`, 수명 토큰 취소 뒤에는 `OperationCanceledException`으로 새 구독과 통지를 거부한다 |
| `order` | `listeners run in registration order` | 리스너가 등록 순서대로 호출된다 |
| `duplicate` | `duplicate subscribe preserves the original lifetime and position` | 같은 리스너의 중복 구독은 원래 소유자와 순서를 바꾸지 않고, 원래 소유자가 취소되면 해제된다 |
| `renew` | `a canceled owner's listener can be renewed with a new lifetime` | 소유자가 취소된 리스너는 새 토큰으로 한 번만 다시 등록되고 새 소유자를 따른다 |
| `snapshot` | `publish mutation uses a stable listener snapshot` | 통지 중 추가한 구독은 이번 통지에 끼지 않고 다음 통지부터 받는다 |
| `owner-cancel` | `owner cancellation suppresses callbacks remaining in a snapshot` | 통지 중 소유자가 취소되면 스냅샷에 남은 그 리스너를 호출하지 않는다 |
| `worker-cancel` | `worker-thread owner cancellation completes without deadlock` | 통지 중 작업 스레드에서 소유자를 취소해도 교착 없이 끝나고 남은 리스너를 호출하지 않는다 |
| `lifetime-cancel` | `manager lifetime cancellation suppresses callbacks remaining in a snapshot` | 통지 중 수명 토큰이 취소되면 남은 리스너를 호출하지 않는다 |
| `shutdown` | `shutdown during publish suppresses remaining callbacks` | 통지 중 매니저가 종료되면 남은 리스너를 호출하지 않는다 |
| `recursive` | `recursive publish is isolated and deterministic` | 리스너 안의 재귀 통지가 바깥 순회를 깨지 않는다 |
| `exception` | `listener exceptions escape exactly once` | 리스너 예외가 감싸지지 않고 한 번 전파되며 남은 리스너는 호출되지 않는다 |
| `args` | `invalid identifiers, listeners, and owners are rejected before mutation` | 잘못된 id, null 리스너, 이미 취소된 소유자를 목록을 바꾸기 전에 거부한다 |
| `isolation` | `notification identifiers remain isolated` | 다른 id의 통지는 리스너에 전달되지 않는다 |

종료 때 `OnShutdown`이 목록을 비우는 단계 자체는 테스트 없음이다. 종료 뒤 거부는 `lifecycle`이 확인한다. Unity에서는 `ProjectTSamplePlayModeTests.P0FeatureSample`의 `input` 검사 그룹이 실제 장치 전환, 분실, 복구에서 입력 장치 통지 세 개가 구독자에게 전달되는지 확인한다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 구독과 통지는 NotificationManager의 두 함수에 있다

`NotificationManager.Subscribe()`는 검사를 모두 마친 뒤 취소된 구독을 지우고, 같은 리스너가 없을 때만 목록 끝에 붙인다.

```csharp
public void Subscribe(NotificationId id, Action listener, CancellationToken ownerToken)
{
    ValidateIdInternal(id);

    if (listener == null)
        throw new ArgumentNullException(nameof(listener));

    ThrowIfWorkUnavailableInternal();
    ownerToken.ThrowIfCancellationRequested();

    // ...
    RemoveCanceledInternal(listeners);
    for (int i = 0; i < listeners.Count; ++i)
    {
        if (listeners[i].Listener == listener)
            return;
    }

    listeners.Add(new Subscription(listener, ownerToken));
}
```

`NotificationManager.Publish()`는 스냅샷을 순회하면서 리스너마다 매니저 작업 허용과 소유자 토큰을 다시 확인한다.

```csharp
public void Publish(NotificationId id)
{
    ValidateIdInternal(id);

    ThrowIfWorkUnavailableInternal();

    if (!subscriptions.TryGetValue(id, out var listeners))
        return;

    RemoveCanceledInternal(listeners);
    var snapshot = listeners.ToArray();
    for (int i = 0; i < snapshot.Length; ++i)
    {
        if (!CanAcceptWorkInternal())
            return;
        if (snapshot[i].OwnerToken.IsCancellationRequested)
            continue;

        snapshot[i].Listener();
    }
}
```

`FeatureSampleRunner.InitializeInternalAsync()`는 오브젝트 파괴 토큰을 소유자 토큰으로 넘겨 입력 장치 통지를 구독한다.

```csharp
var token = this.GetCancellationTokenOnDestroy();
if (await Global.WhenReadyAsync(token).SuppressCancellationThrow())
    return;

Global.Notify.Subscribe(NotificationId.InputControlsChanged, () => Write($"Notify InputControlsChanged: {Global.Input.CurrentDevice?.displayName}"), token);
Global.Notify.Subscribe(NotificationId.InputDeviceLost, () => Write("Notify InputDeviceLost"), token);
Global.Notify.Subscribe(NotificationId.InputDeviceRegained, () => Write("Notify InputDeviceRegained"), token);
```
