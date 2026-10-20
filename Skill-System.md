# SkillSystem

<aside>

Project J의 Switch 기반 스킬·버프를 파생 클래스 구조로 바꾼 1차 리팩토링 뒤, GAS(Gameplay Ability System) 기준으로 다시 구성했다.
현재는 Actor 하나당 `SkillAgent` 하나가 스킬·효과·태그·스탯을 소유하는 순수 C# 코어(`AbilitySystem`)와, 테이블을 정의로 바꾸는 `SkillAdapter`로 나뉜다.

</aside>


<table>
  <tr>
    <td align="center">
      <strong>Skill1</strong><br>
      <img src="https://github.com/user-attachments/assets/330c01f1-3c6e-4f9d-a9dd-407f4de5fe27" width="100%" alt="Skill1 GIF">
    </td>
    <td align="center">
      <strong>Skill2</strong><br>
      <img src="https://github.com/user-attachments/assets/c20c3c32-73c2-46ed-aa15-b789701f6737" width="100%" alt="Skill2 GIF">
  </tr>
</table>

### 개요

| 항목 | 내용 |
| --- | --- |
| 진입점 | Actor당 `SkillAgent` 하나. `ComBaseActor`가 생성·열기·틱·취소·정리를 생명주기에서 호출하므로 게임 코드는 등록·발동·효과 적용만 한다 |
| 기능 | 스킬(발동·쿨다운·비용·취소), 효과(Instant·Duration·Infinite, 주기 피해, 중첩), 태그(차단·취소·상태), 스탯·자원(수정자, 상한 자원) |
| 데이터 | 코어는 정의 타입(`SkillDefinition`, `EffectDefinition`)만 안다. 테이블 의존은 `SkillAdapter/SkillDefinitions.cs` 한 곳 |
| 어셈블리 | asmdef 없이 Assembly-CSharp에 컴파일. 코어의 Unity·`Global`·테이블 비의존은 리뷰로 유지 |
| 범위 밖 | 타격 판정, 대상 탐색, 피아 구분, 사망 처리, 데미지 공식. 교체 지점(`DamageExecution`, `BaseSkillAction` 파생)만 둔다 |

### 기존 문제

**1차 리팩토링 (Project J 대비)**

Project J의 SkillSystem은 Switch 기반이라 기능을 추가할 때마다 기존 코드를 고쳐야 했다. 1차 리팩토링에서 스킬·버프 로직을 `BaseSkillAction`, `BaseBuff` 파생 클래스로 분리하고 컨트롤러가 등록부터 해제까지 관리하게 했다.

| 항목 | Project J | 1차 리팩토링 | 현재 |
| --- | --- | --- | --- |
| 유지보수 | 기능 추가 시 Switch 분기 수정 | 파생 클래스 자동 등록(리플렉션) | 정의의 `ActionFactory`/`BehaviorFactory`. 효과 대부분은 클래스 없이 데이터로 표현 |
| 메모리 | 매번 객체 생성 | 전역 풀에서 실행 인스턴스 대여 | `SkillAgent`가 직접 소유. 버프마다 `UniTask.Delay` 대신 deltaTime 틱 하나 |
| 의존성 | 모듈 경계 불명확 | `SkillAgent` 아래 Action/Buff 컨트롤러 분리 | 코어 ← 어댑터 단방향. 코어는 `IAbilityOwner`만 안다 |

**1차 구조의 한계**

GAS의 용어와 발동 흐름(`TryActivate → CanActivate → Activate → Commit`)만 가져왔고, GAS가 효율을 얻는 세 요소가 없었다.
1. Actor 단위 소유자(ASC): 능력·효과·상태·스탯의 수명을 Actor에 묶는 구조
2. Attribute: Base/Current 값과 Modifier 집계
3. 데이터 주도 Effect: 효과를 클래스가 아닌 정의 데이터로 표현

