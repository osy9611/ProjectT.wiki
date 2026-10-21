# Actor

<aside>

로직(POCO `BaseActor`)과 몸체(MonoBehaviour `ComBaseActor`)로 나뉘어 있던 Actor를 `ComBaseActor` 하나로 통합했다.
스폰 단위 수명(`Spawn` → `OnRelease`)과 풀·씬·입력·스킬 연동을 기반 클래스의 생명주기 한 곳에서 처리한다. 상태는 private enum `ActorState` 하나로 관리한다.

</aside>

### 개요

| 항목 | 내용 |
| --- | --- |
| 구조 | `ComBaseActor : MonoBehaviour, IPoolable, IAbilityOwner` 하나. 모듈(입력 컨텍스트, `SkillAgent`, `Status`)은 Actor가 필드로 소유 |
| 수명 | 컴포넌트 수명(`Awake → OnInit … OnDestroy`)과 스폰 수명(`Spawn → OnEnter → Enable ⇄ Disable → OnRelease`)을 분리 |
| 스폰 진입·종료 | 진입은 공개 `Spawn()` 하나, 종료는 풀 반납과 파괴로만 일어남(`Despawn` 없음) |
| 상태 | private enum `ActorState` 11값. 각 호출은 허용된 상태에서만 진행하고, 나머지 상태에서는 무시하거나 예외를 던진다 |
| 실패 처리 | catch 없이 첫 실패를 그대로 전파하고, Actor를 `Faulted` 또는 `EndFaulted`로 격리해 파괴로 정리 |
| 결과 | 통합 전 496줄(두 클래스) → 현재 `ComBaseActor.cs` 406줄. 소유자 재검사(`IsCurrentInternal`) 15곳 → 0곳 |

상세 계약은 [actor-lifecycle.md](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md)에 있다.

### 기존 문제

리팩토링 전에는 로직 객체(`BaseActor`)와 몸체 컴포넌트(`ComBaseActor`)를 나눴다. 샘플 Actor를 만들어 보면서 분리 구조의 비용이 드러났다.

| 문제 | 내용 |
| --- | --- |
| 클래스 이중화 | Actor 하나에 클래스 두 개(`SampleActor` + `SampleActorLogic`)가 필요했다. 컴포넌트는 캐스팅으로 로직 값을 읽었다 |
| Transform 접근 불가 | 로직은 Transform에 접근할 수 없어 입력 처리(로직)와 이동(컴포넌트)이 두 클래스로 갈라졌다 |
| 훅 중복 | `OnInit/OnEnter/OnUpdate/Enable/Disable`이 양쪽에 있어 코드를 둘 위치의 기준이 없었다 |
| 소유권 코드 | 두 객체의 수명이 따로 움직여 `ValidateOwnerInternal`, `AttachInternal`, `changingActor`, 훅마다의 `IsCurrentInternal` 재검사가 생겼다(15곳) |
| 씬 연동 공백 | `SceneBase.Stop()`과 Scope 해제 사이에 다음 프레임 대기와 언로드가 끼어 있어, 씬 Scope 풀의 Actor가 그동안 입력·Update를 계속 받을 수 있었다 |
| 오류 집계 | Actor·입력 경로에 try/catch와 `ErrorCollector`/`AggregateException` 집계가 있어 같은 오류가 여러 번 보고될 수 있었다 |

분리 구조가 주던 이점을 하나씩 확인했는데 실제로 남는 것은 "대여마다 새 상태" 하나였다. 서버 동기화는 데이터 클래스와 매니저 계층이 맡으므로 로직 객체가 경계가 될 필요가 없었다. 남은 이점은 스폰 시작·종료 훅에서 상태를 초기화하는 계약으로 대체했다.

### 현재 구조

