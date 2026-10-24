# Actor

Actor는 MonoBehaviour 하나(`ComBaseActor`)다. 풀에서 대여한 뒤 공개 `Spawn()`으로 스폰을 시작하고, 반납이나 파괴로 스폰을 끝낸다. 입력 컨텍스트 등록, 스킬·Status 정리, 풀 연동은 기반 클래스의 생명주기가 맡고, 생명주기 단계가 실패하면 첫 예외를 그대로 전파한 뒤 Actor를 격리 상태로 바꿔 파괴할 때까지 다시 쓰지 않는다.

이 페이지는 Actor 생명주기의 설계 이유와 Actor를 만드는 개발자가 알아야 할 계약을 요약한다. 상태 값과 호출별 상태 전이의 정본은 [Actor 생명주기 문서의 상태는 ActorState 하나가 정한다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#상태는-actorstate-하나가-정한다)와 [호출마다 진행하는 상태와 거부하는 상태가 정해져 있다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#호출마다-진행하는-상태와-거부하는-상태가-정해져-있다)이다. 스폰과 스폰 종료의 단계는 [초기화가 끝나지 않은 Actor는 Spawn이 다시 초기화한다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#초기화가-끝나지-않은-actor는-spawn이-다시-초기화한다)와 [반납과 파괴는 같은 스폰 종료 경로를 지난다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#반납과-파괴는-같은-스폰-종료-경로를-지난다)에, 씬 Scope 풀 연동은 [씬 Scope 풀은 씬 정지 직후 정리된다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#씬-scope-풀은-씬-정지-직후-정리된다)에 있다.

## 이전 구조는 로직과 몸체가 나뉘어 수명과 소유자를 따로 맞춰야 했다

- Actor를 로직 객체(POCO `BaseActor`)와 몸체 컴포넌트(`ComBaseActor`)로 나눴다. Actor 하나에 클래스가 두 개(`SampleActor`, `SampleActorLogic`) 필요했고, 컴포넌트는 캐스팅으로 로직 값을 읽었다.
- 로직은 Transform에 접근할 수 없어 입력 처리는 로직에, 이동은 컴포넌트에 갈라졌다. `OnInit`, `OnEnter`, `OnUpdate`, `Enable`, `Disable`이 양쪽에 있어 코드를 둘 위치의 기준이 없었다.
- 두 객체의 수명이 따로 움직여 `ValidateOwnerInternal`, `AttachInternal`, `changingActor`와 훅마다의 `IsCurrentInternal` 재검사가 15곳에 생겼다.
- 씬 정지와 씬 Scope 해제 사이에 다음 프레임 대기와 언로드가 끼어 있어, 씬 Scope 풀의 Actor가 그동안 입력과 Update를 계속 받았다.
- Actor와 입력 경로에 try/catch와 `ErrorCollector`, `AggregateException` 집계가 있어 같은 오류가 여러 번 보고될 수 있었다.

## ComBaseActor 하나가 상태, 입력 등록, 모듈 정리 순서를 가진다

| 구성 요소 | 책임 |
| --- | --- |
| `ComBaseActor` | 생명주기와 상태(private enum `ActorState`), 입력 컨텍스트 목록, 풀 콜백(`IPoolable`), 기반 모듈 정리 순서. `IAbilityOwner`로 `SkillAgent`, `Status`, `SpawnSerial`을 노출한다 |
| `ComPivotAgent` | `[RequireComponent]`로 함께 붙는 피벗 컴포넌트다. 초기화 때 `PivotAgent`로 가져온다 |
| `InputContext` | 파생 Actor가 만들어 `RegisterInputContext`로 등록한다. Actor가 `Active`인 동안만 Controller에 붙어 입력을 받는다 |
| `SkillAgent`, `Status` | 필요한 파생 Actor만 `OnInit`에서 `AddSkillAgent()`, `AddStatus()`로 붙인다. 틱, 취소, 해제는 기반 클래스가 부른다 |
| `PoolManager` | 대여(`Get`), 반납(`Return`), 파괴(`Destroy`)의 진입점이다. `ClearScope`는 씬 정지 직후 씬 Scope 풀을 정리하고 그 Scope의 새 대여를 거부한다 |

상태 값마다의 뜻은 정본의 [상태 표](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#상태는-actorstate-하나가-정한다)에 있다. 수명은 컴포넌트 수명(`Awake`, `OnInit`부터 `OnDestroy`까지 한 번)과 스폰 수명(대여마다 `Spawn()`부터 `OnRelease`까지) 두 겹이다.

## 스폰은 검사, 초기화 보정, 진입, 활성화 순서로 진행하고 스폰 종료는 반납과 파괴가 맡는다

아래 두 그림은 Actor 하나를 대여해 스폰하고 반납할 때까지를 `ComBaseActor` 코드의 호출 순서대로 그렸다. 첫 그림은 스폰, 둘째 그림은 비활성화와 스폰 종료다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다. 각 상자 아래 줄의 꼬리표는 검증 절 표의 꼬리표 열과 같고, 그 단계나 분기를 검사하는 시나리오를 가리킨다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    S1["대여, 설정 함수, Spawn() 상태 검사<br/>first-borrow · spawn-twice"]
    S2["초기화 보정, OnInit<br/>base-awake · init-retry"]
    S3["스폰 번호 증가, 스킬 등록 열기, OnEnter<br/>enter-fail · enter-enable"]
    S4["활성화, 입력 컨텍스트 추가, Enable<br/>inactive-spawn · enable-fail"]
    S5["Active, 프레임마다 스킬 틱, OnUpdate, OnLateUpdate<br/>tick-order"]
    F1["거부<br/>상태는 그대로"]
    F2["OnInit 실패<br/>None 유지, 다음 Spawn()이 다시 초기화"]
    F3["진입 실패(EnterFailed)<br/>활성화·재스폰 거부, 반납이 정리"]
    F4["Enable 실패<br/>격리하지 않고 Active 유지"]
    F5["틱·OnUpdate 실패<br/>격리하지 않고 Active 유지"]

    S1 --> S2 --> S3 --> S4 --> S5
    S1 -.-> F1
    S2 -.-> F2
    S3 -.-> F3
    S4 -.-> F4
    S5 -.-> F5

    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#444441
    classDef step fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef fail fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef stop fill:#FFFFFF,stroke:#5F5E5A,color:#444441,stroke-dasharray:5 4
    class S1,S5 edge
    class S2,S3,S4 step
    class F1,F2,F3,F4,F5 fail
```

스폰된 Actor는 다음 그림의 경로로 비활성화되고 스폰을 끝낸다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    E1["Active<br/>스폰 중"]
    E2["일반 비활성화와 재활성화, 스폰 유지<br/>plain-disable"]
    E3["반납 요청 검사<br/>return-reject · call-reject"]
    E4["스폰 종료: 비활성화, 입력 리셋, 스킬·Status 해제, OnRelease<br/>release-once · module-order"]
    E5["None, 풀이 비활성화하고 재대여 가능<br/>reborrow"]
    G2["격리 상태(Faulted)<br/>입력 분리, 파괴가 스폰 종료"]
    G3["반납 거부<br/>대여 유지, 호출이 끝난 뒤 다시 반납"]
    G4["격리 상태(EndFaulted)<br/>반납 거부, 파괴는 스폰 종료를 건너뜀<br/>end-fail"]
    X["어느 단계에서든 파괴(OnDestroy)<br/>스폰 종료를 실행하고 Destroyed가 되며 입력 등록을 모두 해제한다<br/>destroy · scene-stop"]

    E1 --> E2 --> E3 --> E4 --> E5
    E2 -.-> G2
    E3 -.-> G3
    E4 -.-> G4
    E5 ~~~ X

    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#444441
    classDef step fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef fail fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef stop fill:#FFFFFF,stroke:#5F5E5A,color:#444441,stroke-dasharray:5 4
    class E1,E5 edge
    class E2,E3,E4 step
    class G2,G3,G4 fail
    class X stop
```

그림에 담지 않은 조건은 다음과 같다.

- 초기화 보정은 초기화가 끝나지 않은 Actor에만 실행한다. 그 Actor가 비활성 계층에 있으면 `Spawn()`은 훅을 부르지 않고 `InvalidOperationException`을 던진다.
- 비활성 계층에서 `Spawn()`하면 활성화 없이 `Entered`로 끝나고, 나중에 `OnEnable`이 활성화한다. 이 Actor를 반납하면 비활성화 단계 없이 스폰 종료를 실행한다.
- 일반 비활성화와 스폰 종료의 비활성화는 입력 컨텍스트 분리, `onReset`, 활성 스킬 취소, `Disable` 순서다. 일반 비활성화의 콜백에서 재활성화하면 남은 단계를 건너뛰고 `Active`로 끝난다.
- 스폰 종료는 상태와 관계없이 스폰 번호를 올린다. `None`, `EndFaulted`, `Destroyed`인 Actor는 그 뒤 아무것도 하지 않는다.
- 씬이 정지하면 `PoolManager.ClearScope`가 그 씬 Scope 풀의 Actor를 반납한 뒤 파괴한다(`scene-stop`).

단계별 세부와 상태 전이는 [초기화가 끝나지 않은 Actor는 Spawn이 다시 초기화한다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#초기화가-끝나지-않은-actor는-spawn이-다시-초기화한다), [비활성화는 입력을 먼저 분리하고 Disable을 마지막에 부른다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#비활성화는-입력을-먼저-분리하고-disable을-마지막에-부른다), [반납과 파괴는 같은 스폰 종료 경로를 지난다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#반납과-파괴는-같은-스폰-종료-경로를-지난다)를 따른다.

## Actor 구현은 훅만 재정의하고 Spawn과 반납으로 스폰을 시작하고 끝낸다

- 파생 클래스는 `OnInit`, `OnEnter`, `Enable`, `Disable`, `OnUpdate`, `OnLateUpdate`, `OnRelease`를 재정의한다. 이 훅들은 기반 클래스에서 비어 있어 base를 호출하지 않아도 된다. 입력 등록과 정리는 기반 클래스의 private Unity 메시지(`OnEnable`, `OnDisable`, `Update`, `LateUpdate`, `OnDestroy`)가 하므로 파생 클래스는 같은 이름의 메시지를 선언하지 않는다.
- `Awake`는 `protected virtual`이다. 재정의하면 `base.Awake()`를 호출한다. 빠뜨리거나 `OnInit`이 실패하면 다음 `Spawn()`이 초기화를 다시 실행한다. `Start`는 없다.
- 훅마다 맡는 일이 정해져 있다.
  - `OnInit`은 컴포넌트 수명 동안 한 번 만드는 것(`AddSkillAgent()`, `AddStatus()`, 재사용할 `InputContext`)을 만든다.
  - `OnEnter`는 스폰 단위 상태를 채우고, `OnRelease`는 그 상태를 비운다. 풀은 GameObject와 컴포넌트를 그대로 재사용하므로 이전 스폰의 값이 남지 않게 하는 책임은 이 두 훅에 있다. `OnRelease`는 `OnEnter`가 중간에 실패한 스폰에도 호출된다.
  - 이벤트 구독은 `Enable`에서 하고 `Disable`에서 해제한다.
- 스폰은 `Global.Pool.Get(...)`, 파생 클래스의 설정 함수, `Spawn()` 순서로 호출한다. 스폰 데이터는 설정 함수로 넘기고, 씬에 배치한 Actor도 배치 담당 스크립트가 `Spawn()`을 호출한다. `Spawn()`은 `None`일 때만 진행한다.
- 스폰 종료는 `Global.Pool.Return(obj)`(반납)과 파괴뿐이다. `Despawn`은 없고, 재스폰은 반납 뒤 다시 대여한다. 씬 수명 Actor는 씬 Scope 풀에서 대여한다. 앱 Scope 풀의 Actor는 씬이 정지해도 반납되지 않는다.
- 스폰 전환, 비활성화, 스킬·효과 호출, Status 이벤트 중의 반납은 `InvalidOperationException`으로 거부된다. 반납은 호출이 끝난 뒤에 한다. 스킬 틱 뒤에 오는 `OnUpdate`나 호출이 돌아온 뒤가 그 자리다.
- 입력 컨텍스트는 Actor가 가진다.
  - `OnInit`에서 만들어 `RegisterInputContext`로 등록하면 컴포넌트 수명 동안 등록되어 있고, 스폰이 끝나면 Controller에서만 분리된다. `OnDestroy`가 최종 분리한다.
  - `OnEnter`에서 만든 컨텍스트는 같은 스폰의 `OnRelease`에서 `UnregisterInputContext`로 해제한다. 해제하지 않으면 스폰마다 누적된다.
  - 컨텍스트를 Actor끼리 공유하지 않는다. `onReset`은 늦게 한 번 더 호출되어도 안전해야 한다. 콜백은 Actor의 행동 함수(`Move`, `Jump` 같은)만 호출한다.
- Actor는 다음 경우에 격리 상태가 된다.
  - 일반 비활성화의 `onReset`, 스킬 취소, `Disable`이 실패하면 `Faulted`가 된다.
  - 반납의 스폰 종료 단계(`Disable`, `onReset`, 스킬·Status 해제, `OnRelease`)가 실패하면 `EndFaulted`가 된다. 파괴 중의 실패는 예외를 전파하고 `Destroyed`로 끝난다.
- 격리된 Actor는 `Spawn()`과 반납을 거부하고 활성화해도 입력과 프레임을 받지 않는다. 예외는 잡아서 재시도하지 않고 Unity 실행 경계까지 전파하며, Actor는 `Global.Pool.Destroy(obj)`나 풀 정리(`ClearScope`, `Clear`)의 파괴로 치운다. `OnEnter` 실패(`EnterFailed`)는 격리 상태가 아니므로 반납하면 정리되고 다시 쓸 수 있다.

입력 컨텍스트의 세부 규칙은 [입력 컨텍스트는 Actor가 Active인 동안만 입력을 받는다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#입력-컨텍스트는-actor가-active인-동안만-입력을-받는다)에, 실패 지점별 결과와 격리 상태 계약은 [실패는 첫 예외를 전파하고 Actor를 격리한다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#실패는-첫-예외를-전파하고-actor를-격리한다)에 있다.

## 하나로 합친 Actor는 Spawn 한 진입점으로 시작하고 실패하면 정리를 멈추고 격리한다

- **로직 객체와 컴포넌트를 나누지 않는다.** 분리 구조가 주던 이점(로직 교체, Unity와 무관한 실행, 서버 통신 경계, 입력 스키마 분리, 대여마다 새 상태)을 하나씩 확인했더니 실제로 쓰이는 것은 대여마다 새 상태 하나였다. 이 이점은 `OnEnter`와 `OnRelease`에서 스폰 단위 상태를 초기화하는 계약으로 대신했다. 서버 동기화는 데이터 클래스와 매니저 계층이 맡으므로 로직 객체가 경계일 필요가 없다. 합친 뒤로 소유자 재검사가 사라지고 훅 뒤의 확인은 `ActorState` 비교만 남았다.
- **스폰 진입은 공개 `Spawn()` 하나다.** 첫 대여 때는 풀의 `OnGet`이 `Awake`보다 먼저 오고, 재대여 때는 `Get`이 끝나기 전에 `OnEnable`이 끝난다. 생명주기만으로는 스포너가 데이터를 넣은 뒤에 진입한다고 보장할 수 없어 호출자가 부르는 진입점을 두었다. `Spawn()`이 바로 진입하므로 `Start`까지 진입을 미루던 `ComponentState`와 `Start` 보정도 지웠다. 버린 대안은 제네릭 `ComBaseActor<TData>.Spawn(TData)`와 씬 배치용 `spawnOnStart` 옵션이다.
- **스폰 종료는 반납과 파괴 두 경로로 고정한다.** 진입점이 늘면 정리 순서를 맞출 곳도 늘어나므로 `Despawn`을 두지 않았다. 두 경로는 `EndSpawnInternal` 하나를 지난다.
- **`Awake`는 `protected virtual`로 두고 `Spawn()`이 보정한다.** 파생 클래스가 `Awake`를 재정의할 수 있어야 하므로 private으로 막지 않았다. 대신 base 누락과 `OnInit` 실패를 `Spawn()`의 초기화 보정이 받는다.
- **상태는 enum 하나로 둔다.** 이전의 `SpawnState`와 `destroying`, `faulted`, `spawnTransitioning` 플래그를 `ActorState` 하나로 합쳐, 상태 하나만 보고 스폰, 반납, 활성화 허용 여부를 알 수 있게 했다. 초기화 여부(`initialized`)만 따로 둔다. 격리 상태는 파괴 때 스폰 종료를 실행하느냐에 따라 `Faulted`와 `EndFaulted`로 나눴다.
- **실패한 Actor는 정리를 이어 가지 않고 격리한다.** 단계마다 try/finally를 겹치면 앞 단계가 실패한 상태로 뒤 훅이 실행되고, 뒤에서 난 예외가 첫 예외를 가린다. 그래서 함수마다 `completed` 플래그 하나로 실패를 표시하고 상태만 바꾼다. `OnRelease` 예외를 우선하던 3단계 try/finally 체인과 롤백 catch는 버렸다.
- **호출 중 반납은 반납 진입점에서 거부한다.** 상태 변경 지점마다 세대를 비교하던 방어를 지우고 `IPoolable.OnReturn` 한 곳에서 상태를 바꾸기 전에 막았다.
- **틱과 `OnUpdate`의 실패는 격리하지 않는다.** 다른 Actor에 건 효과의 실패도 이 경로로 올라오므로, 여기서 격리하면 실패하지 않은 Actor가 격리된다.
- **씬 Scope 풀은 씬 정지 직후 정리한다.** 씬 Scope는 언로드 뒤에 해제되므로, 그 사이 씬 Scope 풀의 Actor가 입력과 프레임 처리를 계속하지 않게 `SceneManager`가 씬 정지 직후 `ClearScope`를 부른다.
- **종료 경로에서는 `Global.Input`을 조회하지 않는다.** `Object.Destroy`는 프레임 끝에 실행되어 Actor의 `OnDestroy`가 `InputManager`의 Controller 해제 뒤에 올 수 있다. 그래서 비활성화와 스폰 종료는 컨텍스트가 붙은 Controller(`context.Owner`)에서만 분리한다.
- **모듈 프레임워크를 먼저 만들지 않는다.** 공통 모듈 인터페이스나 등록 목록 없이 `SkillAgent`와 `Status`를 Actor가 필드로 가진다.

## ActorSpawnTests, ActorReturnTests, ActorInputTests, ActorSkillTests가 스폰과 스폰 종료의 실패 정리를 검사한다

콘솔 테스트 `LifecycleTests`의 `ActorSpawnTests`, `ActorReturnTests`, `ActorInputTests`, `ActorSkillTests`는 제품의 `ComBaseActor`, `PoolManager`, `InputManager`, `Controller`, 스킬 시스템(`AbilitySystem`)을 그대로 컴파일하고 Unity 메시지를 테스트가 직접 보내 실행한다. 이름 앞의 `actor:`와 `actor skill:`은 출력에 붙는 접두어다. 주요 시나리오는 다음과 같다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `first-borrow` | `actor: first borrow enters immediately at spawn after awake and enable` | 첫 대여는 `Awake`와 `OnEnable` 뒤 `Spawn()`에서 바로 진입한다 |
| `spawn-twice` | `actor: reborrow enters immediately on spawn and rejects spawning twice` | 재대여도 `Spawn()`에서 바로 진입하고, 두 번째 `Spawn()`은 거부된다 |
| `base-awake` | `actor: derived awake without base call is completed at spawn` | `base.Awake()`를 빠뜨린 Actor를 `Spawn()`이 한 번 초기화한 뒤 진입한다 |
| `init-retry` | `actor: init failure is retried by spawn and a failed retry propagates without entering or releasing` | `OnInit` 실패는 `Spawn()`이 다시 시도하고, 다시 실패하면 진입·스폰 종료 없이 전파한다 |
| `enter-fail` | `actor: enter failure is released once on return and the next spawn enters again` | 진입 실패한 스폰은 반납 때 한 번 정리되고 다음 스폰은 다시 진입한다 |
| `enter-enable` | `actor: enter failure cannot activate on a later enable` | 진입 실패한 Actor는 나중의 `OnEnable`로 활성화되지 않는다 |
| `inactive-spawn` | `actor: spawn while inactive enters without activation and a later enable activates` | 비활성 상태의 `Spawn()`은 활성화 없이 진입하고, 나중의 `OnEnable`이 활성화한다 |
| `enable-fail` | `actor: enable hook failure is cleaned up by the next disable` | `Enable` 실패는 격리하지 않고 다음 비활성화가 정리한다 |
| `tick-order` | `actor skill: skill tick runs before the update hook and a tick that deactivates skips it` | 스킬 틱이 `OnUpdate`보다 먼저 오고, 틱 중 비활성화되면 `OnUpdate`를 건너뛴다 |
| `plain-disable` | `actor: plain disable keeps the spawn until the pool return` | 일반 비활성화는 반납 전까지 스폰을 유지한다 |
| `disable-fail` | `actor: input reset failure on plain disable detaches every context, propagates unchanged, skips the disable hook and quarantines until destruction releases once` | 일반 비활성화의 `onReset` 실패는 모든 컨텍스트를 분리하고 그대로 전파되며, Actor는 파괴가 한 번 정리할 때까지 격리된다 |
| `return-reject` | `actor: returning during a spawn transition is rejected and keeps the object borrowed` | 스폰 전환 중 반납은 거부되고 객체는 대여된 채 남는다 |
| `call-reject` | `actor skill: returning from a skill, effect or status callback is rejected, keeps the spawn and a return after the call releases once` | 스킬·효과·Status 콜백 안의 반납은 거부되고, 호출 뒤 반납은 한 번 정리한다 |
| `release-once` | `actor: release hook runs once after disable on destruction and pool return` | 반납과 파괴 모두 `Disable` 뒤 `OnRelease`를 한 번 부른다 |
| `module-order` | `actor skill: a stat effect raises the stat, pool return removes its modifier in the agent release before the status is cleared and a respawn starts clean` | 반납은 `Status`를 비우기 전에 `SkillAgent` 해제에서 수정자를 제거한다 |
| `end-fail` | `actor: release hook failure during return propagates unchanged after ending the spawn and dispose destroys without releasing again` | 반납 중 `OnRelease` 실패는 그대로 전파되고, 풀 정리는 다시 정리하지 않고 파괴한다 |
| `reborrow` | `actor: reborrow does not keep the previous spawn state after the release hook` | 재대여한 Actor에 이전 스폰의 상태가 남지 않는다 |
| `destroy` | `actor: destroy detaches contexts once and keeps the shared controller for other actors` | 파괴는 컨텍스트를 한 번 분리하고 다른 Actor가 쓰는 Controller는 남긴다 |
| `scene-stop` | `actor: scene scope pooled actor is released and stops input and updates right after scene stop` | 씬 Scope 풀의 Actor는 씬 정지 직후 정리되어 입력과 Update를 받지 않는다 |
| `destroy-fail` | `actor: disable hook failure during destruction propagates unchanged, skips the release hook and still unregisters input` | 파괴 중 `Disable` 실패는 그대로 전파되고 `OnRelease`는 건너뛰지만 입력 등록은 해제된다 |
| `nested-disable` | `actor: a nested disable from an input reset reenable keeps returns rejected for the rest of the outer disable` | `onReset`의 재활성화 뒤 중첩 비활성화가 끝나도 바깥 비활성화 동안 반납 거부가 유지된다 |
| `any-order` | `actor: scene pool cleanup, return and destruction in any order release the actor once` | 씬 풀 정리, 반납, 파괴가 어떤 순서로 와도 한 번만 정리한다 |
| `per-spawn-input` | `actor: per-spawn contexts registered in enter and released in release do not accumulate across reborrows` | `OnEnter`에서 등록하고 `OnRelease`에서 해제한 컨텍스트는 재대여에 누적되지 않는다 |
| `shared-input` | `actor: one input context cannot be registered by two actors until the first unregisters or is destroyed` | 한 컨텍스트를 두 Actor가 등록할 수 없다 |
| `input-shutdown` | `actor: input shutdown detaches contexts and later actor cleanup does not query the stopped manager` | `InputManager`가 먼저 종료되어도 뒤이은 스폰 종료와 파괴는 종료된 매니저를 조회하지 않는다 |
| `serial` | `actor: spawn serial changes on every spawn start and end, on destruction and on destruction without a spawn` | 스폰 번호가 스폰 시작과 모든 스폰 종료, 스폰 없는 파괴에서도 오른다 |

틱과 `OnUpdate`의 실패가 Actor를 `Active`로 두는 분기(그림의 틱·`OnUpdate` 실패 상자)를 직접 검사하는 시나리오는 아직 없다.

Unity에서는 `ProjectTSamplePlayModeTests.P0FeatureSample`의 `actor` 검사 그룹이 실제 씬에서 스폰, 비활성화와 재활성화, Respawn, 반납, 반납 뒤 재사용과 입력 컨텍스트 등록 수를 확인한다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 진입, 반납 거부, 스폰 종료는 ComBaseActor의 세 함수에 있다

`SampleActor.OnInit()`은 재사용할 입력 컨텍스트를 만들어 등록하고 기반 모듈을 붙인다.

```csharp
protected override void OnInit()
{
    // 여러 Actor가 같은 입력을 함께 받도록 consume을 끈다. 상위 우선순위 컨텍스트가 consume하면 이 컨텍스트는 받지 못한다.
    context ??= new InputContext($"SampleActor{GetInstanceID()}", 0)
        .Bind("Player/Move", OnMoveInternal, eInputEvent.Performed | eInputEvent.Cancel, consume: false, onReset: () => MoveDirection = Vector2.zero)
        .Bind("Player/Jump", OnJumpInternal, eInputEvent.Performed, consume: false);

    RegisterInputContext(context);
    hudPivot ??= CreateHudPivotInternal();
    AddSkillAgent();
    AddStatus().DefineResource(SkillDefinitions.HpStat, SkillDefinitions.MaxHpStat);
    // ...
}
```

`ComBaseActor.Spawn()`은 상태 검사, 초기화 보정, 진입, 활성화를 한 진입점에서 진행한다.

```csharp
public void Spawn()
{
    if (state == ActorState.Destroying || state == ActorState.Destroyed)
        throw new ObjectDisposedException(GetType().Name);

    if (state == ActorState.Faulted || state == ActorState.EndFaulted)
        throw new InvalidOperationException("Faulted actor cannot be spawned.");

    if (state != ActorState.None)
        throw new InvalidOperationException("Actor is already spawned or in a spawn transition.");

    // 파생 클래스가 base.Awake()를 호출하지 않았거나 OnInit이 실패했으면 여기서 다시 초기화한다. 활성 계층에 있으면 Awake는 이미 지났다.
    if (!initialized)
    {
        if (!gameObject.activeInHierarchy)
            throw new InvalidOperationException("Actor must be active before it is spawned.");

        InitializeInternal();
    }

    spawnSerial++;
    // 스킬 등록은 스폰 종료가 해제를 보장하는 상태부터 열어 OnEnter에서 등록할 수 있게 한다.
    state = ActorState.Entering;
    skillAgent?.OpenInternal();
    bool completed = false;
    try
    {
        OnEnter();
        completed = true;
    }
    finally
    {
        if (!completed && state == ActorState.Entering)
            state = ActorState.EnterFailed;
    }

    if (state != ActorState.Entering)
        return;

    state = ActorState.Entered;
    if (isActiveAndEnabled)
        ActivateInternal();
}
```

`ComBaseActor`의 `IPoolable.OnReturn()`은 상태를 바꾸기 전에 반납 거부 조건을 모두 검사한다.

```csharp
void IPoolable.OnReturn()
{
    if (state == ActorState.Entering || state == ActorState.Ending || state == ActorState.Destroying)
        throw new InvalidOperationException("Actor cannot be returned during a spawn transition.");

    if (state == ActorState.Deactivating)
        throw new InvalidOperationException("Actor cannot be returned during deactivation.");

    if (skillAgent?.IsInCall == true || status?.IsInCall == true)
        throw new InvalidOperationException("Actor cannot be returned during a skill, effect or status call.");

    if (state == ActorState.Faulted || state == ActorState.EndFaulted)
        throw new InvalidOperationException("Faulted actor cannot be returned to the pool.");

    EndSpawnInternal(ActorState.Ending);
}
```

`ComBaseActor.EndSpawnInternal()`은 반납과 파괴가 함께 지나는 스폰 종료 경로다. catch 없이 `completed` 플래그와 finally로 `None`이나 `EndFaulted`를 정한다.

```csharp
private void EndSpawnInternal(ActorState ending)
{
    // 스폰하지 않은 동안 출처로 잡힌 효과도 반납·파괴 뒤에는 이 Actor의 Status를 쓰지 않도록 스폰 상태와 관계없이 바꾼다.
    spawnSerial++;
    var previous = state;
    if (previous == ActorState.None || previous == ActorState.EndFaulted || previous == ActorState.Destroyed)
        return;

    state = ending;
    bool completed = false;
    try
    {
        if (previous == ActorState.Active)
            RunDeactivationInternal(ending);

        ResetInputContextsInternal(inputContexts);

        // 기반 클래스가 관리하는 모듈은 파생 훅보다 먼저 정리한다. 버프가 건 수정자는 Status를 비우기 전에 제거되어야 한다.
        skillAgent?.ReleaseInternal();
        status?.ReleaseInternal();
        OnRelease();
        completed = true;
    }
    finally
    {
        if (state == ActorState.Ending)
            state = completed ? ActorState.None : ActorState.EndFaulted;
    }
}
```
