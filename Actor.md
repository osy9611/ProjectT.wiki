# Actor

로직 객체 `BaseActor`와 몸체 컴포넌트 `ComBaseActor`로 나뉘어 있던 Actor를 `ComBaseActor` 하나로 합치고, 스폰 수명과 풀·씬·입력·스킬 연동을 기반 클래스의 생명주기 한 곳에서 처리한다.

## Project J에서 무엇이 문제였나

- Actor 하나에 클래스가 두 개 필요했고, 로직은 Transform에 접근할 수 없어 입력 처리와 이동이 두 클래스로 갈라졌다.
- 두 객체의 수명이 따로 움직여 훅마다 소유자를 다시 검사하는 코드가 15곳에 생겼다.
- 씬 정지와 Scope 해제 사이에 다음 프레임 대기와 언로드가 끼어 있어, 씬 Scope 풀의 Actor가 그동안 입력과 Update를 계속 받았다.

## 구조

Actor의 상태는 private enum `ActorState` 하나다. 스폰 진입은 `Spawn()`, 스폰 종료는 풀 반납과 파괴 두 경로뿐이다.

```mermaid
stateDiagram-v2
    [*] --> None
    None --> Entering: Spawn()
    Entering --> Entered: OnEnter 성공
    Entering --> EnterFailed: OnEnter 실패
    Entered --> Active: 활성화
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
    Destroying --> Destroyed: 스폰 종료
    None --> Destroyed: OnDestroy
    EndFaulted --> Destroyed: OnDestroy, 정리 생략
    Destroyed --> [*]
```

| 구성 요소 | 책임 |
| --- | --- |
| `ComBaseActor` | 생명주기, `ActorState`, 입력 컨텍스트 등록, 풀 연동, 모듈 정리 순서 |
| `ComPivotAgent` | `[RequireComponent]`로 함께 붙는 피벗 컴포넌트 |
| `InputContext` | `RegisterInputContext`로 등록한다. 활성화 때 `Global.Input.AddContext`로 추가하고, 비활성화와 스폰 종료 때 `context.Owner`에서 제거한다 |
| `SkillAgent`, `Status` | 필요한 파생 Actor만 `OnInit`에서 `AddSkillAgent()`, `AddStatus()`로 추가한다. 구동과 정리는 기반 클래스가 맡는다 |
| `PoolManager.ClearScope` | 씬 정지 직후 씬 Scope 풀을 정리하고 그 Scope의 새 대여를 거부한다 |

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| 스폰 진입 | `Global.Pool.Get(...)`, 파생 클래스의 설정 함수, `Spawn()` 순서로 호출한다. `None`이 아닌 상태의 `Spawn()`은 예외를 던진다 |
| 스폰 종료 | 풀 반납(`IPoolable.OnReturn`)과 파괴 두 경로가 모두 `EndSpawnInternal`을 지난다. `Despawn`은 없다 |
| 반납 거부 | 스폰 전환, 비활성화, 스킬·효과 호출, Status 이벤트 중이거나 격리 상태이면 `OnReturn`은 상태를 바꾸기 전에 `InvalidOperationException`을 던진다 |
| 실패 | catch 없이 첫 예외를 전파하고 Actor를 `Faulted`나 `EndFaulted`로 격리한다. 격리된 Actor는 다시 활성화·스폰·반납하지 않고 파괴로 정리한다 |
| 틱 실패 | 스킬 틱과 `OnUpdate`의 실패는 격리하지 않고 `Active`로 둔다 |

상태 전이표, 생명주기 순서, 입력 컨텍스트 규칙의 정본은 [actor-lifecycle.md](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md)다.

## 설계 결정

