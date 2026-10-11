# Notification

<aside>

문자열 메서드명을 리플렉션으로 찾아 호출하던 알림을 `NotificationId`별 구독과 델리게이트 직접 호출로 바꿨다. 구독 수명은 소유자 취소 토큰으로 관리하고, 예약 발행은 UniTask로 옮겼다.

</aside>

### 개요

- 공개 진입점은 `Global.Notify`(`NotificationManager`) 하나다. 별도 EventBus나 전달용 계층은 만들지 않았다.
- `Subscribe(id, listener, ownerToken, priority)`로 구독한다. 소유자 토큰이 취소되면 구독은 자동으로 해제되며, 취소는 워커 스레드에서 와도 된다.
- 높은 우선순위부터 호출하고, 같은 우선순위는 구독 순서를 유지한다. 발행 시 구독 목록의 스냅샷을 쓴다.
- MonoBehaviour 수신자는 `NotifyHandlerBehaviour`를 상속하고 `OnSubscribe(token)`에서 구독한다. 활성 구간 토큰과 Global 준비 대기는 기반 클래스가 맡는다.
- 데이터는 기존처럼 `object[]`로 전달한다.

### 기존 문제

- **문자열·리플렉션 호출**: `NotifyToEventHandler("메서드명", ...)`이 발행할 때마다 모든 핸들러에서 `GetMethod`로 메서드를 찾아 `Invoke`했다. 이름이 틀리면 런타임에야 드러났고, 이름 변경을 검색할 수 없었다.
- **전체 핸들러 순회**: 이벤트와 관계없이 연결된 모든 핸들러를 돌았다.
- **오류 처리**: 호출 예외를 잡아 `InnerException`을 로그로 남기고 계속 진행했다.
- **예약 발행**: `WaitForNotifyInfo` 목록을 `OnUpdate`에서 매 프레임 검사했다. 취소 수단이 없었다.
- **수명**: 핸들러가 `ConnectHandler/DisconnectHandler`를 직접 호출해야 했고, `SceneBase`에도 핸들러 목록과 전달용 `ConnectHandler` API가 있었다.

### 현재 구조

| 구성 요소 | 책임 |
| --- | --- |
| `NotificationManager` | ID별 구독 목록(`Subscription`: 리스너·우선순위·소유자 토큰·취소 등록), 발행, 예약 발행, 종료 시 일괄 해제 |
| `NotificationId` | 이벤트 ID enum. `None = 0`은 공개 API에서 거부한다. 현재 정의는 입력 장치 통지 3개(`InputDeviceLost/Regained/ControlsChanged`)다 |
| `NotifyHandlerBehaviour` | `OnEnable`마다 새 활성 구간 토큰을 만들고 Global Ready 후 `OnSubscribe(token)`을 호출한다. `OnDisable/OnDestroy`에서 토큰을 취소한다 |
| `SceneBase` | 기존 `LifetimeToken`을 소유자 토큰으로 직접 넘긴다. 전달용 API는 제거했다 |

### 핵심 계약·흐름

| 항목 | 계약 |
| --- | --- |
| 스레드 | 공개 API(`Subscribe/Unsubscribe/Publish`)는 Unity 메인 스레드용이다. 소유자 토큰의 취소만 워커 스레드에서 와도 되며, 교착 없이 해제된다 |
| 중복 구독 | 같은 리스너가 살아 있으면 무시한다. 소유자가 취소된 이전 구독이면 새 소유자·우선순위로 교체한다 |
| 발행 | 스냅샷을 순회하면서 항목마다 매니저 상태와 소유자 취소를 다시 확인한다. 발행 중 해제된 리스너는 호출하지 않는다 |
| 예외 | 리스너 예외는 잡지 않고 발행자에게 전파한다 |
| 예약 발행 | `PublishNextFrameAsync`는 0초 `PublishAfterSecondsAsync`와 같은 경로다. 인자는 호출 시점에 복사하고, 매니저 종료 토큰과 호출자 토큰 어느 쪽이 취소돼도 발행하지 않는다 |
| 작업 허용 | Ready가 아니거나 종료 토큰이 취소되면 새 구독·발행을 `ThrowIfWorkUnavailableInternal`로 거절한다 |
| 종료 | 모든 구독을 취소 상태로 표시하고 목록을 비운 뒤, 취소 등록은 잠금 밖에서 해제한다 |
| 수동 해제와 소유자 취소 | 서로 다른 동작이다. 수동 `Unsubscribe`는 `IsOwnerCanceled`를 바꾸지 않는다 |

### 주요 코드

발행 (`Client/Assets/Script/Managers/NotificationManager.cs`)

```csharp
public void Publish(NotificationId id, params object[] args)
{
    ValidateIdInternal(id);

    ThrowIfWorkUnavailableInternal();

    Subscription[] snapshot;
    lock (syncRoot)
    {
        if (!IsWorkAllowedInternal() || !subscriptions.TryGetValue(id, out var listeners) || listeners.Count == 0)
            return;

        snapshot = listeners.ToArray();
    }

    var normalizedArgs = args ?? EmptyArgs;
    for (int i = 0; i < snapshot.Length; ++i)
    {
        var subscription = snapshot[i];
        lock (syncRoot)
        {
            if (!IsWorkAllowedInternal())
                return;
            if (subscription.IsOwnerCanceled || subscription.OwnerToken.IsCancellationRequested)
                continue;
        }

        subscription.Listener(normalizedArgs);
    }
}
```

예약 발행 경로 통합 (`Client/Assets/Script/Managers/NotificationManager.cs`)

