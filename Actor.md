# Actor

<aside>

로직(POCO `BaseActor`)과 몸체(MonoBehaviour `ComBaseActor`)로 나뉘어 있던 Actor를 `ComBaseActor` 하나로 통합했다.
스폰 단위 수명(`Spawn` → `OnRelease`)과 풀·씬·입력·스킬 연동을 기반 클래스의 생명주기 한 곳에서 처리하도록 정리했다.

</aside>

### 개요

| 항목 | 내용 |
| --- | --- |
| 구조 | `ComBaseActor : MonoBehaviour, IPoolable, IAbilityOwner` 하나. 모듈(입력 컨텍스트, `SkillAgent`, `Status`)은 Actor가 필드로 소유 |
| 수명 | 컴포넌트 수명(`Awake → OnInit … OnDestroy`)과 스폰 수명(`Spawn → OnEnter → Enable ⇄ Disable → OnRelease`)을 분리 |
| 스폰 진입·종료 | 진입은 공개 `Spawn()` 하나, 종료는 풀 반납과 파괴로만 일어남(`Despawn` 없음) |
| 실패 처리 | catch 없이 첫 실패를 그대로 전파하고, Actor는 `faulted`로 격리해 파괴로 정리 |
| 결과 | 코드 496줄 → 350줄, 소유권 재확인 15곳 → 1곳 |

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
| `ComBaseActor` | 생명주기, 스폰 상태, 입력 컨텍스트 등록, 풀 연동, 모듈 정리 순서 |
| `ComPivotAgent` | `[RequireComponent]`로 함께 붙는 피벗 컴포넌트 |
| `InputContext` | `OnInit`에서 등록. 활성화 시 `Global.Input.Controller`에 추가, 비활성화 시 `context.Owner`에서 제거 |
| `SkillAgent` / `Status` | 필요한 파생 Actor만 `OnInit`에서 `AddSkillAgent()`·`AddStatus()`로 추가(opt-in). 구동·정리는 기반 클래스가 담당 |
| `PoolManager.ClearScope` | 씬 정지 직후 씬 Scope 풀을 정리하고 해당 Scope의 새 대여를 거부 |

```mermaid
stateDiagram-v2
    [*] --> None
    None --> Entering: Spawn()
    Entering --> Entered: OnEnter 성공
    Entered --> Active: OnEnable / Enable
    Active --> Entered: OnDisable / Disable
    Entering --> None: 반납·파괴 정리
    Entered --> None: 반납·파괴 정리
    Active --> None: 반납·파괴 정리
```

상태 값은 `SpawnState`와 bool 네 개(`initialized`, `destroying`, `faulted`, `spawnTransitioning`)다.
`ComponentState`와 Start 보정은 `Spawn()`이 즉시 Enter하게 되면서 필요 없어져 제거했다.

### 핵심 계약·흐름

**생명주기 순서**

| 경로 | 순서 |
| --- | --- |
| 첫 대여 | `OnGet` → `SetActive(true)` → Awake·`OnInit` → OnEnable(대기) → `Spawn()` → `OnEnter` → `Enable` |
| 재대여 | `OnGet` → `SetActive(true)` → OnEnable(대기) → `Spawn()` → `OnEnter` → `Enable` |
| 일반 비활성화 | `Disable` ⇄ `Enable`만 실행. 스폰은 유지 |
| 풀 반납 | 전환 잠금 → 입력 분리·리셋 → 스킬 취소 → `Disable` → `SkillAgent`·`Status` 해제 → `OnRelease` → 풀이 `SetActive(false)` |
| 파괴 | `destroying` → 스폰 중이면 반납과 같은 정리 → 입력 등록 최종 분리 |

- 첫 대여 때는 풀의 `OnGet`이 Awake보다 먼저 온다. 재대여 때는 `Get`이 반환되기 전에 OnEnable이 끝난다. 그래서 생명주기만으로는 스포너가 데이터를 넣은 뒤에 Enter하도록 보장할 수 없어 공개 `Spawn()`을 두었다.
- 사용 방법은 `Global.Pool.Get(...)` → 파생 클래스 고유 설정 함수 → `Spawn()`이다.
- 스폰 중 `Spawn()` 호출과 전환 중 반납은 예외로 거부한다. 재스폰은 반납 후 재대여로 한다.

