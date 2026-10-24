# Skill System

스킬 시스템(`AbilitySystem`)은 Actor마다 `SkillAgent` 하나에 스킬, 효과, 태그를 붙이고 `Status`에 스탯을 두는 Unity 비의존 C# 코어다. 열기, 틱, 정리는 `ComBaseActor` 생명주기가 맡아 스폰이 끝나면 다음 스폰으로 아무것도 넘어가지 않는다.

세부 규칙은 [스킬 시스템 문서](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 GAS의 이름만 빌렸고 버프가 Actor 수명과 따로 움직였다

- 1차 구조는 리플렉션으로 등록한 파생 클래스를 전역 풀에서 대여했고, 등록 필터 결함으로 스킬이 등록되지 않았다.
- 버프마다 `UniTask.Delay`를 써서 Actor 수명과 연결되지 않았다.
- 버프 종류와 스턴 규칙이 코어 enum에 있어 종류를 늘리려면 코어를 고쳐야 했다.

## Actor마다 SkillAgent 하나가 스킬, 효과, 태그를 소유한다

| 구성 요소 | GAS 대응 | 책임 |
| --- | --- | --- |
| `SkillAgent` | AbilitySystemComponent | Actor당 하나인 공개 진입점. 스킬, 효과, 태그 부여 횟수, 이벤트를 가진다 |
| `SkillDefinition`, `BaseSkillAction` | Ability | 불변 스킬 정의와 소유자마다 만드는 실행 클래스 |
| `EffectDefinition`, `EffectBehavior` | GameplayEffect | 불변 효과 정의와 특수 동작 확장 훅 |
| `SkillTag`, `Status` | GameplayTag, AttributeSet | 이름으로 등록하는 태그와 스탯·자원 |
| `IAbilityOwner` | Owner | `ComBaseActor`가 구현하는 소유자 계약 |
| `SkillDefinitions` | 없음 | 테이블을 정의로 바꾸는 어댑터 |

![스킬 시스템 구조](images/skill-system-1.svg)

## 발동은 판정, Activate와 Commit, 취소 확인 순서로 진행하고 효과는 적용의 역순으로 제거한다

왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![스킬 발동 흐름](images/skill-system-2.svg)

![효과 적용과 제거 흐름](images/skill-system-3.svg)

- `Activate()` 안에서 끝난 스킬은 `OnSkillActivated` 뒤에 `OnSkillEnded`를 낸다.
- 같은 Id의 효과를 다시 적용하면 중첩 정책만 적용하고 같은 핸들을 돌려준다.

## 호출자는 OnInit에서 모듈을 붙이고 OnEnter에서 값을 다시 채운다

- 필요한 Actor만 `OnInit`에서 `AddSkillAgent()`, `AddStatus()`, `DefineResource`를 호출한다.
- 스폰 종료가 스킬, 효과, 태그, Status 값을 비우므로 `OnEnter`에서 `SetBase`, `SetResource`, `GiveSkill`로 다시 채운다.
- `ActivateSkill`은 막히면 조용히 무시되므로 발동 여부는 `OnSkillActivated`로, 재발동은 `OnSkillEnded`에서 한다.
- `ActionFactory`와 `BehaviorFactory`는 호출마다 새 인스턴스를 돌려줘야 한다.
- 스킬·효과 호출 중에는 Actor를 반납할 수 없다([Actor](https://github.com/osy9611/ProjectT/wiki/Actor) 페이지).

## 코어는 GAS형 모듈만 맡고 소유는 Actor에, 시간은 틱 하나에 둔다

- **목표는 GAS형 모듈화이고 타격 판정 같은 게임 콘텐츠는 범위 밖이다.** 게임마다 다른 피해 공식과 판정은 교체 지점(`DamageExecution`, 실행 클래스)만 둔다.
- **Actor마다 `SkillAgent`가 스킬과 효과를 직접 소유한다.** 효과가 Actor보다 오래 살지 않아 Actor 수명 밖의 정리가 필요 없다.
- **효과와 스킬은 정의 데이터와 팩토리로 늘린다.** 코어에 리플렉션이 없어 IL2CPP 스트리핑 위험이 없다.
- **시간은 deltaTime 틱 하나로 흐른다.** 턴제는 `AutoTickSkills`와 `TickSkills`로 구동 방식만 바꾼다.
- **코어는 asmdef 없이 Assembly-CSharp에 컴파일한다.** 엔진·테이블 비의존은 컴파일러가 아니라 리뷰로 지킨다.

## 발동 판정은 한 함수에서 취소까지 결정한다

`BaseSkillAction.TryActivateInternal()`은 발동 직후 취소된 발동을 이벤트 없이 `Idle`로 돌린다.

```csharp
internal bool TryActivateInternal()
{
    // ...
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

스킬 시연 영상은 다음과 같다.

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
