# Notification

`NotificationManager`는 통지할 때 그 id를 구독한 리스너를 등록 순서대로 직접 호출한다. 구독 수명은 소유자의 취소 토큰이 정한다.

세부 규칙은 [구조 문서의 Notification](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#notification)과 [종료](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#종료)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 문자열로 메서드를 찾아 모든 핸들러를 호출했다

- 통지와 관계없는 핸들러까지 모두 돌며 메서드 이름 문자열로 찾아 `Invoke`해서, 이름 오류가 런타임에야 드러났다.
- 리스너 예외는 잡아서 `InnerException`을 로그로 남기고 다음 핸들러로 진행했다.
- 핸들러가 `ConnectHandler`와 `DisconnectHandler`를 직접 호출해야 했다.
- 예약 통지는 `WaitForNotifyInfo` 목록을 매 프레임 검사했고 취소할 수 없었다.

## NotificationManager 하나가 통지 id별 구독 목록을 가진다

| 구성 요소 | 책임 |
| --- | --- |
| `NotificationManager` | `Global.Notify`로 접근하는 공개 진입점. `NotificationId`별 구독 목록을 갖는다 |
| `NotificationId` | 통지 id enum. 지금은 입력 장치 통지 세 개뿐이다 |
| `InputManager` | 지금 유일한 통지처 |

## 구독은 검사 뒤 목록 끝에 붙고 통지는 스냅샷을 순회한다

왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 갈라졌을 때의 결과다.

![구독 흐름](images/notification-1.svg)

![통지 흐름](images/notification-2.svg)

- 통지 중에 추가한 구독은 다음 통지부터 받는다.

## 호출자는 소유자 토큰으로 구독 수명을 정하고 메인 스레드에서 호출한다

- `Global.Notify.Subscribe(id, listener, ownerToken)`와 `Global.Notify.Publish(id)`는 Unity 메인 스레드에서 호출한다.
- 수동 해제 API는 없으므로 `GetCancellationTokenOnDestroy()`처럼 소유자의 수명 토큰을 넘긴다.
- 중복 판정은 델리게이트 비교라서 매번 새로 만드는 람다는 다른 리스너로 본다.
- 리스너는 인자를 받지 않으므로 필요한 상태는 `Global.Input.CurrentDevice`처럼 담당 매니저에서 읽는다.
- 리스너 예외는 `Publish` 호출자에게 그대로 전파되고 남은 리스너는 호출되지 않는다.

## 해제는 소유자 토큰 취소 하나로 하고 쓰지 않는 기능은 두지 않는다

- **문자열 메서드 이름 대신 id와 델리게이트를 쓴다.** 이름 오류가 컴파일 때 드러난다.
- **구독 해제는 소유자 토큰 취소 하나로만 한다.** 구독자가 해제 호출을 빠뜨릴 수 없고 소유자의 수명이 곧 구독 수명이 된다.
- **취소 콜백을 등록하지 않고 취소된 구독은 메인 스레드에서 지운다.** 작업 스레드 취소에 대비한 잠금이 필요 없다.
- **리스너 예외를 잡지 않는다.** 중간에서 로그를 남기고 계속하면 같은 오류가 여러 번 보고되므로 통지처의 실행 경계에서 한 번 보고한다.
- **쓰지 않는 API와 id를 미리 두지 않는다.** 콘텐츠 통지 id와 기능은 사용처가 생길 때 추가한다.

## 통지는 스냅샷을 돌며 리스너마다 다시 확인한다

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
