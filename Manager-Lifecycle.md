# Manager Lifecycle

`Global`은 매니저 9개를 등록 순서대로 초기화하고 역순으로 종료한다. 초기화 중에도 이미 Ready인 매니저는 조회할 수 있고, 전체 준비는 `WhenReadyAsync`로 따로 기다린다. 수명 토큰이 취소된 뒤에는 Ready 매니저도 새 작업을 받지 않지만 종료 정리를 위한 조회는 허용한다.

이 페이지는 매니저 생명주기의 설계 이유와 호출자가 알아야 할 계약을 요약한다. 부팅 순서, 등록 순서의 근거, Ready 계약과 종료 세부 규칙의 상세 문서는 [구조 문서의 진입점과 매니저 생명주기](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#진입점과-매니저-생명주기)다.

## 이전 구조는 초기화 완료와 실패를 구분할 수 없었다

- `Global`이 매니저를 직접 만들고, 모든 매니저가 빈 함수까지 포함한 abstract 콜백 9개를 구현해야 했다.
- 상태와 취소 개념이 없어 초기화 완료와 종료 중 상태를 구분하기 어려웠고, 종료 콜백마다 호출 순서도 달랐다.
- 데이터 로드를 `Forget()`으로 실행해 초기화 실패를 전달할 경계가 없었다.

## Global은 진입점이고 순서는 ManagerHost가 관리한다

| 구성 요소 | 책임 |
| --- | --- |
| `Global` | 싱글턴 MonoBehaviour. Unity 생명주기를 호스트에 전달하고 매니저 조회·준비 대기·오류 보고 진입점을 제공한다 |
| `ManagerHost` | 매니저 등록, 순차 초기화, 역순 종료, 준비 신호와 `Update`·`Pause` 전달을 맡는다 |
| `ManagerBase` | 매니저 하나의 상태, 수명 토큰, 루트 오브젝트를 관리한다. 매니저는 `OnInitializeAsync(token)`과 `OnShutdown(reason)`을 필요한 것만 재정의한다 |

등록 순서는 `Input → Patch → Resource → Notification → Data → Pool → Scene → UI → Sound`다. 이 순서가 초기화 순서이고 종료는 그 반대로 진행한다. 각 위치의 근거는 [구조 문서의 등록 순서가 초기화 순서다](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#등록-순서가-초기화-순서다)에 있다.

매니저 하나의 상태는 다음과 같이 바뀐다.

![Global은 진입점이고 순서는 ManagerHost가 관리한다](images/manager-lifecycle-1.svg)

`Failed`는 매니저가 아닌 호스트의 최종 상태다. 초기화가 실패하면 호스트는 시작한 매니저를 역순으로 정리한 뒤 `Failed`가 된다. 시작하지 않은 매니저는 `Created`로 남는다.

## 초기화는 Awake에서 등록 순서로, 종료는 토큰 취소 뒤 역순으로 진행한다

아래 두 그림은 `Global`, `ManagerHost`, `ManagerBase` 코드의 호출 순서대로 그렸다. 첫 그림은 초기화, 둘째 그림은 종료다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![초기화는 Awake에서 등록 순서로, 종료는 토큰 취소 뒤 역순으로 진행한다 1](images/manager-lifecycle-2.svg)

초기화된 호스트는 다음 그림의 경로로 종료한다.

![초기화는 Awake에서 등록 순서로, 종료는 토큰 취소 뒤 역순으로 진행한다 2](images/manager-lifecycle-3.svg)

그림에 담지 않은 조건은 다음과 같다.

- `AfterSceneLoad`는 활성 `Global`마다 `Init`을 다시 호출한다. 이미 등록된 인스턴스는 바로 돌아온다.
- 맨 앞의 `InputManager`는 동기로 초기화되므로 `Global.Awake` 안에서 Ready가 된다. 이 보장은 `Init`이 `RegisterManagers`를 동기로 실행한다는 전제에 기댄다.
- `Global.Shutdown`은 등록된 `Global`에서만 진행한다. `OnApplicationQuit`은 `ShutdownReason.ApplicationExit`, `OnDestroy`는 `ShutdownReason.Normal`을 넘긴다.
- 매니저 초기화 실패 뒤 정리는 `ShutdownReason.InitializationFailure`로 진행하고, 정리 오류는 초기화 오류 뒤에 묶여 함께 보고된다.

## Ready인 매니저만 조회되고 새 작업은 수명 토큰이 살아 있을 때만 시작한다

- `Global.GetManager<T>()`와 `Global.Resource` 같은 접근자는 Ready인 매니저만 반환한다. `Global`이 없거나, 등록되지 않았거나, Ready가 아니면 `InvalidOperationException`을 던진다.
- 매니저별 Ready와 호스트 전체 Ready는 다르다. 전체 준비가 필요하면 `Global.IsReady`를 확인하거나 `Global.WhenReadyAsync(token)`을 기다린다.
- `WhenReadyAsync`는 `Global`이 아직 없으면 생길 때까지 기다린다. 성공하거나 `OperationCanceledException`으로 끝나며, 초기화 실패도 대기자에게는 취소로 전달된다. 실패 원인은 초기화 경계에서 한 번만 보고된다.
- 수명 토큰이 취소된 뒤에는 Ready 매니저도 리소스 로드나 풀 대여 같은 새 작업을 시작하지 않는다. 매니저는 `ManagerBase`의 검사 함수로 이를 확인한다.
- 종료는 역순이므로 정리 중인 매니저보다 먼저 등록된 매니저는 아직 Ready다. 정리 코드는 그 매니저를 별도 캐시 없이 `Global`로 조회하고, 이미 `Stopping`·`Stopped`인 매니저는 조회하지 않는다.

종료 오류 집계, 루트 오브젝트 파괴, 초기화 도중 종료와 `Update`·`Pause` 전달 세부는 [구조 문서의 종료](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#종료)와 [Ready 계약](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#ready-계약)을 따른다.

## 조회, 준비 대기, 새 작업 허용을 따로 나눴다

- **매니저는 `Global`로 조회한다.** 인자 전달이나 필드 캐시는 접근 경로를 늘리고 종료 순서 문제를 숨길 수 있다.
- **매니저별 Ready와 호스트 전체 Ready를 구분한다.** 초기화 중 앞서 준비된 매니저를 쓸 수 있고, 전체 준비가 필요한 호출자는 `WhenReadyAsync`를 기다린다.
- **조회 가능 여부와 새 작업 가능 여부를 나눈다.** 종료 중 정리 작업은 Ready 매니저를 조회할 수 있지만, 취소된 수명 아래에서 새 로드나 대여는 시작하지 않는다.
- **준비 대기자에게 초기화 오류를 반복 전달하지 않는다.** 대기자마다 같은 오류를 다시 보고하지 않도록 준비 신호는 성공과 취소로만 끝내고, 오류는 초기화를 시작한 경계에서 한 번 보고한다.
- **초기화는 등록 순서대로, 종료는 역순으로 한다.** 뒤에 등록된 매니저가 앞의 매니저에 의존할 수 있고, 종료 시에는 의존 대상이 먼저 사라지지 않는다.

## LifecycleTests가 실제 Global과 ManagerHost로 생명주기를 검사한다

이 동작을 확인하는 콘솔 테스트와 Unity 테스트, 실행 방법은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 조회와 새 작업 검사는 각각 한 함수에 있다

`Global.GetManager<T>()`는 매니저별 Ready만 검사한다. 전체 준비가 필요하면 별도로 `Global.WhenReadyAsync`를 기다린다.

```csharp
public static T GetManager<T>() where T : ManagerBase
{
    if (s_instance == null)
        throw new InvalidOperationException("Global is not available.");

    return s_instance.host.GetReadyManager<T>();
}
```

`ManagerBase.ThrowIfWorkUnavailableInternal()`은 새 작업을 받기 전에 수명 토큰과 Ready 상태를 확인한다.

```csharp
protected void ThrowIfWorkUnavailableInternal()
{
    LifetimeToken.ThrowIfCancellationRequested();

    if (State != ManagerState.Ready)
        throw new InvalidOperationException($"{Name} cannot accept work from {State}.");
}
```
