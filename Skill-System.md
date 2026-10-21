# Skill System

스킬 시스템(`AbilitySystem`)은 GAS(Gameplay Ability System)를 기준으로 구성한 순수 C# 코어다. Actor마다 `SkillAgent` 하나가 스킬, 효과, 태그, 스탯을 소유하고, `SkillAdapter`가 테이블 데이터를 정의 타입으로 바꾼다.

<table>
  <tr>
    <td align="center">
      <strong>Skill1</strong><br>
      <img src="https://github.com/user-attachments/assets/330c01f1-3c6e-4f9d-a9dd-407f4de5fe27" width="100%" alt="Skill1 GIF">
    </td>
    <td align="center">
      <strong>Skill2</strong><br>
      <img src="https://github.com/user-attachments/assets/c20c3c32-73c2-46ed-aa15-b789701f6737" width="100%" alt="Skill2 GIF">
    </td>
  </tr>
</table>

## Project J에서 무엇이 문제였나

- Project J의 스킬·버프는 Switch 분기 기반이라 기능을 추가할 때마다 기존 분기를 고쳐야 했다.
- 1차 리팩토링에서 파생 클래스로 나눴지만 GAS의 용어와 발동 흐름만 가져왔다. Actor 단위 소유자, Base·Current 값과 수정자 집계, 데이터로 표현하는 효과가 없었다.
- 결함도 있었다. 등록 필터가 반대로 되어 스킬이 등록되지 않았고, `End()`를 호출하는 곳이 없어 스킬이 한 번만 발동했으며, 버프마다 `UniTask.Delay`를 써서 Actor 수명과 연결되지 않았다.

## 구조

![스킬 시스템 구조](images/structure.svg)

| 구성 요소 | GAS 대응 | 책임 |
| --- | --- | --- |
| `SkillAgent` | ASC | Actor당 하나. 공개 진입점, 태그 카운트, 이벤트 |
| `SkillDefinition`, `BaseSkillAction` | Ability | 스킬 정의(쿨다운, 비용, 효과, 실행 클래스 팩토리)와 실행 클래스 |
| `EffectDefinition`, `EffectBehavior` | GameplayEffect | 효과 정의(지속·중첩 정책, 수정자, 태그)와 확장 훅 |
| `DamageExecution` | ExecutionCalculation | 교체할 수 있는 피해 계산 |
| `SkillTag` | GameplayTag | 이름으로 등록하는 태그 |
| `Status`, `StatId` | AttributeSet | 스탯과 자원, 수정자 |
| `IAbilityOwner` | Owner | `SkillAgent`, `Status`, `SpawnSerial`을 내주는 소유자 계약. `ComBaseActor`가 구현한다 |
| `SkillDefinitions` | 없음 | `Client/Assets/Script/SkillAdapter/`에서 테이블을 정의로 바꾼다. 코어의 테이블 의존은 이 한 곳에 모은다 |

코어는 `Client/Assets/Script/AbilitySystem/`에 있다. 타격 판정, 대상 탐색, 피아 구분, 사망 처리, 데미지 공식은 범위 밖이고, 교체 지점(`DamageExecution`, `BaseSkillAction` 파생)만 둔다.

## 핵심 계약

![스킬 발동 흐름](images/skill_activation.svg)

| 계약 | 내용 |
| --- | --- |
| 발동 | 발동·종료 이벤트는 한 발동에 한 쌍이다. 발동 직후 `CancelledByTags`를 가졌거나 발동 중 비활성화되면 두 이벤트를 모두 내지 않는다. 쿨다운과 비용은 이미 소모된다 |
| 효과 | 지속 정책은 `Instant`, `Duration`, `Infinite`이고 중첩 정책은 `Refresh`, `Ignore`, `Stack`이다. 만료, `RemoveEffect`, 정리 모두 같은 제거 경로를 지난다 |
| 스탯 | Override가 있으면 가장 최근 Override 값, 없으면 `max(Base + ΣAdd, 0) × max(1 + Σ(Mul − 1), 0)`이다. 자원은 상한 스탯 사이로 제한한다 |
| Actor 연동 | `ComBaseActor`가 열기, 틱, 비활성화 취소, 정리를 생명주기에서 호출한다. 게임 코드는 등록, 발동, 효과 적용만 한다 |
| 반납 | 스킬·효과 호출과 Status 이벤트 중에는 Actor를 반납할 수 없다. 반납 중 효과의 `OnRemove`나 스킬의 `OnEnd`가 실패하면 Actor는 `EndFaulted`가 된다 |