**실패 계약**

| 상황 | 계약 |
| --- | --- |
| `OnInit` 실패 | 예외 전파, `initialized`는 false로 남는다. 다음 `Spawn()`이 다시 초기화한다 |
| `OnEnter` 실패 | `Entering`에 남아 이후 활성화·재시도를 막고, 반납·파괴에서 정리한다 |
| 비활성화·스폰 종료 실패 | 단계를 순서대로 실행하다 처음 실패한 단계에서 멈추고 그 예외를 그대로 전파한다 |
| 격리(`faulted`) | 상태가 오염되었을 수 있으므로 `Spawn()`·반납을 거부한다. 풀 활성 목록에 남아 풀 Clear·Dispose·씬 정리 때 파괴된다 |
| 항상 보장 | 입력 분리, `SpawnState.None` 확정, 전환 잠금 해제, 파괴 시 입력 등록 최종 해제(`finally`) |

**씬 연동**
- `SceneManager.StopEntryInternal`이 `Stop()` 직후 `Global.Pool.ClearScope(scope)`를 동기로 호출한다. 단일 전환, Additive 해제, 진입 실패, 매니저 종료가 모두 이 경로를 지난다.
- 씬 수명 Actor는 씬 Scope 풀에서 빌려야 한다. App Scope로 빌린 Actor는 씬 정지 때 반납되지 않는다.
- 앱 종료 중에는 `SceneManager`보다 나중에 등록된 매니저(UI, Sound 등)가 이미 종료되어 있으므로 `Disable`·`OnRelease`는 이 매니저들에 의존하지 않는다.

### 주요 코드

`Spawn()`: 초기화 보정, 스폰 번호 증가, 스킬 등록 열기, `OnEnter`, 활성화까지 한 진입점에서 진행한다.

```csharp
// Client/Assets/Script/Actor/ComBaseActor.cs
public void Spawn()
{
    if (destroying)
        throw new ObjectDisposedException(GetType().Name);

    if (faulted)
        throw new InvalidOperationException("Faulted actor cannot be spawned.");
    // ...
    // 파생 클래스가 base.Awake()를 호출하지 않았거나 OnInit이 실패했으면 여기서 다시 초기화한다. 활성 계층에 있으면 Awake는 이미 지났다.
    if (!initialized)
    {
        // ...
        InitializeInternal();
    }

    spawnSerial++;
    // ...
    spawnState = SpawnState.Entering;
    skillAgent?.OpenInternal();
    spawnTransitioning = true;
    try
    {
        OnEnter();
    }
    finally
    {
        spawnTransitioning = false;
    }
    // ...
}
```

`EndSpawnInternal()`: 반납과 파괴가 공유하는 스폰 종료 경로. catch 없이 완료 플래그와 `finally`로 격리 여부를 기록한다.

```csharp
// Client/Assets/Script/Actor/ComBaseActor.cs
private void EndSpawnInternal()
{
    // 스폰하지 않은 동안 출처로 잡힌 효과도 반납·파괴 뒤에는 이 Actor의 Status를 쓰지 않도록 스폰 상태와 관계없이 바꾼다.
    spawnSerial++;
    if (spawnState == SpawnState.None)
        return;

    // 입력 리셋 콜백이 반납 중인 Actor를 다시 활성화하거나 스폰하지 않도록 리셋 전에 전환 잠금을 건다.
    bool wasTransitioning = spawnTransitioning;
    spawnTransitioning = true;
    bool completed = false;
    try
    {
        DeactivateInternal();
        ResetInputContextsInternal(inputContexts);

        // 기반 클래스가 관리하는 모듈은 파생 훅보다 먼저 정리한다. 버프가 건 수정자는 Status를 비우기 전에 제거되어야 한다.
        skillAgent?.ReleaseInternal();
        status?.ReleaseInternal();
        OnRelease();
        completed = true;
    }
    finally
    {
        spawnState = SpawnState.None;
        faulted |= !completed;
        spawnTransitioning = wasTransitioning;
    }
}
```

