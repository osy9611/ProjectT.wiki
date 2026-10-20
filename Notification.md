# Notification

<aside>

`NotificationId`별 구독과 델리게이트 직접 호출로 동작하는 알림이다. 공개 API는 `Subscribe(id, listener, ownerToken)`와 `Publish(id)` 두 개이고, 구독 수명은 소유자 취소 토큰으로 정한다. 메인 스레드 전용이다.

</aside>

### 개요

- 공개 진입점은 `Global.Notify`(`NotificationManager`) 하나다. 별도 EventBus나 전달용 계층은 없다.
- `Subscribe(NotificationId id, Action listener, CancellationToken ownerToken)`로 구독하고 `Publish(NotificationId id)`로 발행한다. 리스너는 인자 없는 `Action`이다.
- 우선순위, `object[]` 인자, `Unsubscribe`, 예약 발행, `NotifyHandlerBehaviour`는 없다. 구독 해제는 소유자 토큰 취소로만 한다.
- 공개 API는 Unity 메인 스레드에서만 호출한다.

### 기존 문제

- **문자열·리플렉션 호출**: `NotifyToEventHandler("메서드명", ...)`이 발행할 때마다 모든 핸들러에서 `GetMethod`로 메서드를 찾아 `Invoke`했다. 이름이 틀리면 런타임에야 드러났고, 이름 변경을 검색할 수 없었다.
- **전체 핸들러 순회**: 이벤트와 관계없이 연결된 모든 핸들러를 돌았다.
- **오류 처리**: 호출 예외를 잡아 `InnerException`을 로그로 남기고 계속 진행했다.
- **예약 발행**: `WaitForNotifyInfo` 목록을 `OnUpdate`에서 매 프레임 검사했다. 취소 수단이 없었다.
- **수명**: 핸들러가 `ConnectHandler/DisconnectHandler`를 직접 호출해야 했고, `SceneBase`에도 핸들러 목록과 전달용 `ConnectHandler` API가 있었다.

### 현재 구조

| 구성 요소 | 책임 |
| --- | --- |
| `NotificationManager` | `Dictionary<NotificationId, List<Subscription>>`로 ID별 구독 목록을 가진다. `Subscription`은 리스너와 소유자 토큰만 담은 `readonly struct`다 |
| `NotificationId` | 이벤트 ID enum. `None = 0`은 공개 API에서 `ArgumentOutOfRangeException`으로 거부한다. 현재 정의는 입력 장치 통지 3개(`InputDeviceLost`, `InputDeviceRegained`, `InputControlsChanged`)다 |

실제 사용처는 입력 장치 통지다.

| 위치 | 사용 |
| --- | --- |
| `Managers/InputManager.cs` | 장치를 페어링하면 `InputControlsChanged`, 남은 장치가 없어지거나 돌아오면 `InputDeviceLost`·`InputDeviceRegained`를 발행한다. `Global.IsReady`일 때만 `Global.Notify.Publish`를 호출한다 |
| `Sample/FeatureSampleRunner.cs` | `Global.WhenReadyAsync` 뒤 `GetCancellationTokenOnDestroy()` 토큰으로 세 ID를 구독해 로그를 남긴다 |

### 핵심 계약·흐름

| 항목 | 계약 |
| --- | --- |
| 스레드 | 공개 API는 메인 스레드 전용이다. 소유자 토큰은 어느 스레드에서 취소해도 된다 |
| 취소된 구독 | 취소된 구독은 즉시 받지 않는다. 목록에서는 같은 ID의 다음 `Subscribe`나 `Publish`에서 지운다 |
| 중복 구독 | 같은 리스너가 이미 있으면 무시한다 |
| 발행 | 구독 목록의 스냅샷을 순회한다. 항목마다 `CanAcceptWorkInternal()`을 확인해 매니저가 작업을 받지 못하게 되면 멈추고, 소유자 토큰이 취소된 리스너는 건너뛴다 |
| 예외 | 리스너 예외는 잡지 않고 발행자에게 전파한다 |
| 작업 허용 | Ready가 아니거나 종료 토큰이 취소되면 `Subscribe`·`Publish`를 `ThrowIfWorkUnavailableInternal`로 거절한다. 이미 취소된 소유자 토큰으로 구독하면 `OperationCanceledException`이다 |
| 종료 | `OnShutdown`에서 구독 목록을 `Clear`한다 |

### 주요 코드

구독과 발행 (`Client/Assets/Script/Managers/NotificationManager.cs`)