| 구성 요소 | 책임 |
| --- | --- |
| `ComBaseActor` | 생명주기, `ActorState`, 입력 컨텍스트 등록, 풀 연동, 모듈 정리 순서 |
| `ComPivotAgent` | `[RequireComponent]`로 함께 붙는 피벗 컴포넌트 |
| `InputContext` | `RegisterInputContext`로 등록. 활성화 시 `Global.Input.AddContext`로 추가, 비활성화·스폰 종료 시 `context.Owner`에서 제거. `InputManager.Controller`는 internal이다 |
| `SkillAgent` / `Status` | 필요한 파생 Actor만 `OnInit`에서 `AddSkillAgent()`·`AddStatus()`로 추가(opt-in). 구동·정리는 기반 클래스가 담당 |
| `PoolManager.ClearScope` | 씬 정지 직후 씬 Scope 풀을 정리하고 해당 Scope의 새 대여를 거부 |

상태 값은 `ActorState` 하나다. 이전의 `SpawnState`와 bool(`destroying`, `faulted`, `spawnTransitioning`, `deactivating`)을 모두 이 enum으로 합쳤다. 남은 bool은 `initialized` 하나다.

| 값 | 뜻 |
| --- | --- |
| `None` | 스폰하지 않은 상태. 처음 상태이자 스폰 종료가 성공한 뒤의 상태 |
| `Entering` | `OnEnter` 실행 중 |
| `EnterFailed` | `OnEnter`가 실패한 스폰. 활성화와 재스폰을 하지 않고 반납·파괴에서 정리한다 |
| `Entered` | 스폰했지만 비활성 |
| `Active` | 스폰했고 활성. 입력·프레임·스킬 틱을 받는다 |
| `Deactivating` | 일반 비활성화(`OnDisable`) 진행 중. 콜백에서의 재활성화는 허용하고 반납만 막는다 |
| `Ending` | 풀 반납에 의한 스폰 종료 진행 중 |
| `Faulted` | 비활성화가 중간에 실패한 Actor. 파괴가 스폰을 끝낸다 |
| `EndFaulted` | 스폰 종료가 중간에 실패한 Actor. 파괴에서 다시 정리하지 않는다 |
| `Destroying` | `OnDestroy`의 스폰 종료 진행 중 |
| `Destroyed` | `OnDestroy`가 끝난 상태 |

```mermaid
stateDiagram-v2
    [*] --> None
    None --> Entering: Spawn()
    Entering --> Entered: OnEnter 성공
    Entering --> EnterFailed: OnEnter 실패
    Entered --> Active: 활성화(Spawn 끝, OnEnable)
    Active --> Deactivating: OnDisable
    Deactivating --> Entered: 비활성화 완료
    Deactivating --> Active: 콜백에서 재활성화
    Deactivating --> Faulted: 비활성화 실패
    EnterFailed --> Ending: OnReturn
    Entered --> Ending: OnReturn
    Active --> Ending: OnReturn
    Ending --> None: 스폰 종료 성공
    Ending --> EndFaulted: 스폰 종료 실패
    EnterFailed --> Destroying: OnDestroy
    Entered --> Destroying: OnDestroy
    Active --> Destroying: OnDestroy
    Faulted --> Destroying: OnDestroy
    Destroying --> Destroyed: 스폰 종료(실패해도)
    None --> Destroyed: OnDestroy
    EndFaulted --> Destroyed: OnDestroy(정리 생략)
    Destroyed --> [*]
```

| 호출 | 진행하는 상태와 결과 | 무시하는 상태 | 예외 |
| --- | --- | --- | --- |
| `Spawn()` | `None` → `Entering` → `Entered` → (활성 계층이면) `Active`. `OnEnter` 실패 시 `EnterFailed` | 없음 | `Destroying`, `Destroyed`는 `ObjectDisposedException`. `Faulted`, `EndFaulted`와 그 밖의 상태는 `InvalidOperationException` |
| `OnEnable` | `Entered`, `Deactivating` → `Active` → `Enable` | 그 밖의 모든 상태 | 없음 |
| `OnDisable` | `Active` → `Deactivating` → `Entered`. 실패 시 `Faulted` | 그 밖의 모든 상태 | 없음 |
| `IPoolable.OnReturn` | `EnterFailed`, `Entered`, `Active` → `Ending` → `None`. 실패 시 `EndFaulted`. `None`, `Destroyed`는 `SpawnSerial`만 올린다 | 없음 | 아래 "반납 거부" 조건은 `InvalidOperationException` |
| `OnDestroy` | `Destroying`을 거쳐 항상 `Destroyed`. `Faulted`와 스폰 중인 상태는 스폰 종료를 실행한다 | `None`, `EndFaulted`는 스폰 종료를 건너뛴다 | 스폰 종료의 예외를 전파한다. 상태는 그래도 `Destroyed`가 된다 |
| `Update`의 자동 틱, `TickSkills`, `OnUpdate`, `OnLateUpdate` | `Active` | 그 밖의 모든 상태 | 없음 |