효과 처리 규칙, 태그, Status, 어댑터의 정본은 [ability-system.md](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md)다. 반납 거부와 격리 상태는 [Actor](https://github.com/osy9611/ProjectT/wiki/Actor) 페이지에 있다.

## 설계 결정

- **Actor마다 `SkillAgent` 하나가 스킬과 효과를 직접 소유한다.** 효과가 Actor보다 오래 살지 않으므로, 전역 풀의 버프가 겪던 수명 토큰과 씬 전환 문제가 함께 사라졌다. 버린 대안은 전역 풀에서 실행 인스턴스를 대여하는 1차 구조다.
- **효과는 대부분 클래스 없이 정의 데이터로 표현한다.** 실행 클래스가 필요하면 정의의 `ActionFactory`, `BehaviorFactory`로 만든다. 버린 대안은 리플렉션 자동 등록이다. 네임스페이스·어셈블리에 묶인 탐색과 IL2CPP 스트리핑 우려가 있었다.
- **시간은 버프마다 `UniTask.Delay`를 쓰지 않고 deltaTime 틱 하나로 흐른다.** 턴제 Actor는 `AutoTickSkills`를 false로 재정의하고 `TickSkills`를 직접 호출한다.
- **호출 중 반납을 거부하고, 발동 단계 사이에 반납 여부를 다시 확인하지 않는다.** 버린 대안은 반납 횟수 비교(`IsReleasedSinceInternal`, `ReleaseCount`)다.
- **정리는 `SkillAgent`, `Status`, 파생 `OnRelease` 순서다.** 버프가 건 수정자를 파생 클래스보다 먼저 회수한다. 정리 전에 등록을 닫아, 정리 콜백에서 등록한 것이 다음 스폰으로 넘어가지 않게 한다.
- **코어는 asmdef 없이 Assembly-CSharp에 컴파일한다.** 코어를 asmdef로 나눴다가 지웠다. 코어가 `UnityEngine`, `Global`, `DesignTable`을 참조하지 않는 것은 리뷰로 지킨다.

## 대표 코드

발동 판정은 `CanActivate()` 전에 비활성화 횟수를 기록하고, 발동 직후 취소된 발동은 이벤트를 내지 않는다.

```csharp
// Client/Assets/Script/AbilitySystem/Skill/Action/BaseSkillAction.cs
internal bool TryActivateInternal()
{
    // CanActivate의 부작용으로 비활성화되는 경우도 잡도록 판정 전에 기록한다.
    int deactivations = agent.DeactivationCount;
    if (!CanActivate())
        return false;

    State = SkillActionState.Activating;
    Activate();
    Commit();

    if (State == SkillActionState.Activating && (deactivations != agent.DeactivationCount || agent.HasAnyTagInternal(Spec.Definition.CancelledByTags)))
    {
        Cancel();
        State = SkillActionState.Idle;
        return false;
    }

    return true;
}
```

Actor 쪽에서는 모듈을 `OnInit`에서 한 번 만들고, 반납 때 비워지는 값과 스킬을 `OnEnter`에서 다시 채운다.

```csharp
// Client/Assets/Script/Sample/SampleActor.cs
protected override void OnInit()
{
    // ...
    AddSkillAgent();
    AddStatus().DefineResource(SkillDefinitions.HpStat, SkillDefinitions.MaxHpStat);
}

protected override void OnEnter()
{
    // ...
    Status.SetBase(SkillDefinitions.MaxHpStat, BaseHp);
    Status.SetBase(SkillDefinitions.AtkStat, BaseAtk);
    Status.SetResource(SkillDefinitions.HpStat, BaseHp);
    SkillAgent.GiveSkill(SkillDefinitions.GetSkill(SkillId));
}
```

## 이력

- 2026-10-10 1차 구조의 결함을 고치고 `SkillAgent`를 `ComBaseActor` 생명주기에 opt-in으로 연결했다. 테이블 의존을 변환 클래스 한 곳으로 모았다([`e6af0172`](https://github.com/osy9611/ProjectT/commit/e6af0172)).
- 2026-10-11 `Status`, 버프를 일반화한 효과, `SkillTag`, `StatId`, 정의 기반 API를 도입하고 코어의 리플렉션을 지웠다([`381e279b`](https://github.com/osy9611/ProjectT/commit/381e279b)).
- 2026-10-11 `IAbilityOwner`와 스폰 번호로 시전자를 판정하게 하고, 코어를 `AbilitySystem` 폴더로 옮기고, 턴제 샘플을 추가했다([`ca39853d`](https://github.com/osy9611/ProjectT/commit/ca39853d)).
- 2026-10-18 반납 횟수 비교를 지우고 호출 중 반납을 거부하게 바꿨다([`69bb58e5`](https://github.com/osy9611/ProjectT/commit/69bb58e5)).
- 2026-10-20 `OnRemove`가 실패하면 회수와 `OnEffectRemoved` 없이 예외를 전파하는 계약을 주석과 테스트로 고정했다([`d531f015`](https://github.com/osy9611/ProjectT/commit/d531f015)).

## 검증과 남은 과제

`Tools/SkillTests`, `Tools/LifecycleTests`의 `ActorSkillTests`, Unity 테스트 `P0FeatureSample`과 `TurnBattleSample`이 검증한다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

`AddSkillAgent`와 `AddStatus`를 쓰는 곳은 아직 `SampleActor`와 `TurnUnit`뿐이고, `Action_*` 실행 클래스는 바로 `End()`를 호출하는 자리표시자다. 태그, 비용, 중첩, 도트 피해량을 담을 테이블 열과 IL2CPP 기기 빌드 검증도 남아 있다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