결함 때문에 실제로 동작하지 않는 부분도 있었다.
- 등록 컨테이너의 `IsAbstract` 필터가 반대로 되어 있어 스킬이 등록되지 않았다.
- `End()`를 호출하는 곳이 없어 스킬이 1회만 발동했다.
- 버프마다 `UniTask.Delay`와 CTS를 써서 Actor 수명·종료 토큰과 연결되지 않았다.
- 버프 종류(`BuffKind`)와 스탯(`StatType`), 스턴 규칙이 코어 enum·코드에 하드코딩되어 종류를 추가하려면 코어를 고쳐야 했다.

### 현재 구조

```text
Client/Assets/Script/
├─ AbilitySystem/              코어 (순수 C#, asmdef 없음)
│  ├─ Skill/
│  │  ├─ SkillAgent.cs         공개 진입점, 태그 카운트, 이벤트
│  │  ├─ SkillDefinition.cs    스킬 정의 + SkillCost
│  │  ├─ EffectDefinition.cs   효과 정의, 지속·중첩 정책, EffectModifier
│  │  ├─ SkillTag.cs           이름 등록형 태그
│  │  ├─ IAbilityOwner.cs      소유자 계약 (SkillAgent, Status, SpawnSerial)
│  │  ├─ DamageExecution.cs    교체 가능한 피해 계산
│  │  ├─ Action/               BaseSkillAction(+SkillSpec), SkillActionController
│  │  └─ Effect/               EffectBehavior, EffectController(+EffectHandle)
│  └─ Stat/                    Status, StatId, NameRegistry
├─ SkillAdapter/               테이블 → 정의 변환, Action_Normal/Melee/Range
└─ Actor/ComBaseActor.cs       IAbilityOwner 구현, 생명주기 연동
```

![스킬 시스템 구조](images/structure.svg)

| GAS | ProjectT |
| --- | --- |
| ASC | `SkillAgent` |
| Ability | `SkillDefinition` / `BaseSkillAction` |
| GameplayEffect | `EffectDefinition` + `EffectBehavior` |
| ExecutionCalculation | `DamageExecution` |
| GameplayTag | `SkillTag` |
| AttributeSet | `Status` + `StatId` |
| Owner | `IAbilityOwner` |

### 핵심 계약·흐름

**스킬 발동**

![스킬 발동 흐름](images/skill_activation.svg)

- 발동·종료 알림은 한 발동에 한 쌍이고 종료는 항상 발동 뒤에 나간다. 같은 스킬의 재발동·연계는 `OnSkillEnded`에서 한다.
- `SkillEndReason`은 `Completed`(`End()`)와 `Cancelled`(`Cancel()`, 태그·정리 취소 포함) 두 값이다.
- 발동 직후 `CancelledByTags`를 가졌거나 발동 중 비활성화되면 `Cancel()`하고 발동·종료 이벤트를 모두 내지 않는다. 비활성화는 `CanActivate()` 전에 기록한 `DeactivationCount`와 비교해 판정한다. 쿨다운과 비용은 이미 소모된다.

**호출 중 반납 거부**

스킬·효과 호출이나 Status 알림 중에는 Actor를 반납할 수 없다. 콜백에서 반납되면 진행 중인 순회가 정리된 상태나 다음 스폰의 상태를 다루기 때문이다. 반납은 호출이 끝난 뒤(틱 뒤의 `OnUpdate`, 호출 반환 뒤) 한다.

- `SkillAgent`는 `ActivateSkill`, `CancelSkill`, `ApplyEffect`, `RemoveEffect`, 틱, 비활성화 취소, 정리, 스킬의 `End`·`Cancel`·`ApplyEffects`를 호출 깊이(`callDepth`)로 센다. `Status`는 스탯·자원 알림 동안 센다.
- 호출 중(`IsInCall`) `SkillAgent.ReleaseInternal()`과 `Status.ReleaseInternal()`은 `InvalidOperationException`을 던진다.
- `IPoolable.OnReturn`도 스폰 전환 중(`Entering`, `Ending`, `Destroying`), 비활성화 중(`Deactivating`), 스킬·효과·Status 호출 중, 실패 상태(`Faulted`, `EndFaulted`)이면 예외를 던진다.
- 그래서 발동 단계 사이에 반납 여부를 다시 확인하지 않는다. 이전의 반납 횟수 비교(`IsReleasedSinceInternal`, `ReleaseCount`)는 삭제했다.