`ComponentState`와 Start 보정은 `Spawn()`이 즉시 Enter하게 되면서 필요 없어져 제거했다.

### 핵심 계약·흐름

**생명주기 순서**

| 경로 | 순서 |
| --- | --- |
| 첫 대여 | `OnGet` → `SetActive(true)` → Awake·`OnInit` → OnEnable(`None`이라 무시) → `Spawn()` → `OnEnter` → `Enable` |
| 재대여 | `OnGet` → `SetActive(true)` → OnEnable(무시) → `Spawn()` → `OnEnter` → `Enable` |
| 일반 비활성화 | `Deactivating`에서 입력 분리 → `onReset` → 스킬 취소 → `Disable`. 스폰은 유지 |
| 풀 반납 | 반납 거부 검사 → `Ending` → (`Active`였으면) 입력 분리·`onReset`·스킬 취소·`Disable` → `onReset` → `SkillAgent`·`Status` 해제 → `OnRelease` → `None` → 풀이 `SetActive(false)` |
| 파괴 | `Destroying` → 스폰 중이거나 `Faulted`면 반납과 같은 정리 → `Destroyed` → 입력 등록 최종 분리(`finally`) |

- 첫 대여 때는 풀의 `OnGet`이 Awake보다 먼저 온다. 재대여 때는 `Get`이 반환되기 전에 OnEnable이 끝난다. 그래서 생명주기만으로는 스포너가 데이터를 넣은 뒤에 Enter하도록 보장할 수 없어 공개 `Spawn()`을 두었다.
- 사용 방법은 `Global.Pool.Get(...)` → 파생 클래스 고유 설정 함수 → `Spawn()`이다(`TurnBattleRunner.SpawnUnit`의 `unit.Setup(spec)`).
- `None`이 아닌 상태의 `Spawn()`은 예외로 거부한다. 재스폰은 반납 후 재대여로 한다.
- 스폰 종료는 상태와 관계없이 `SpawnSerial`을 올린다. 효과는 이 값의 변화로 시전자의 반납·재스폰·파괴를 판단한다.

**반납 거부**

다음 상황에서 `IPoolable.OnReturn`은 상태를 바꾸기 전에 `InvalidOperationException`을 던진다. 진행 중인 처리가 반납된 객체나 다음 스폰에 상태를 남기기 때문이다.

- 스폰 전환 중(`Entering`, `Ending`, `Destroying`). `OnEnter`나 `OnRelease` 안에서 자기 자신을 반납하는 경우다.
- 일반 비활성화 중(`Deactivating`). `Disable`이나 `onReset` 안에서 반납하는 경우다.
- 스킬·효과 호출 중(`SkillAgent.IsInCall`). 스킬 틱, 스킬 취소, 효과 콜백이 여기에 든다.
- Status 알림 중(`Status.IsInCall`). `OnStatChanged`, `OnResourceChanged` 구독자가 반납하는 경우다.
- 격리된 Actor(`Faulted`, `EndFaulted`).

반납은 호출이 끝난 뒤에 한다. 스킬 틱 뒤에 오는 `OnUpdate`나, 스킬 호출이 반환된 뒤가 그 자리다.

**실패 계약**

생명주기 함수는 `completed` 플래그 하나와 finally로 상태만 바꾸고 원래 예외를 그대로 전파한다. 단계마다 try/finally를 겹치면 앞 단계가 실패한 상태로 뒤 훅이 실행되고, 뒤에서 난 예외가 첫 예외를 가린다.