### 리팩토링 기록

| 커밋 | 결정 | 이유 |
| --- | --- | --- |
| [`1341c56`](https://github.com/osy9611/ProjectT/commit/1341c564bb2bc94dfa13645fa719666019a343e4) | Actor·Pool의 try/catch 제거 | 개별 객체 경로에서는 오류를 잡지 않고 전파한다는 규칙 적용 |
| [`9be754d`](https://github.com/osy9611/ProjectT/commit/9be754d1b8f8849b1ff8848eca5d8ffc114e84bb) | 입력·Actor 경로의 `ErrorCollector`/`AggregateException` 제거 | 같은 오류의 중복 보고 방지. 첫 예외를 원래 스택 그대로 전파 |
| [`61799bd`](https://github.com/osy9611/ProjectT/commit/61799bd49a14800aec579e398f635968dfe5e023) | `BaseActor`를 `ComBaseActor`로 통합, `Spawn()` 도입, 씬 정지 직후 씬 Scope 풀 정리 | 소유권·교체 코드 제거, 씬 정지와 Scope 해제 사이 공백 해소 |
| [`c56035d`](https://github.com/osy9611/ProjectT/commit/c56035db88fe6fa1c55de1658dba9c7c6e4164aa) | `ComponentState`와 Start 보정 제거 | `Spawn()`이 즉시 Enter하므로 Start까지 미루는 상태가 필요 없어짐. bool 두 개로 충분 |
| [`41c1f6c`](https://github.com/osy9611/ProjectT/commit/41c1f6c4c72cd900a899931890130120ebe2a380) | 반납 거부 시 비활성화, Dispose 실패 시 Root 누수 수정 | 통합 리뷰에서 보류한 풀 결함(B5·B7)을 별도 커밋으로 수정 |

- **`Despawn`을 두지 않음**: 스폰 종료 진입점을 반납·파괴 두 개로 고정했다. 진입점이 늘면 정리 순서를 맞출 곳도 늘어난다.
- **`Awake`는 `protected virtual` 유지**: 파생 클래스가 `base.Awake()`를 빠뜨리거나 `OnInit`이 실패한 경우는 `Spawn()`에서 보정한다.
- **실패 계약 변경**: "OnRelease 예외 우선"(3단계 try/finally 체인)에서 "첫 실패 전파 + `faulted` 격리"로 바꿨다. 실패한 객체를 이어서 정리하지 않고 파괴로 넘긴다.
- **기각한 대안**
  - 제네릭 `ComBaseActor<TData>.Spawn(TData)`: 사용 근거가 없는 추상화. 파생 클래스 설정 함수 + `Spawn()`으로 충분하다.
  - 공통 모듈 인터페이스·등록 목록: 모듈은 Actor가 필드로 소유하는 데서 시작한다.
  - 씬 배치 Actor용 `spawnOnStart` 옵션: 배치 담당 스크립트가 `Spawn()`을 호출한다.
- **행동 함수**: Actor는 `Move(dir)`, `Jump()` 같은 행동 함수를 공개하고, InputContext 콜백은 이 함수만 호출한다. AI나 서버 명령도 같은 함수를 쓰게 하려는 것이다.

### 검증

| 테스트 | 결과 (기록값) |
| --- | --- |
| `Tools/LifecycleTests` | 통합 시 221/221(Actor 46개). 이후 스킬 연동 `actor skill` 포함 전체 246 |
| 뮤테이션 검증 | 운영 코드에 넣은 뮤테이션 11개를 테스트가 모두 검출 |
| `Tools/PlayModeTests` (FeatureSample) | 107/107. Spawn·반납·Respawn·씬 전환, 씬 배치 Actor 12개 검사 포함 |

### 남은 과제

- 실제 게임 Actor 구현과 AbilitySystem 연결(현재 사용처는 `SampleActor`)
- 부팅 씬 구성(Global이 `Test.unity`에만 있음)
- IL2CPP 기기 빌드 미검증