**효과**

![효과 생명주기](images/effect_lifecycle.svg)

| 항목 | 동작 |
| --- | --- |
| 지속 정책 | `Instant`: 1회 실행, 등록 안 함 · `Duration`: 기간 후 만료 · `Infinite`: 제거 전까지 유지 |
| 주기 | 적용 시점(0초)부터 실행, 실행 횟수 = ⌊Duration / Period + 1e-4⌋. Refresh 시 주기 위상 유지 |
| 수정자·태그 | 적용 중 스탯 수정자와 태그 부여. 제거 시 효과 단위로 회수. 태그 겹침은 카운트로 유지 |
| 중첩 | `Refresh`(지속 재시작) · `Ignore` · `Stack`(상한까지 수정자·피해 누적) |
| 적용 실패 | Status·피해 자원은 아무것도 바꾸기 전에 확인한다. `OnApply`가 실패하면 효과는 등록되지 않고, 이미 건 수정자·태그는 반납 정리가 비운다 |
| 제거 | 만료·`RemoveEffect(handle)`·정리가 모두 하나의 제거 경로를 거친다. 목록에서 떼기 → `OnRemove(reason)` → 태그 회수 → 수정자 제거 → `OnEffectRemoved`. 사유 `Expired`/`Removed`/`Released` |
| `OnRemove` 실패 | 태그·수정자 회수와 `OnEffectRemoved` 없이 예외가 전파된다. 효과는 이미 목록에서 떨어졌고, 남은 태그·수정자는 반납 정리가 비운다 |
| 시전자 | 적용 시점의 `SpawnSerial`을 기록. 시전자가 반납·재스폰·파괴되면 피해 계산의 source는 null |

**스탯**: Override가 있으면 그 값, 없으면 `max(Base + ΣAdd, 0) × max(1 + Σ(Mul − 1), 0)`. 자원(예: Hp ↔ MaxHp)은 상한 스탯 사이로 제한된다.

**Actor 연동**

![ComBaseActor 생명주기 연동](images/actor_lifecycle.svg)

| `ComBaseActor` 시점 | 호출 |
| --- | --- |
| `OnInit` | `AddSkillAgent()`, `AddStatus()` (필요한 Actor만) |
| `Spawn` → `OnEnter` 전 | `OpenInternal`. `OnEnter`에서 `GiveSkill`·`ApplyEffect` 가능 |
| `Update` | `Active`이고 `AutoTickSkills`가 true면 `TickInternal(Time.deltaTime)`: 효과 → 스킬 `OnUpdate`·쿨다운. 그 뒤에도 `Active`면 파생 `OnUpdate` |
| `TickSkills(float)` | `Active`일 때만 `TickInternal`. `AutoTickSkills => false`인 Actor의 수동 경로로, `TurnUnit`은 턴이 끝날 때 `TickSkills(1f)`를 호출한다 |
| 비활성화 | `CancelActiveSkillsInternal`. 파생 `Disable`보다 먼저 |
| 반납·파괴 | `SkillAgent.ReleaseInternal` → `Status.ReleaseInternal` → 파생 `OnRelease` |

- 정리할 때는 등록을 먼저 닫는다. 정리 콜백에서 등록하면 다음 스폰으로 넘어가기 때문이다.

**실패 상태**

`ComBaseActor`는 생명주기 단계가 실패하면 롤백하지 않고 상태(`ActorState`)를 격리한 뒤 파괴로 정리한다.