- **로직 객체와 컴포넌트를 나누지 않는다.** 분리 구조가 주던 이점을 하나씩 확인했더니 실제로 남는 것은 "대여마다 새 상태" 하나였다. 이 이점은 스폰 시작·종료 훅에서 상태를 초기화하는 계약으로 대체했다. 서버 동기화는 데이터 클래스와 매니저 계층이 맡으므로 로직 객체가 경계일 필요가 없다.
- **스폰 진입은 공개 `Spawn()` 하나다.** 첫 대여 때는 풀의 `OnGet`이 Awake보다 먼저 오고, 재대여 때는 `Get` 호출이 끝나기 전에 OnEnable이 끝난다. 그래서 생명주기만으로는 스포너가 데이터를 넣은 뒤에 Enter한다고 보장할 수 없다. 버린 대안은 제네릭 `ComBaseActor<TData>.Spawn(TData)`와 씬 배치용 `spawnOnStart` 옵션이다.
- **상태는 enum 하나로 둔다.** 이전의 `SpawnState`와 bool 네 개를 `ActorState`로 합쳐, 상태 하나만 보고 스폰·반납·활성화 허용 여부를 알 수 있게 했다. 격리는 파괴 때 정리 여부가 달라 `Faulted`와 `EndFaulted`로 나눴다.
- **실패한 Actor는 정리를 이어 가지 않고 격리한다.** 단계마다 try/finally를 겹치면 앞 단계가 실패한 상태로 뒤 훅이 실행되고, 뒤에서 난 예외가 첫 예외를 가린다. 버린 대안은 `OnRelease` 예외를 우선하던 3단계 try/finally 체인이다.
- **호출 중 반납은 반납 진입점에서 거부한다.** 상태 변경 지점마다 세대를 비교하던 방어를 지우고 `OnReturn` 한 곳에서 막았다.
- **틱과 `OnUpdate`의 실패는 격리하지 않는다.** 다른 Actor에 건 효과의 실패도 이 경로로 올라오므로, 여기서 격리하면 실패하지 않은 Actor가 격리된다.

## 대표 코드

`IPoolable.OnReturn()`은 상태를 바꾸기 전에 반납 거부 조건을 모두 검사한다.

```csharp
// Client/Assets/Script/Actor/ComBaseActor.cs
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

반납과 파괴가 공유하는 스폰 종료 경로는 catch 없이 `completed` 플래그와 finally로 `None`이나 `EndFaulted`를 정한다. 스폰 번호를 올리고 이전 상태(`previous`)를 저장하는 앞부분은 생략했다.

```csharp
// Client/Assets/Script/Actor/ComBaseActor.cs
private void EndSpawnInternal(ActorState ending)
{
    state = ending;
    bool completed = false;
    try
    {
        if (previous == ActorState.Active)
            RunDeactivationInternal(ending);
        ResetInputContextsInternal(inputContexts);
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

## 이력

- 2026-10-03 Actor와 Pool 경로의 try/catch를 지워, 개별 객체의 실패를 잡지 않고 전파하게 했다([`1341c564`](https://github.com/osy9611/ProjectT/commit/1341c564)).
- 2026-10-06 `BaseActor`를 `ComBaseActor`로 합치고 `Spawn()`을 도입했다. 씬 정지 직후 씬 Scope 풀을 정리하게 했다([`61799bd4`](https://github.com/osy9611/ProjectT/commit/61799bd4)).
- 2026-10-18 스킬·효과·Status 호출 중 반납을 `OnReturn`에서 상태를 바꾸기 전에 거부하게 했다([`bb13a090`](https://github.com/osy9611/ProjectT/commit/bb13a090)).
- 2026-10-18 `SpawnState`와 bool 상태를 `ActorState` 하나로 합치고, 격리를 `Faulted`와 `EndFaulted`로 나눴다([`54c14296`](https://github.com/osy9611/ProjectT/commit/54c14296)).
- 2026-10-20 틱과 `OnUpdate`의 실패를 격리하지 않는 계약을 `Update` 주석으로 고정했다([`9e402af6`](https://github.com/osy9611/ProjectT/commit/9e402af6)).

## 검증과 남은 과제

`Tools/LifecycleTests`의 `ActorSpawnTests`, `ActorReturnTests`, `ActorInputTests`, `ActorSkillTests`와 Unity 테스트 `P0FeatureSample`이 검증한다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

지금 사용처는 `SampleActor`와 `TurnUnit`뿐이고, 실제 게임 Actor 구현과 IL2CPP 기기 빌드 검증이 남아 있다. `[RequireComponent(typeof(ComPivotAgent))]`는 모든 Actor에 런타임에서 읽지 않는 컴포넌트를 강제한다. 호출 중 반납 거부 때문에 효과 틱 안에서 HP가 0이 되어도 바로 반납할 수 없다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
