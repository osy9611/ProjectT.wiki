# Manager Lifecycle

`Global`은 매니저 9개를 등록 순서대로 초기화하고 역순으로 종료한다. 매니저별 Ready 조회와 전체 준비 대기를 구분하며, 수명 토큰이 취소된 뒤에는 새 작업을 막고 종료 정리에 Ready 매니저를 쓸 수 있게 한다.

이 페이지는 매니저 생명주기의 사용 계약과 설계 결정을 요약한다. 등록 순서의 근거와 종료 세부 규칙은 [저장소 구조 문서](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md)를 참고한다.

## 이전 구조의 문제

- `Global`이 매니저를 직접 만들고, 모든 매니저가 빈 함수까지 포함한 abstract 콜백 9개를 구현해야 했다.
- 상태와 취소 개념이 없어 초기화 완료와 종료 중 상태를 구분하기 어려웠고, 종료 콜백마다 호출 순서도 달랐다.
- 데이터 로드를 `Forget()`으로 실행해 초기화 실패를 전달할 경계가 없었다.

## 현재 구조

| 구성 요소 | 책임 |
| --- | --- |
| `Global` | 싱글턴 MonoBehaviour. Unity 생명주기를 호스트에 전달하고 매니저 조회·준비 대기·오류 보고 진입점을 제공한다 |
| `ManagerHost` | 매니저 등록, 순차 초기화, 역순 종료, 공유 준비 대기와 프레임 콜백 전달을 맡는다 |
| `ManagerBase` | 매니저 하나의 상태와 `LifetimeToken`을 관리한다. 매니저는 `OnInitializeAsync(token)`과 `OnShutdown(reason)`을 구현한다 |

등록 순서는 `Input → Patch → Resource → Notification → Data → Pool → Scene → UI → Sound`다. 이 순서가 초기화 순서이고, 종료는 그 반대로 진행한다. 각 위치의 의존 근거와 공개 진입점은 [구조 문서](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#등록-순서가-초기화-순서다)에 정리돼 있다.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Initializing: InitializeAsync
    Initializing --> Ready: OnInitializeAsync 완료
    Initializing --> Stopping: 종료 요청 또는 초기화 실패
    Ready --> Stopping: Shutdown
    Stopping --> Stopped
    Stopped --> [*]
```

`Failed`는 매니저가 아닌 호스트의 최종 상태다. 초기화가 실패하면 호스트는 시작한 매니저를 역순으로 정리한 뒤 `Failed`가 된다.

## 매니저 초기화와 종료 흐름

매니저 초기화는 첫 `Global`의 `Awake`에서 시작하고, 종료는 수명 토큰 취소 후 등록 역순으로 진행한다. `Global`은 매니저 등록을 마친 뒤 순차 초기화를 시작한다.

1. 첫 `Global`의 `Awake`가 `Init`을 호출한다. `Awake`가 실행되지 않은 활성 인스턴스는 `AfterSceneLoad`에서 초기화하고, 중복 인스턴스는 제거한다.
2. `Global.Init`은 `ErrorReporter`에 파일 sink를 지정하고 `Global`을 유지한 뒤 `ManagerHost`를 만든다. 이어서 `RegisterManagers`를 동기로 호출한다.
3. `InitializeAsync().Forget(LogException)`이 매니저를 등록 순서대로 초기화한다. 첫 `InputManager`는 동기로 준비된다.
4. `OnApplicationQuit`은 `Shutdown(ApplicationExit)`, `OnDestroy`는 `Shutdown(Normal)`을 호출한다.
5. `ManagerHost`는 `Stopping`으로 바꾸고 공유 수명 토큰을 취소한 뒤, 시작된 매니저를 역순으로 종료한다. 이미 종료 중이거나 끝난 호스트의 후속 호출은 무시한다.

## 핵심 기능

| 항목 | 계약 |
| --- | --- |
| 매니저 조회 | `Global.GetManager<T>()`와 정적 접근자는 Ready인 매니저만 반환한다. 미등록·미준비 상태면 예외를 던진다. 호스트 전체가 Ready인지 여부와는 별개다 |
| 전체 준비 대기 | `Global.WhenReadyAsync(token)`은 모든 매니저의 준비를 기다린다. 성공 또는 취소로 끝나며, 초기화 실패는 대기자에게 전달하지 않고 초기화 경계에서 한 번 보고한다. 호출자 토큰 취소는 그 호출자의 대기만 취소한다 |
| 새 작업 | Ready 매니저도 수명 토큰이 취소된 뒤에는 리소스 로드나 풀 대여를 시작하지 않는다. 종료 정리에 필요한 조회는 계속 허용한다 |
| 종료 | 호스트가 `Stopping`이 된 뒤 공유 토큰을 취소하고, 시작한 매니저만 역순으로 정리한다. 한 매니저의 종료가 실패해도 나머지 종료를 진행하고 예외를 모아 전달한다 |
| 매니저 루트 | `OnShutdown`이 실패해도 `ManagerBase`는 `finally`에서 루트 오브젝트를 파괴하고 `Stopped`가 된다 |
| 프레임 콜백 | `Update`와 `Pause`만 Ready 호스트에서 등록 순서로 전달한다. 순회 중 호스트가 Ready가 아니게 되면 나머지 매니저를 건너뛴다 |
| 오류 보고 | 초기화 오류는 초기화 경계에서, 종료 오류는 `Global.Shutdown`에서 한 번 보고한다 |

종료는 역순이므로 현재 정리 중인 매니저보다 먼저 등록된 의존 매니저는 아직 Ready일 수 있다. 정리 코드도 별도 캐시 대신 `Global`로 조회한다.

## 설계 선택과 이유

- **매니저는 `Global`로 조회한다.** 인자 전달이나 필드 캐시는 접근 경로를 늘리고 종료 순서 문제를 숨길 수 있다.
- **매니저별 Ready와 호스트 전체 Ready를 구분한다.** 초기화 중 앞서 준비된 매니저를 쓸 수 있고, 전체 준비가 필요한 호출자는 `WhenReadyAsync`를 기다린다.
- **조회 가능 여부와 새 작업 가능 여부를 나눈다.** 종료 중 정리 작업은 Ready 매니저를 조회할 수 있지만, 취소된 수명 아래에서 새 로드나 대여는 시작하지 않는다.
- **준비 대기자에게 초기화 오류를 반복 전달하지 않는다.** 초기화 오류는 초기화를 시작한 경계에서 한 번 보고하고, `WhenReadyAsync`는 성공 또는 취소로 끝낸다.
- **초기화는 등록 순서대로, 종료는 역순으로 한다.** 뒤에 등록된 매니저가 앞의 매니저에 의존할 수 있고, 종료 시에는 의존 대상이 먼저 사라지지 않는다.

## 구현 예시

`Global.GetManager<T>()`는 매니저별 Ready를 검사한다. 전체 준비가 필요하면 별도로 `Global.WhenReadyAsync`를 기다린다.

```csharp
public static T GetManager<T>() where T : ManagerBase
{
    if (s_instance == null || s_instance.host == null)
        throw new InvalidOperationException("Global is not available.");

    return s_instance.host.GetInitialized<T>();
}
```

새 작업은 매니저의 공통 검사로 수명 토큰과 Ready 상태를 확인한다.

```csharp
protected void ThrowIfWorkUnavailableInternal()
{
    LifetimeToken.ThrowIfCancellationRequested();

    if (State != ManagerState.Ready)
        throw new InvalidOperationException($"{Name} cannot accept work from {State}.");
}
```