| 상태 | 원인 | 처리 |
| --- | --- | --- |
| `EnterFailed` | `OnEnter` 실패 | 활성화하지 않는다. 반납·파괴가 정리한다 |
| `Faulted` | 비활성화 중 실패. 스킬 취소 실패 포함 | 반납·스폰·재활성화를 거부하고, 파괴가 스폰을 끝낸다 |
| `EndFaulted` | 스폰 종료(반납 정리) 중 실패. `OnRemove`·`OnEnd` 실패 포함 | 반납·스폰을 거부한다. 파괴에서 다시 정리하지 않는다 |

틱과 `OnUpdate`의 실패는 Actor를 격리하지 않고 `Active`로 둔다. 다른 Actor에 건 효과의 실패도 이 경로로 올라오므로, 여기서 격리하면 실패하지 않은 Actor가 격리된다. 남은 태그와 수정자는 반납·파괴 정리가 비우고, 보고는 Unity 실행 경계가 한다.

### 주요 코드

발동 판정. `CanActivate()` 전에 비활성화 횟수를 기록하고, 발동 직후 취소된 발동은 이벤트를 내지 않는다. 호출 중 반납을 거부하므로 단계 사이에 반납을 확인하지 않는다.

```csharp
// Client/Assets/Script/AbilitySystem/Skill/Action/BaseSkillAction.cs
internal bool TryActivateInternal()
{
    // CanActivate의 부작용으로 비활성화되는 경우도 잡도록 판정 전에 기록한다.
    int deactivations = agent.DeactivationCount;
    if (!CanActivate())
        return false;

    State = SkillActionState.Activating;
    Activate(); //실제 발동(애니메이션 판정 등)
    Commit();   //쿨타임 적용, 자원 차감 등

    // ...
    if (State == SkillActionState.Activating && (deactivations != agent.DeactivationCount || agent.HasAnyTagInternal(Spec.Definition.CancelledByTags)))
    {
        Cancel();
        State = SkillActionState.Idle;
        return false;
    }

    return true;
}
```

호출 중 반납 거부. 공개 API와 틱은 `EnterCallInternal()`로 호출 깊이를 올린다.

```csharp
// Client/Assets/Script/AbilitySystem/Skill/SkillAgent.cs
internal void ReleaseInternal()
{
    if (IsInCall)
        throw new InvalidOperationException("[SkillAgent] Cannot release during a skill or effect call.");

    using var scope = EnterCallInternal();
    // 정리 콜백(OnRemove, Cancel)에서 등록하면 다음 스폰으로 넘어가거나 조용히 버려지므로 정리 전에 닫는다.
    isOpen = false;
    effectController.ReleaseAll();
    actionController.ReleaseAll();
    // ...
    tagCounts.Clear();
}
```

테이블 의존을 모은 어댑터. 없는 id는 코어에서 위치 없는 NRE가 되지 않도록 이 경계에서 예외로 드러낸다.

```csharp
// Client/Assets/Script/SkillAdapter/SkillDefinitions.cs
public static SkillDefinition GetSkill(int id)
{
    DataMgr table = GetTableInternal();
    if (skills.TryGetValue(id, out var definition))
        return definition;

    skillInfo info = table.SkillInfos.Get(id);
    // 테이블에 없는 id는 데이터 오류이므로 코어에서 위치 없는 null 참조로 터지지 않게 이 경계에서 드러낸다.
    if (info == null)
        throw new KeyNotFoundException($"[SkillDefinitions] Skill {id} is not in the table");

    // skill_buffId가 -1이면 효과가 없다. 테이블에 비용 열이 없어 비용은 없다.
    IReadOnlyList<EffectDefinition> skillEffects = info.skill_buffId < 0 ? Array.Empty<EffectDefinition>() : new[] { GetEffect(info.skill_buffId) };
    definition = new SkillDefinition(info.skill_Id, info.skill_coolTime, ToActionFactoryInternal((DesignEnum.SkillType)info.skill_type), stunTags, stunTags, CooldownReductionStat, skillEffects, Array.Empty<SkillCost>());
    skills.Add(id, definition);
    return definition;
}
```