```csharp
public UniTask PublishNextFrameAsync(NotificationId id, CancellationToken cancellationToken = default, params object[] args)
{
    return PublishAfterSecondsAsync(id, 0.0f, cancellationToken, args);
}

public async UniTask PublishAfterSecondsAsync(NotificationId id, float seconds, CancellationToken cancellationToken = default, params object[] args)
{
    ValidateIdInternal(id);

    if (float.IsNaN(seconds) || float.IsInfinity(seconds) || seconds < 0.0f)
        throw new ArgumentOutOfRangeException(nameof(seconds));

    ThrowIfWorkUnavailableInternal();

    var scheduledArgs = CloneArgsInternal(args);
    using (var linked = CancellationTokenSource.CreateLinkedTokenSource(LifetimeToken, cancellationToken))
    {
        if (seconds == 0.0f)
            await UniTask.NextFrame(cancellationToken: linked.Token);
        else
            await UniTask.Delay(TimeSpan.FromSeconds(seconds), cancellationToken: linked.Token);

        linked.Token.ThrowIfCancellationRequested();
        Publish(id, scheduledArgs);
    }
}
```

활성 구간 구독 (`Client/Assets/Script/Event/NotifyHandlerBehaviour.cs`)

```csharp
private async UniTask SubscribeInternalAsync(CancellationTokenSource lifetime)
{
    var token = lifetime.Token;
    bool subscribed = false;

    try
    {
        if (Global.Instance == null)
            await UniTask.WaitUntil(() => Global.Instance != null, cancellationToken: token);

        await Global.Instance.WhenReadyAsync(token);

        token.ThrowIfCancellationRequested();

        if (this == null || !isActiveAndEnabled)
            return;

        OnSubscribe(token);
        subscribed = true;
    }
    // ... 비활성화·종료로 인한 정상 취소만 조용히 끝낸다
    finally
    {
        // A previous activation must not release subscriptions created by a later OnEnable.
        if (!subscribed && ReferenceEquals(subscriptionLifetime, lifetime))
            ReleaseSubscriptionsInternal();
    }
}
```

### 리팩토링 기록

| 커밋 | 내용 |
| --- | --- |
| [`943f4b74`](https://github.com/osy9611/ProjectT/commit/943f4b7464f347a65c96e5816633fa2b0cfa8c10) | ID별 구독·발행, 소유자 토큰, 안정된 우선순위, UniTask 예약 발행으로 교체했다. `INotify`·`NotifyHandler`와 `SceneBase`의 핸들러 전달 API를 제거하고, `NotifyHandlerBehaviour`는 기존 GUID를 유지한 채 활성 구간 토큰 관리 기반 클래스로 다시 구성했다. `ManagerBase`에 `ThrowIfWorkUnavailableInternal`을 추가했다 |
| [`156ecc82`](https://github.com/osy9611/ProjectT/commit/156ecc8287008e77f4b6ee363fa2e0bb34fd3d34) | R1: 다음 프레임 발행이 0초 예약 경로를 재사용한다. A2: 수동 해제와 소유자 취소에서 반복되던 취소 등록 회수를 `TryTakeCancellationRegistrationInternal`로 통합했다 |
| [`1341c564`](https://github.com/osy9611/ProjectT/commit/1341c564bb2bc94dfa13645fa719666019a343e4) | `NotifyHandlerBehaviour`의 구독 실패 집계 catch를 제거했다. 실패는 `Forget(Global.LogException)` 경계에서 보고한다 |
| [`4bcdd06c`](https://github.com/osy9611/ProjectT/commit/4bcdd06c6aaa36aa2d6889fefd0a6f37309e708e) | 입력 장치 통지 ID 3개를 추가했다. 새 이벤트를 만들지 않고 기존 알림 경로를 쓴다 |

**결정과 이유**
- **`Subscription` 객체를 둔다.** 델리게이트 목록만으로는 발행 중 일반 해제와 소유자 종료를 구별할 수 없고, 취소 등록도 회수할 수 없다. 비용은 구독당 객체 하나와 취소 등록이다.
- **실제 사용처 없는 ID를 추측해서 넣지 않았다.** 콘텐츠 이벤트(Damage 등)는 기능을 추가할 때 선언한다.
- **A2에서 수동 해제와 소유자 취소를 통째로 합치지 않았다.** 두 동작은 `IsOwnerCanceled` 처리가 달라, 합치면 발행 스냅샷에 남은 리스너의 동작이 바뀐다. 등록 회수 부분만 통합했다.
- **기각: 취소를 메인 스레드로 보내거나 잠금을 제거하는 안.** 워커 스레드 취소 계약을 바꾸는 별도 작업이다.
- **기각: disposed CTS의 `Register` 예외에 대한 방어 코드.** 설치된 Unity Mono에서 재현되지 않아 근거로 채택하지 않았다.

### 검증

| 대상 | 결과 (기록값) |
| --- | --- |
| `Tools/NotificationTests` | 54/54. R1 변경 전후 동일. 실제 `NotificationManager`·`NotifyHandlerBehaviour` 소스를 컴파일하고, 프레임·지연 경계만 결정적 스케줄러로 대체 |
| A2 | 변경 전후 38/38. 작업 스레드 취소 도중 수동 해제·재구독·종료 경합 시나리오 추가 |
| Unity 참조 컴파일 | 런타임·에디터 어셈블리 통과 |

### 남은 과제

- Play Mode의 실제 PlayerLoop 경계와 Mono·IL2CPP에서의 모든 스레드 경합은 미검증
- 콘텐츠 이벤트 ID는 실제 기능 추가 시 정의
