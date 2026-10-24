# Manager Lifecycle

`Global`은 매니저 9개를 등록 순서대로 초기화하고 역순으로 종료한다. 초기화 중에도 Ready인 매니저는 조회할 수 있고, 수명 토큰이 취소된 뒤에는 조회만 허용하고 새 작업은 받지 않는다.

세부 규칙은 [구조 문서의 진입점과 매니저 생명주기](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#진입점과-매니저-생명주기)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 초기화 완료와 실패를 구분할 수 없었다

- `Global`이 매니저를 직접 만들고, 모든 매니저가 빈 함수까지 포함한 abstract 콜백 9개를 구현해야 했다.
- 상태와 취소 개념이 없어 초기화 완료와 종료 중 상태를 구분하기 어려웠고, 종료 콜백마다 호출 순서도 달랐다.
- 데이터 로드를 `Forget()`으로 실행해 초기화 실패를 전달할 경계가 없었다.

## Global은 진입점이고 순서는 ManagerHost가 관리한다

| 구성 요소 | 책임 |
| --- | --- |
| `Global` | 싱글턴 MonoBehaviour. Unity 생명주기를 호스트에 전달하고 매니저 조회·준비 대기·오류 보고 진입점을 제공한다 |
| `ManagerHost` | 매니저 등록, 순차 초기화, 역순 종료, 준비 신호와 `Update`·`Pause` 전달을 맡는다 |
| `ManagerBase` | 매니저 하나의 상태, 수명 토큰, 루트 오브젝트를 관리한다 |

등록 순서는 `Input → Patch → Resource → Notification → Data → Pool → Scene → UI → Sound`다.

![매니저 상태](images/manager-lifecycle-1.svg)

## 초기화는 Awake에서 등록 순서로, 종료는 토큰 취소 뒤 역순으로 진행한다

왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![초기화 흐름](images/manager-lifecycle-2.svg)

![종료 흐름](images/manager-lifecycle-3.svg)

- 맨 앞의 `InputManager`는 동기로 초기화되므로 `Global.Awake` 안에서 Ready가 된다.

## Ready인 매니저만 조회되고 새 작업은 수명 토큰이 살아 있을 때만 시작한다

- `Global.GetManager<T>()`와 `Global.Resource` 같은 접근자는 Ready가 아닌 매니저에 `InvalidOperationException`을 던진다.
- 전체 준비는 `Global.WhenReadyAsync(token)`으로 기다린다.
- 초기화 실패는 대기자에게 `OperationCanceledException`으로 전달된다.
- 수명 토큰이 취소된 뒤에는 Ready 매니저도 리소스 로드나 풀 대여 같은 새 작업을 시작하지 않는다.
- 정리 코드는 먼저 등록된 매니저를 별도 캐시 없이 `Global`로 조회한다.

## 조회, 준비 대기, 새 작업 허용을 따로 나눴다

- **매니저는 `Global`로 조회한다.** 인자 전달이나 필드 캐시는 접근 경로를 늘리고 종료 순서 문제를 숨길 수 있다.
- **매니저별 Ready와 호스트 전체 Ready를 구분한다.** 초기화 중에도 앞서 준비된 매니저를 쓸 수 있게 하기 위해서다.
- **조회 가능 여부와 새 작업 가능 여부를 나눈다.** 종료 정리는 Ready 매니저를 써야 하지만 새 로드나 대여는 시작하면 안 된다.
- **준비 대기자에게 초기화 오류를 전달하지 않는다.** 대기자마다 같은 오류를 다시 보고하지 않도록 오류는 초기화를 시작한 경계에서 한 번 보고한다.

## 조회는 매니저별 Ready만 검사한다

`Global.GetManager<T>()`는 호스트 전체가 아니라 요청한 매니저의 Ready만 확인한다.

```csharp
public static T GetManager<T>() where T : ManagerBase
{
    if (s_instance == null)
        throw new InvalidOperationException("Global is not available.");

    return s_instance.host.GetReadyManager<T>();
}
```