Actor 쪽 사용. 모듈은 `OnInit`에서 한 번 만들고, 반납 때 비워지는 값과 스킬은 `OnEnter`에서 다시 채운다.

```csharp
// Client/Assets/Script/Sample/SampleActor.cs
protected override void OnInit()
{
    // ...
    AddSkillAgent();
    AddStatus().DefineResource(SkillDefinitions.HpStat, SkillDefinitions.MaxHpStat);
    // ...
}

protected override void OnEnter()
{
    // ...
    // 반납 때 Status 값과 등록된 스킬이 비워지므로 스폰마다 다시 채운다.
    Status.SetBase(SkillDefinitions.MaxHpStat, BaseHp);
    Status.SetBase(SkillDefinitions.AtkStat, BaseAtk);
    Status.SetResource(SkillDefinitions.HpStat, BaseHp);
    SkillAgent.GiveSkill(SkillDefinitions.GetSkill(SkillId));
    // ...
}
```

### 리팩토링 기록

| 단계 | 내용 | SkillTests (당시값) |
| --- | --- | --- |
| P0 | 등록 필터, 지연 초기화, `End()` 호출, 순회 중 제거, 중복 대여 결함 수정 | 11 |
| P1 | `ComBaseActor` 생명주기에 `SkillAgent`를 opt-in으로 연결. 버프 시간을 deltaTime 하나로 통일, 해제 경로 단일화 | 24 |
| P1b | `SkillDefinition`/`BuffDefinition` 분리, 테이블 의존을 변환 클래스 한 곳으로 | 29 |
| P2a·P2b | `Status`(Base + Add/Multiply/Override), 스탯 버프, 0 하한, 시간 double 누적 | 37 · 49 |
| P3·P4a | 제거 사유, Refresh, Stun, 쿨다운 감소, HP·`DamageExecution`·도트 | 66 · 82 |
| M1 | `SkillAdapter/`로 경계 분리, 정의 기반 API | 86 |
| M2 | Buff → Effect 일반화(지속 정책, 핸들, 중첩 정책, 이벤트, 팩토리) | 107 |
| M3 | `ActorState` → `SkillTag`, `BlockedTags`, `CancelledByTags` | 125 |
| M4 | `StatType` → `StatId`, HP를 일반 자원(`DefineResource`)으로 | 143 |
| M5 | 스킬의 Effects·Costs·ActionFactory, 이벤트, 캡슐화. 코어의 리플렉션 제거 | 166 |
| M6 | `IAbilityOwner`, 스폰 번호로 시전자 판정, `OnEnd` 확장 지점 | 170 |
| 리뷰 | 반납 판정을 `IsReleasedSinceInternal`로 통일, `OnEnd`/`OnSkillEnded`를 bool에서 `SkillEndReason`으로 | 170 |
| 10-18 | 호출 중 반납 거부(`callDepth`·`IsInCall`). `IsReleasedSinceInternal`·`ReleaseCount` 삭제 | - |
| 10-18 | `ComBaseActor` 상태를 `ActorState` enum 하나로 통합(`EnterFailed`, `Faulted`, `EndFaulted`). M3의 `ActorState`와 다른 타입 | - |
| 10-20 | `OnRemove` 실패 시 회수·`OnEffectRemoved` 없이 전파하는 계약을 주석과 테스트 단언으로 고정 | - |
| 10-20 | 틱·`OnUpdate` 실패를 격리하지 않는 계약을 `ComBaseActor.Update` 주석으로 고정 | 151 (10-21) |