| 실패 지점 | 결과 상태 | 정리 |
| --- | --- | --- |
| `OnInit` | 상태 변화 없음, `initialized`는 false | 다음 `Spawn()`이 다시 초기화한다 |
| `OnEnter` | `EnterFailed` | 반납하면 스폰 종료를 실행해 `None`이 된다. 재스폰은 거부, 활성화는 무시한다 |
| `Enable` | `Active` 유지 | 격리하지 않는다 |
| 비활성화 단계 | `Faulted`. 콜백이 재활성화한 뒤 실패했으면 다시 등록된 입력도 분리한다 | 반납·스폰은 `InvalidOperationException`으로 거부하고, 재활성화(`OnEnable`)는 무시한다. 파괴가 스폰을 끝낸다 |
| 스폰 종료 단계 | `EndFaulted` | 반납·스폰은 `InvalidOperationException`으로 거부하고, 재활성화는 무시한다. 파괴에서 다시 정리하지 않는다 |

격리된 Actor는 상태가 오염되었을 수 있으므로 다시 활성화·스폰·반납하지 않는다. 반납이 실패한 객체는 `Pool<T>`의 활성 목록에 남고, `PooledObject`도 콜백이 모두 성공해야 GameObject를 비활성화한다. 남은 Actor는 다음 경로에서 파괴된다.

- `Global.Pool.Destroy(obj)`. `Pool<T>.Remove`가 `OnReturn` 예외와 관계없이 finally에서 파괴한다.
- Scope 정리(`PoolManager.ClearScope`, `PoolManager.Clear`). `Pool<T>.ClearInternal`이 객체마다 `OnReturn`과 파괴를 시도하고 예외를 모아 마지막에 던진다.

**틱과 OnUpdate의 실패는 격리하지 않는다**

`Update`는 `Active`일 때 스킬을 먼저 틱하고(`AutoTickSkills`가 true일 때), 상태가 여전히 `Active`이면 `OnUpdate`를 호출한다. 만료와 쿨다운이 반영된 뒤 `OnUpdate`가 판단하게 하려는 순서다. 틱 중 비활성화·반납되면 `OnUpdate`를 호출하지 않는다.

틱이나 `OnUpdate`가 실패해도 Actor는 `Active`로 남는다. 다른 Actor에 건 효과의 실패도 이 경로로 올라오므로, 여기서 격리하면 실패하지 않은 Actor가 격리된다. 남은 태그와 수정자는 반납·파괴의 해제가 정리하고, 보고는 Unity 실행 경계가 한다.

