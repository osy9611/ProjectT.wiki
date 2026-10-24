# Manager Lifecycle

`Global`은 매니저 9개를 등록 순서대로 초기화하고 역순으로 종료한다. 초기화 중에도 이미 Ready인 매니저는 조회할 수 있고, 전체 준비는 `WhenReadyAsync`로 따로 기다린다. 수명 토큰이 취소된 뒤에는 Ready 매니저도 새 작업을 받지 않지만 종료 정리를 위한 조회는 허용한다.

이 페이지는 매니저 생명주기의 설계 이유와 호출자가 알아야 할 계약을 요약한다. 부팅 순서, 등록 순서의 근거, Ready 계약과 종료 세부 규칙의 정본은 [구조 문서의 진입점과 매니저 생명주기](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#진입점과-매니저-생명주기)다.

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

`Failed`는 매니저가 아닌 호스트의 최종 상태다. 초기화가 실패하면 호스트는 시작한 매니저를 역순으로 정리한 뒤 `Failed`가 된다. 시작하지 않은 매니저는 `Created`로 남는다.

## 초기화는 Awake에서 등록 순서로, 종료는 토큰 취소 뒤 역순으로 진행한다

아래 두 그림은 `Global`, `ManagerHost`, `ManagerBase` 코드의 호출 순서대로 그렸다. 첫 그림은 초기화, 둘째 그림은 종료다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다. 각 상자 아래 줄의 꼬리표는 검증 절 표의 꼬리표 열과 같고, 그 단계나 분기를 검사하는 시나리오를 가리킨다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    S1["Awake, AfterSceneLoad가 Init 호출<br/>global-instance"]
    S2["sink 지정, DontDestroyOnLoad, ManagerHost 생성, RegisterManagers<br/>same-ref · absent-global"]
    S3["매니저를 등록 순서로 초기화, 끝난 매니저부터 Ready<br/>partial-ready"]
    S4["호스트 Ready, 준비 대기자 깨움, 일시정지 상태 전달<br/>ready-wait · early-waiter · waiter-cancel"]
    F1["두 번째 Global<br/>컴포넌트 파괴, 활성 인스턴스 유지"]
    F2["중복 등록, 초기화 시작 뒤 등록<br/>예외, 호스트는 그대로<br/>registration"]
    F3["매니저 초기화 실패<br/>시작한 매니저 역순 정리, 호스트 Failed, 오류는 Global 초기화 경계에서 한 번 보고<br/>startup-fail · cleanup-errors<br/>dependency-order"]
    X["초기화 전이나 도중에 종료<br/>준비 대기는 취소로 끝나고<br/>늦게 끝난 매니저도 Ready가 되지 않는다<br/>shutdown-before-init · shutdown-during-init<br/>reentrant-cancel"]

    S1 --> S2 --> S3 --> S4
    S1 -.-> F1
    S2 -.-> F2
    S3 -.-> F3
    S4 ~~~ X

    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#444441
    classDef step fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef fail fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef stop fill:#FFFFFF,stroke:#5F5E5A,color:#444441,stroke-dasharray:5 4
    class S1,S4 edge
    class S2,S3 step
    class F1,F2,F3 fail
    class X stop
```

초기화된 호스트는 다음 그림의 경로로 종료한다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    E1["OnApplicationQuit, OnDestroy가 Global.Shutdown 호출"]
    E2["ManagerHost.Shutdown 사유와 상태 검사"]
    E3["호스트 Stopping, 공유 수명 토큰 취소<br/>shutdown-work"]
    E4["시작한 매니저를 역순으로 Stopping, OnShutdown, 루트 파괴, Stopped<br/>reverse-order · root"]
    E5["호스트 Stopped, Global.Shutdown이 모은 예외를 한 번 보고하고 sink 해제<br/>global-instance"]
    G2["InitializationFailure 사유<br/>ArgumentException, 호스트는 그대로<br/>reserved-reason"]
    G5["이미 Stopping, Stopped, Failed<br/>아무것도 하지 않는다<br/>reverse-order · cleanup-errors"]
    G3["취소 콜백 예외<br/>모아 두고 매니저 정리 계속<br/>cancel-throw"]
    G4["OnShutdown 실패<br/>루트 파괴와 다음 매니저 정리 계속, 예외 모음<br/>cleanup-fail"]
    X["Update, Pause 순회 중 종료<br/>남은 매니저 콜백을 건너뛴다<br/>update-stop"]

    E1 --> E2 --> E3 --> E4 --> E5
    E2 -.-> G2
    E2 -.-> G5
    E3 -.-> G3
    E4 -.-> G4
    E5 ~~~ X

    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#444441
    classDef step fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef fail fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef stop fill:#FFFFFF,stroke:#5F5E5A,color:#444441,stroke-dasharray:5 4
    class E1,E5 edge
    class E2,E3,E4 step
    class G2,G5,G3,G4 fail
    class X stop
```

그림에 담지 않은 조건은 다음과 같다.

- `AfterSceneLoad`는 활성 `Global`마다 `Init`을 다시 호출한다. 이미 등록된 인스턴스는 바로 돌아온다.
- 맨 앞의 `InputManager`는 동기로 초기화되므로 `Global.Awake` 안에서 Ready가 된다. 이 보장은 `Init`이 `RegisterManagers`를 동기로 실행한다는 전제에 기댄다.
- `Global.Shutdown`은 등록된 `Global`에서만 진행한다. `OnApplicationQuit`은 `ShutdownReason.ApplicationExit`, `OnDestroy`는 `ShutdownReason.Normal`을 넘긴다.
- 매니저 초기화 실패 뒤 정리는 `ShutdownReason.InitializationFailure`로 진행하고, 정리 오류는 초기화 오류 뒤에 묶여 함께 보고된다(`cleanup-errors`).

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

콘솔 테스트 `LifecycleTests`와 `NotificationTests`는 제품의 `Global.cs`, `ManagerHost.cs`, `ManagerBase.cs`를 그대로 컴파일해 실행한다. 꼬리표 표의 시나리오는 모두 `LifecycleTests`에 있고, `global-instance`만 `ErrorReporterTests`, 나머지는 `Program.cs`의 시나리오다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `global-instance` | `ErrorReporter: recreated or duplicate Global does not duplicate sinks` | 중복 `Global`이 활성 인스턴스를 바꾸지 않고, 종료한 `Global`의 sink는 종료 오류까지 한 번 기록한 뒤 해제된다 |
| `same-ref` | `registration returns the same reference and missing types stay absent` | 등록한 매니저가 그대로 조회되고 등록하지 않은 타입은 조회되지 않는다 |
| `absent-global` | `Global: absent Global and unstarted host cannot expose registered managers` | `Global`이 없거나 초기화 전이면 매니저를 조회할 수 없다 |
| `registration` | `duplicate registration and mutation after startup rejected` | 중복 등록과 초기화 시작 뒤 등록이 거부된다 |
| `partial-ready` | `Global: initialized dependency is accessible while whole host remains pending` | 호스트 전체가 준비되기 전에도 Ready인 매니저는 조회되고, `Update`는 전달되지 않는다 |
| `startup-fail` | `partial startup failure rolls back failing manager and preserves error` | 초기화 실패 시 실패한 매니저까지 정리하고 원래 오류를 보존하며, 시작하지 않은 매니저는 건드리지 않는다 |
| `cleanup-errors` | `initialization failure delivers cleanup errors after the initialization error` | 정리 오류가 초기화 오류 뒤에 묶여 전달되고, `Failed` 뒤 `Shutdown`은 다시 정리하지 않는다 |
| `dependency-order` | `out-of-order dependency fails and rolls back` | 뒤에 등록된 매니저에 의존한 초기화는 실패하고 정리된다 |
| `ready-wait` | `ready waits for preparation; concurrent waiters; gated updates` | 여러 대기자와 중복 `InitializeAsync`가 준비 뒤 함께 끝나고, `Update`·`Pause`는 Ready 동안에만 전달된다 |
| `early-waiter` | `Global: readiness waiter started before Global awakens resolves after it becomes ready` | `Global`보다 먼저 시작한 `WhenReadyAsync`도 준비 뒤 끝난다 |
| `waiter-cancel` | `canceling one readiness waiter leaves other waiters alive` | 호출자 토큰 취소는 그 대기만 끝낸다 |
| `shutdown-before-init` | `shutdown before initialization settles waiters without initializing` | 초기화 전 종료는 대기를 취소로 끝내고 매니저를 초기화하지 않는다 |
| `shutdown-during-init` | `shutdown during await cancels readiness and prevents late Ready` | 초기화 도중 종료하면 준비 대기가 취소되고 늦게 Ready가 되지 않는다 |
| `reentrant-cancel` | `synchronous cancellation callback reentrancy keeps normal shutdown` | 수명 토큰 취소 콜백이 초기화를 동기로 끝내도 초기화 실패가 아닌 정상 종료로 처리된다 |
| `reserved-reason` | `external shutdown cannot claim initialization failure` | 외부의 `InitializationFailure` 종료 요청은 거부되고 호스트 상태는 바뀌지 않는다 |
| `shutdown-work` | `Global: shutdown resolves ready dependencies and rejects new work` | 종료 중 앞선 매니저는 조회되고 새 작업은 취소로 거부된다 |
| `cancel-throw` | `throwing cancellation subscriber does not stop cleanup` | 취소 콜백 예외가 매니저 정리를 막지 않는다 |
| `reverse-order` | `reverse shutdown preserves dependencies; same display names use exact types` | 역순 종료 중 의존 매니저가 Ready로 남고, 두 번째 `Shutdown`은 아무것도 하지 않는다 |
| `root` | `root: manager uses Global parent and shutdown preserves Global` | 매니저 루트는 `Global` 아래에 생기고 종료 때 루트만 파괴된다 |
| `cleanup-fail` | `cleanup failure does not skip other managers or root cleanup` | 한 매니저의 정리 실패가 나머지 정리와 루트 파괴를 막지 않는다 |
| `update-stop` | `shutdown inside update prevents remaining manager callbacks` | `Update` 중 종료하면 남은 매니저 콜백을 건너뛴다 |

`NotificationTests`는 생명주기에 따른 새 작업 허용과 종료 시 구독 정리를 확인한다. Unity에서는 `ProjectTSamplePlayModeTests.P0FeatureSample`의 `setup` 검사 그룹이 실제 부팅을 확인한다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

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