커밋: [`e6af017`](https://github.com/osy9611/ProjectT/commit/e6af0172159d7ab697b06c000703ecfd24a2c451)(P0~P1b), [`381e279`](https://github.com/osy9611/ProjectT/commit/381e279be2de98bfb8cc7a6545920e0aebd414ae)(P2~M5), [`ca39853`](https://github.com/osy9611/ProjectT/commit/ca39853debda5afff42dc53eef542b277730a56a)(M6, 리뷰 반영, `AbilitySystem` 폴더 이동, 턴제 샘플), [`f9decf6`](https://github.com/osy9611/ProjectT/commit/f9decf64ef6dba7b58d6af13633fead3a6e50264)(SampleActor에 Skill·Status 연결), [`69bb58e`](https://github.com/osy9611/ProjectT/commit/69bb58e5e7d10cd2659cd53fa7c823a3d8421fa1)(호출 중 반납 거부), [`54c1429`](https://github.com/osy9611/ProjectT/commit/54c142964cfe4f8158817e6077725fd2cb20ed0d)(ActorState), [`d531f01`](https://github.com/osy9611/ProjectT/commit/d531f015124784355fd6de90c0e33637bdace52b)(OnRemove 실패 계약), [`9e402af`](https://github.com/osy9611/ProjectT/commit/9e402af6c8f4467c33ffbb8637abf79aa1274dfa)(틱 실패 비격리)

- **실행 클래스 등록: 리플렉션 → 팩토리**. 네임스페이스·어셈블리에 묶인 탐색을 없애고 IL2CPP 스트리핑 우려도 해소했다.
- **버프 소유: 전역 풀 → `SkillAgent` 직접 소유**. 효과가 Actor보다 오래 살지 않으므로 종료 토큰·씬 전환 문제가 함께 사라졌다.
- **정리 순서**: `SkillAgent` 정리 → `Status` 정리 → 파생 `OnRelease`. 버프가 건 수정자·상태를 파생 클래스보다 먼저 회수해 이중 반환을 막는다.
- **만료 후 재적용**: 만료가 확정된 효과를 다시 걸면 갱신하지 않고 항상 새로 등록한다.
- **asmdef**: M6에서 코어를 asmdef로 분리했다가 2026-10-11에 제거했다. 현재 `Client/Assets` 아래 asmdef가 없고 코어 파일은 `Assembly-CSharp.csproj`에 포함된다. 코어 파일에 `UnityEngine`·`Global`·`DesignTable` 참조가 없는 것은 리뷰로 유지한다.
- **기각·보류**: 공급자 인터페이스(두 번째 데이터 소스가 생기면 추가), `SkillEndReason.Released`(구분이 필요한 실행 클래스가 없음), 알림 큐(당시 구독자가 샘플 2곳뿐).

### 검증

전체 테스트 구성과 실행 방법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

| 테스트 | 결과 (2026-10-21) |
| --- | --- |
| `Tools/SkillTests` (코어 + 어댑터) | 151/151 |
| `Tools/LifecycleTests` (`ComBaseActor` 연동, 스킬 연동은 `ActorSkillTests.cs`) | ALL PASSED |
| Unity Test Runner `TurnBattleSample` (`TurnUnit` 수동 틱 경로) | pass=61 |
| Unity Test Runner `P0FeatureSample` (`SampleActor` 발동, 쿨다운, 버프, 스턴, 재스폰) | pass=103 |

### 남은 과제

전체 목록은 [Open-Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다. 스킬 시스템 항목은 다음과 같다.

- 실제 게임 Actor 연결. `AddSkillAgent`/`AddStatus` 사용처가 `SampleActor`와 `TurnUnit`뿐이고, 기본 스탯 변환 코드가 없다
- `Action_*` 실행 클래스 구현(현재 즉시 `End()`)
- 테이블 열 추가: 태그, 비용, 중첩, 도트 피해량
- 미구현: AbilityTask, EffectSpec, 계층형 태그, 면역, 사망 처리
- IL2CPP 기기 빌드 미검증