반납 거부, 실패 계약, 틱 실패 비격리의 정본은 actor-lifecycle.md의 [호출 중 반납은 거부한다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#호출-중-반납은-거부한다), [실패는 첫 예외를 전파하고 Actor를 격리한다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#실패는-첫-예외를-전파하고-actor를-격리한다), [틱과 OnUpdate의 실패는 격리하지 않는다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#틱과-onupdate의-실패는-격리하지-않는다) 절이다.

턴제처럼 프레임 시간과 다른 단위로 효과와 쿨다운을 진행하려면 `AutoTickSkills`를 false로 재정의하고 `TickSkills(deltaTime)`을 직접 호출한다(`TurnUnit`은 `TickSkills(1f)`). `TickSkills`도 `Active`일 때만 진행하므로 비활성·반납된 Actor의 효과와 쿨다운은 흐르지 않는다.

**씬 연동**
- `SceneManager.StopEntryInternal`이 `Stop()` 직후 `Global.Pool.ClearScope(scope)`를 동기로 호출한다. 단일 전환, Additive 해제, 진입 실패, 매니저 종료가 모두 이 경로를 지난다.
- 씬 수명 Actor는 씬 Scope 풀에서 빌려야 한다. App Scope(`Global.Resource.AppScope`)로 빌린 Actor는 씬 정지 때 반납되지 않는다.
- 앱 종료 중에는 `SceneManager`보다 나중에 등록된 매니저(UI, Sound)가 이미 종료되어 있으므로 `Disable`·`OnRelease`는 이 매니저들에 의존하지 않는다.
- 비활성화와 스폰 종료는 `Global.Input`을 조회하지 않고 `context.Owner`에서 컨텍스트를 제거한다. Actor의 `OnDestroy`는 `InputManager`의 Controller 해제 뒤에 올 수 있다.

### 주요 코드

`Spawn()`: 상태 검사, 초기화 보정, 스폰 번호 증가, 스킬 등록 열기, `OnEnter`, 활성화까지 한 진입점에서 진행한다.

```csharp
// Client/Assets/Script/Actor/ComBaseActor.cs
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

`IPoolable.OnReturn()`: 상태를 바꾸기 전에 반납 거부 조건을 검사한다.

```csharp
// Client/Assets/Script/Actor/ComBaseActor.cs
// 풀 반납은 스폰을 끝낸다. 스폰 전환, 비활성화, 스킬·효과 호출, Status 알림 중 반납되면 진행 중인 처리가 반납된 객체에 상태를 남기므로 거부한다.
// 반납은 호출이 끝난 뒤(틱 뒤의 OnUpdate, 호출 반환 뒤) 한다.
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

`EndSpawnInternal()`: 반납과 파괴가 공유하는 스폰 종료 경로. catch 없이 `completed` 플래그와 `finally`로 `None` 또는 `EndFaulted`를 정한다.

```csharp
// Client/Assets/Script/Actor/ComBaseActor.cs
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

`Update()`: 틱 뒤에 `OnUpdate`를 호출하고, 실패해도 격리하지 않는다.

```csharp
// Client/Assets/Script/Actor/ComBaseActor.cs
// 만료와 쿨다운이 반영된 뒤 OnUpdate가 판단하도록 먼저 틱한다. 틱 중 비활성화·반납되면 OnUpdate를 호출하지 않는다.
// 틱·OnUpdate 실패는 Enable 실패처럼 격리하지 않고 Active로 둔다. 남은 태그·수정자는 반납·파괴의 해제가 정리하고, 보고는 Unity 실행 경계가 한다.
// 다른 Actor에 건 효과의 실패도 이 경로로 올라오므로 여기서 격리하면 실패하지 않은 Actor가 격리된다.
private void Update()
{
    if (state == ActorState.Active && AutoTickSkills)
        skillAgent?.TickInternal(Time.deltaTime);

    if (state == ActorState.Active)
        OnUpdate(Time.deltaTime);
}
```

### 리팩토링 기록

| 커밋 | 결정 | 이유 |
| --- | --- | --- |
| [`1341c56`](https://github.com/osy9611/ProjectT/commit/1341c564bb2bc94dfa13645fa719666019a343e4) | Actor·Pool의 try/catch 제거 | 개별 객체 경로에서는 오류를 잡지 않고 전파한다는 규칙 적용 |
| [`9be754d`](https://github.com/osy9611/ProjectT/commit/9be754d1b8f8849b1ff8848eca5d8ffc114e84bb) | 입력·Actor 경로의 `ErrorCollector`/`AggregateException` 제거 | 같은 오류의 중복 보고 방지. 첫 예외를 원래 스택 그대로 전파 |
| [`61799bd`](https://github.com/osy9611/ProjectT/commit/61799bd49a14800aec579e398f635968dfe5e023) | `BaseActor`를 `ComBaseActor`로 통합, `Spawn()` 도입, 씬 정지 직후 씬 Scope 풀 정리 | 소유권·교체 코드 제거, 씬 정지와 Scope 해제 사이 공백 해소 |
| [`c56035d`](https://github.com/osy9611/ProjectT/commit/c56035db88fe6fa1c55de1658dba9c7c6e4164aa) | `ComponentState`와 Start 보정 제거 | `Spawn()`이 즉시 Enter하므로 Start까지 미루는 상태가 필요 없어짐. bool 두 개로 충분(이후 변경: `54c14296`) |
| [`41c1f6c`](https://github.com/osy9611/ProjectT/commit/41c1f6c4c72cd900a899931890130120ebe2a380) | 반납 거부 시 비활성화, Dispose 실패 시 Root 누수 수정 | 통합 리뷰에서 보류한 풀 결함(B5·B7)을 별도 커밋으로 수정 |
| [`988dc96`](https://github.com/osy9611/ProjectT/commit/988dc96e01710306946edfa8d99704b347bad1b7) | 입력 등록 진입점을 `Global.Input.AddContext`/`RemoveContext`로 옮기고 `Controller`의 같은 메서드를 internal로 내림. 다른 곳에 등록된 컨텍스트는 `context.Owner`로 판정 | 기능의 공개 진입점은 담당 매니저에 둔다는 규칙 적용 |
| [`69bb58e`](https://github.com/osy9611/ProjectT/commit/69bb58e5e7d10cd2659cd53fa7c823a3d8421fa1), [`bb13a09`](https://github.com/osy9611/ProjectT/commit/bb13a090f29013a5113d6d592d3691cb3252d0bd) | 스킬·효과·Status 호출 중 반납을 `OnReturn`에서 상태 변경 전에 거부 | 상태 변경 지점마다 흩어진 세대 비교 방어 대신 반납 진입점 하나에서 막음 |
| [`54c1429`](https://github.com/osy9611/ProjectT/commit/54c142964cfe4f8158817e6077725fd2cb20ed0d) | `SpawnState`와 bool(`destroying`, `faulted`, `spawnTransitioning`, `deactivating`)을 `ActorState` 하나로 통합. 격리를 `Faulted`와 `EndFaulted`로 나눔 | 상태 하나만 보고 Spawn·반납·활성화 허용 여부를 알 수 있게 함. 두 실패는 파괴 때 정리 여부가 다름 |
| [`9e402af`](https://github.com/osy9611/ProjectT/commit/9e402af6c8f4467c33ffbb8637abf79aa1274dfa) | 틱·`OnUpdate` 실패를 격리하지 않는 계약을 `Update` 주석으로 고정 | 다른 Actor에 건 효과의 실패로 실패하지 않은 Actor가 격리되는 것을 막음 |

- **`Despawn`을 두지 않음**: 스폰 종료 진입점을 반납·파괴 두 개로 고정했다. 진입점이 늘면 정리 순서를 맞출 곳도 늘어난다.
- **`Awake`는 `protected virtual` 유지**: 파생 클래스가 `base.Awake()`를 빠뜨리거나 `OnInit`이 실패한 경우는 `Spawn()`에서 보정한다.
- **실패 계약 변경**: "OnRelease 예외 우선"(3단계 try/finally 체인)에서 "첫 실패 전파 + `faulted` 격리"로 바꿨다. 실패한 객체를 이어서 정리하지 않고 파괴로 넘긴다(이후 변경: `54c14296`, `faulted` bool을 `Faulted`·`EndFaulted` 상태로 분리하고 `OnEnter` 실패는 `EnterFailed`로 구분).
- **기각한 대안**
  - 제네릭 `ComBaseActor<TData>.Spawn(TData)`: 사용 근거가 없는 추상화. 파생 클래스 설정 함수 + `Spawn()`으로 충분하다.
  - 공통 모듈 인터페이스·등록 목록: 모듈은 Actor가 필드로 소유하는 데서 시작한다.
  - 씬 배치 Actor용 `spawnOnStart` 옵션: 배치 담당 스크립트가 `Spawn()`을 호출한다.
- **행동 함수**: Actor는 `Move(dir)`, `Jump()` 같은 행동 함수를 공개하고, InputContext 콜백은 이 함수만 호출한다. AI나 서버 명령도 같은 함수를 쓰게 하려는 것이다.

### 검증

`Tools/LifecycleTests`의 `ActorSpawnTests`, `ActorReturnTests`, `ActorInputTests`, `ActorSkillTests`와 Unity Test Runner `P0FeatureSample`이 다룬다. 실행 방법과 기준선은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

### 남은 과제

- 실제 게임 Actor 구현과 AbilitySystem 연결(현재 사용처는 `SampleActor`, `TurnUnit`)
- `[RequireComponent(typeof(ComPivotAgent))]`가 모든 Actor에 런타임에서 읽지 않는 컴포넌트를 강제한다.
- 호출 중 반납 거부 때문에 "효과 틱 안에서 HP 0이 되면 즉시 반납"은 할 수 없다.
- 틱 실패 뒤 남은 태그가 실제 문제를 일으키면 비격리 계약을 다시 본다.
- 부팅 씬 구성(Global이 `Test.unity`, `FeatureSample.unity`, `TurnBattleSample.unity`에 있음)
- IL2CPP 기기 빌드 미검증

전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