```csharp
public void Subscribe(NotificationId id, Action listener, CancellationToken ownerToken)
{
    ValidateIdInternal(id);

    if (listener == null)
        throw new ArgumentNullException(nameof(listener));

    ThrowIfWorkUnavailableInternal();
    ownerToken.ThrowIfCancellationRequested();

    if (!subscriptions.TryGetValue(id, out var listeners))
    {
        listeners = new List<Subscription>();
        subscriptions.Add(id, listeners);
    }

    RemoveCanceledInternal(listeners);
    for (int i = 0; i < listeners.Count; ++i)
    {
        if (listeners[i].Listener == listener)
            return;
    }

    listeners.Add(new Subscription(listener, ownerToken));
}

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

### 리팩토링 기록

| 커밋 | 내용 |
| --- | --- |
| [`943f4b74`](https://github.com/osy9611/ProjectT/commit/943f4b7464f347a65c96e5816633fa2b0cfa8c10) | ID별 구독·발행, 소유자 토큰, 안정된 우선순위, UniTask 예약 발행으로 교체했다. `INotify`·`NotifyHandler`와 `SceneBase`의 핸들러 전달 API를 제거하고, `NotifyHandlerBehaviour`를 활성 구간 토큰 관리 기반 클래스로 다시 구성했다. `ManagerBase`에 `ThrowIfWorkUnavailableInternal`을 추가했다 (이후 변경: `179a40eb`, `9dc053f4`) |
| [`156ecc82`](https://github.com/osy9611/ProjectT/commit/156ecc8287008e77f4b6ee363fa2e0bb34fd3d34) | R1: 다음 프레임 발행이 0초 예약 경로를 재사용한다. A2: 수동 해제와 소유자 취소에서 반복되던 취소 등록 회수를 `TryTakeCancellationRegistrationInternal`로 통합했다 (이후 변경: `179a40eb`, `9dc053f4`) |
| [`1341c564`](https://github.com/osy9611/ProjectT/commit/1341c564bb2bc94dfa13645fa719666019a343e4) | `NotifyHandlerBehaviour`의 구독 실패 집계 catch를 제거했다. 실패는 `Forget(Global.LogException)` 경계에서 보고한다 (이후 변경: `179a40eb`) |
| [`4bcdd06c`](https://github.com/osy9611/ProjectT/commit/4bcdd06c6aaa36aa2d6889fefd0a6f37309e708e) | 입력 장치 통지 ID 3개를 추가했다. 새 이벤트를 만들지 않고 기존 알림 경로를 쓴다 |
| [`29ead2f7`](https://github.com/osy9611/ProjectT/commit/29ead2f7cc8bb867994b1a38190ef88f3a22ec82) (10-17) | `NotificationTests`가 가짜 대신 실제 `Global`을 컴파일하도록 바꿨다 |
| [`179a40eb`](https://github.com/osy9611/ProjectT/commit/179a40ebaddbbffb421e1a539659bce4472a8b09) (10-18) | 프로덕션 사용처가 없는 `Unsubscribe`, 지연 발행 2종, priority, `object[]` 페이로드와 상속처가 없는 `NotifyHandlerBehaviour`를 지웠다. 공개 API는 `Subscribe(id, Action, ownerToken)`과 `Publish(id)`만 남고 소유자 토큰이 필수 인자가 됐다 |
| [`9dc053f4`](https://github.com/osy9611/ProjectT/commit/9dc053f49de960de48e62b08c34f0930df950855) (10-18) | 취소 콜백 대신 같은 ID의 다음 `Subscribe`나 `Publish`에서 취소된 구독을 지우도록 바꿨다. `syncRoot`와 취소 등록 상태·헬퍼가 사라졌다 |

**결정과 이유**
- **취소된 구독을 메인 스레드에서 지운다.** 취소 콜백이 워커 스레드에서 목록을 바꾸면 잠금과 취소 등록 회수가 필요했다. 취소된 리스너는 호출되지 않고, 목록에서 빠지는 시점만 늦어진다.
- **쓰지 않는 API를 남기지 않는다.** 우선순위, 인자, 수동 해제, 예약 발행은 프로덕션 사용처가 없어 지웠다. 필요해지면 그 기능과 함께 추가한다.
- **실제 사용처 없는 ID를 추측해서 넣지 않았다.** 콘텐츠 이벤트(Damage 등)는 기능을 추가할 때 선언한다.

### 검증

- `Tools/NotificationTests`: 실제 `NotificationManager`와 `Global`을 Unity 스텁 위에서 .NET으로 컴파일해 실행한다.
- 현재 기준선은 `Tools/run-tests.ps1`의 `ALL PASSED: 10 test runs`다. 실행 방법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

### 남은 과제

- 콘텐츠 이벤트 ID는 실제 기능을 추가할 때 정의한다.

전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
