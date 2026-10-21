# Notification

`NotificationId`별로 구독하고 델리게이트를 직접 호출하는 통지 시스템이다. 공개 API는 `Subscribe(id, listener, ownerToken)`와 `Publish(id)` 두 개이고, 구독 수명은 소유자의 취소 토큰이 정한다.

## Project J에서 무엇이 문제였나

발행할 때마다 `NotifyToEventHandler("메서드명", ...)`가 모든 핸들러에서 `GetMethod`로 메서드를 찾아 `Invoke`했다. 메서드 이름이 틀리면 런타임에야 드러났고, 호출 예외는 로그만 남긴 채 계속 진행했다. 핸들러가 연결과 해제를 직접 호출해야 했고, 예약 발행은 매 프레임 목록을 검사하면서도 취소할 수 없었다.

## 구조

```text
Global.Notify (NotificationManager)
 └─ Dictionary<NotificationId, List<Subscription>>
       Subscription = (Action Listener, CancellationToken OwnerToken)

InputManager ── Publish(InputDeviceLost | InputDeviceRegained | InputControlsChanged)
구독자       ── Subscribe(id, listener, 소유자 토큰), 토큰 취소로 해제
```

| 구성 요소 | 책임 |
| --- | --- |
| `NotificationManager` | id별 구독 목록을 갖는다. `Subscription`은 리스너와 소유자 토큰만 담은 `readonly struct`다 |
| `NotificationId` | 통지 id enum이다. 지금은 입력 장치 통지 3개만 정의한다. `None`은 공개 API에서 `ArgumentOutOfRangeException`으로 거부한다 |
| `InputManager` | 실제 발행처다. `Global.IsReady`일 때만 장치 변경을 통지한다 |

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| 스레드 | 공개 API는 메인 스레드에서만 호출한다. 소유자 토큰은 어느 스레드에서 취소해도 된다 |
| 해제 | 토큰이 취소된 구독은 즉시 받지 않고, 같은 id의 다음 `Subscribe`나 `Publish`에서 목록에서 지운다. 같은 리스너를 다시 구독하면 무시한다 |
| 발행 | 구독 목록의 스냅샷을 순회한다. 순회 중 매니저가 작업을 받지 못하게 되면 멈춘다 |
| 예외 | 리스너 예외는 잡지 않고 발행자에게 전파한다 |
| 작업 허용 | Ready가 아니거나 수명 토큰이 취소되면 `Subscribe`와 `Publish`를 거절한다. 이미 취소된 소유자 토큰으로 구독하면 `OperationCanceledException`이다 |

진입점 요약은 [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md)의 Notification 절에, 작업 허용 규칙은 같은 문서의 종료 절에 있다.

## 설계 결정

**구독 해제는 소유자 토큰 취소 하나로만 한다.** `Unsubscribe`를 따로 두지 않으므로 구독자는 해제 호출을 잊을 수 없고, 토큰의 수명이 곧 구독 수명이다.

**취소된 구독은 메인 스레드에서 지운다.** 취소 콜백에서 목록을 바꾸면 워커 스레드에서 취소될 때를 대비해 잠금과 취소 등록 회수가 필요했다. 지금은 취소된 리스너가 호출되지 않고, 목록에서 빠지는 시점만 늦어진다.

**쓰지 않는 API를 남기지 않는다.** 우선순위, `object[]` 인자, 수동 해제, 예약 발행은 프로덕션 사용처가 없어 지웠다. 필요해지면 그 기능과 함께 추가한다.

**사용처 없는 id를 미리 선언하지 않는다.** 데미지 같은 콘텐츠 통지는 그 기능을 추가할 때 선언한다.

## 대표 코드

발행이다. `Client/Assets/Script/Managers/NotificationManager.cs`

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

## 이력

- 2026-09-26 문자열·리플렉션 호출을 id별 구독과 발행, 소유자 토큰으로 바꾸고 `SceneBase`의 핸들러 전달 API를 지웠다([`943f4b74`](https://github.com/osy9611/ProjectT/commit/943f4b7464f347a65c96e5816633fa2b0cfa8c10)).
- 2026-10-03 입력 장치 통지 id 3개를 추가했다([`4bcdd06c`](https://github.com/osy9611/ProjectT/commit/4bcdd06c6aaa36aa2d6889fefd0a6f37309e708e)).
- 2026-10-18 사용처가 없는 `Unsubscribe`, 지연 발행, 우선순위, 인자, `NotifyHandlerBehaviour`를 지우고 소유자 토큰을 필수 인자로 만들었다([`179a40eb`](https://github.com/osy9611/ProjectT/commit/179a40ebaddbbffb421e1a539659bce4472a8b09)).
- 2026-10-18 취소 콜백 대신 다음 `Subscribe`나 `Publish`에서 취소된 구독을 지우게 바꿔 잠금과 취소 등록 상태를 없앴다([`9dc053f4`](https://github.com/osy9611/ProjectT/commit/9dc053f49de960de48e62b08c34f0930df950855)).

## 검증과 남은 과제

- 검증: 콘솔 테스트 `NotificationTests`가 실제 `Global`과 함께 `NotificationManager`를 컴파일해 확인한다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)과 [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)에 있다.
- 남은 과제: 콘텐츠 통지 id는 실제 기능을 추가할 때 정의한다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
