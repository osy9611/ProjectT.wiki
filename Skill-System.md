# Skill System

스킬 시스템(`AbilitySystem`)은 Actor 하나에 스킬 발동, 지속 효과, 태그, 스탯·자원을 붙이는 Unity 비의존 C# 코어다. Actor마다 `SkillAgent` 하나가 스킬, 효과, 태그를 소유하고, 열기, 틱, 취소, 정리는 `ComBaseActor` 생명주기가 부르므로 게임 코드는 스킬 등록, 발동, 효과 적용만 한다. 발동은 발동마다 이벤트 한 쌍을 내고, 효과는 적용의 역순으로 제거되며, 스폰이 끝나면 스킬, 효과, 태그, 스탯 값이 다음 스폰으로 넘어가지 않는다.

이 페이지는 스킬 시스템의 설계 이유와 스킬·효과를 쓰는 개발자가 알아야 할 계약을 요약한다. 상세 문서는 [스킬 시스템 문서](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md)다. 발동 조건과 종료 계약은 [스킬은 Idle일 때만 발동하고 발동마다 이벤트 한 쌍을 낸다](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#스킬은-idle일-때만-발동하고-발동마다-이벤트-한-쌍을-낸다)에, 효과의 처리 규칙은 [효과는 정해진 순서로 적용하고 역순으로 제거한다](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#효과는-정해진-순서로-적용하고-역순으로-제거한다)에 있다. 태그 규칙은 [태그는 부여 횟수를 세고 0과 1 사이를 넘을 때만 이벤트를 낸다](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#태그는-부여-횟수를-세고-0과-1-사이를-넘을-때만-이벤트를-낸다)에, 스탯 계산과 자원 규칙은 [Status는 스탯과 자원을 따로 저장한다](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#status는-스탯과-자원을-따로-저장한다)에, 테이블 변환은 [테이블 해석은 어댑터 한 곳에서 한다](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#테이블-해석은-어댑터-한-곳에서-한다)에 있다.

## 이전 구조는 Switch 분기와 전역 풀의 버프라 기능 추가와 수명 관리가 어려웠다

- Project J의 스킬·버프는 Switch 분기 기반이라 기능을 추가할 때마다 기존 분기를 고쳐야 했다.
- 1차 리팩토링에서 스킬·버프를 `BaseSkillAction`, `BaseBuff` 파생 클래스로 나누고 리플렉션으로 자동 등록했으며, 실행 인스턴스는 전역 풀에서 대여했다. GAS(Gameplay Ability System)의 용어와 발동 흐름만 가져왔고 Actor 단위 소유자, Base·Current 값과 수정자 집계, 데이터로 표현하는 효과가 없었다.
- 실제로 동작하지 않는 부분도 있었다. 등록 컨테이너의 `IsAbstract` 필터가 반대로 되어 스킬이 등록되지 않았고, `End()`를 호출하는 곳이 없어 스킬이 한 번만 발동했다.
- 버프마다 `UniTask.Delay`와 CTS를 써서 Actor 수명이나 수명 토큰과 연결되지 않았다.
- 버프 종류(`BuffKind`), 스탯(`StatType`), 스턴 규칙이 코어 enum과 코드에 들어 있어 종류를 늘리려면 코어를 고쳐야 했다.

## Actor마다 SkillAgent 하나가 스킬, 효과, 태그를 소유하고 Status가 스탯을 가진다

| 구성 요소 | GAS 대응 | 책임 |
| --- | --- | --- |
| `SkillAgent` | AbilitySystemComponent | Actor당 하나인 공개 진입점이다. 스킬 부여·발동·취소, 효과 적용·제거, 태그 부여 횟수, 이벤트, 등록 열림·닫힘, 호출 깊이를 가진다 |
| `SkillActionController` | 없음 | `SkillAgent`가 가지는 internal 클래스다. 부여된 스킬과 활성 스킬 목록, 틱마다의 갱신과 쿨다운, 태그·비활성화에 의한 취소를 맡는다 |
| `SkillDefinition`, `BaseSkillAction` | Ability | 불변 스킬 정의(쿨다운, 차단·취소 태그, 효과, 비용, `ActionFactory`)와 소유자마다 만드는 실행 클래스다 |
| `EffectDefinition`, `EffectBehavior` | GameplayEffect | 불변 효과 정의(지속·중첩 정책, 수정자, 부여 태그, 주기 피해, `BehaviorFactory`)와 데이터로 표현할 수 없는 동작의 확장 훅이다 |
| `EffectController` | 없음 | `SkillAgent`가 가지는 internal 클래스다. 활성 효과 목록, 시간 진행과 만료, 중첩, 수정자·태그·피해의 적용과 회수, `EffectHandle`을 맡는다 |
| `DamageExecution` | ExecutionCalculation | 교체할 수 있는 피해 공식이다. 기본 구현 `FlatDamageExecution`은 power를 그대로 돌려준다 |
| `SkillTag` | GameplayTag | 이름으로 등록해 정수 id로 비교하는 태그다 |
| `Status`, `StatId` | AttributeSet | 스탯 기본값·최종값, 수정자 집계, 상한이 있는 자원, 변경 이벤트를 가진다. `SkillAgent`가 없는 Actor도 가질 수 있다 |
| `IAbilityOwner` | Owner | `SkillAgent`, `Status`, `SpawnSerial`을 내주는 소유자 계약이다. `ComBaseActor`가 구현한다 |
| `SkillDefinitions` | 없음 | `Client/Assets/Script/SkillAdapter/`의 어댑터다. 테이블을 정의로 바꿔 캐시하고 게임 태그와 스탯을 등록한다 |

코어는 `Client/Assets/Script/AbilitySystem/`에 있고, 어댑터와 Actor는 정의 타입과 `IAbilityOwner`로만 코어와 만난다.

![Actor마다 SkillAgent 하나가 스킬, 효과, 태그를 소유하고 Status가 스탯을 가진다](images/skill-system-1.svg)

## 발동은 요청 검사, 판정, Activate와 Commit, 취소 확인 순서로 진행하고 효과는 적용의 역순으로 제거한다

아래 두 그림은 `SkillAgent`, `SkillActionController`, `BaseSkillAction`, `EffectController`의 호출 순서대로 그렸다. 첫 그림은 스킬 발동과 종료, 둘째 그림은 효과와 Status의 적용, 틱, 제거, 스폰 종료의 정리다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![발동은 요청 검사, 판정, Activate와 Commit, 취소 확인 순서로 진행하고 효과는 적용의 역순으로 제거한다 1](images/skill-system-2.svg)

효과는 다음 그림의 경로로 적용되고 제거된다.

![발동은 요청 검사, 판정, Activate와 Commit, 취소 확인 순서로 진행하고 효과는 적용의 역순으로 제거한다 2](images/skill-system-3.svg)

그림에 담지 않은 조건은 다음과 같다.

- 발동의 요청 검사는 등록 열림, 스킬 등록, `Idle` 상태, `BlockedTags` 미보유를 확인한다. `CanActivate()`의 기본 구현은 쿨다운이 끝났고 비용 자원이 모두 충분한지 본다. `Commit()`은 쿨다운을 시작하고 비용을 차감한다.
- `Activate()` 안에서 `End()`·`Cancel()`한 스킬은 종료 이벤트를 미뤘다가 `OnSkillActivated` 뒤에 `OnSkillEnded`를 낸다. 그동안과 `OnEnd` 실행 중에는 상태가 `Ending`이라 같은 스킬을 다시 발동할 수 없다.
- 활성 스킬은 그 스킬의 `CancelledByTags` 중 하나를 새로 얻거나, `CancelSkill`, Actor 비활성화, 스폰 종료의 정리로도 `Cancelled`로 끝난다.
- `Activate()`나 `Commit()`이 예외를 던지면 상태를 되돌리는 catch가 없어 그 스킬은 반납 전까지 `Activating`으로 남는다.
- 효과의 요청 검사는 등록이 열렸는지와 같은 Id가 이미 적용 중인지 확인한다. 같은 Id의 효과를 다시 적용하면 Status 확인부터 등록까지 건너뛰고 처음 정의의 중첩 정책(`Refresh`, `Ignore`, `Stack`)만 적용해 같은 핸들을 돌려준다. `Instant`는 등록하지 않으므로 Id가 0인 핸들을 돌려주고 제거 단계가 없다.
- 제거는 만료, `RemoveEffect`, 스폰 종료의 정리가 모두 같은 제거 단계를 지나고 사유는 각각 `Expired`, `Removed`, `Released`다. 한 틱에 만료가 확정된 효과는 모두 목록에서 뗀 뒤 제거 콜백을 부른다. 만료 제거 콜백이 실패하면 남은 만료 효과는 다음 정리가 `Released`로 한 번 제거한다.
- 스폰 종료의 `SkillAgent` 정리는 등록을 닫고, 효과를 `Released`로 제거하고, 활성 스킬을 취소한 뒤 태그 횟수를 이벤트 없이 비운다. 이어서 `Status` 정리가 값과 수정자를 이벤트 없이 비운다.
- 효과 틱과 활성 스킬 `OnUpdate`는 Actor가 `Active`일 때만 돈다. 비활성 Actor의 효과 시간은 멈춘다.

주기 횟수, 중첩, 시간 정밀도, 틱 순서의 세부는 [효과는 정해진 순서로 적용하고 역순으로 제거한다](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#효과는-정해진-순서로-적용하고-역순으로-제거한다)를, 정리 순서와 반납 거부는 [Actor는 OnInit에서 모듈을 붙이고 스폰 종료에서 정리한다](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#actor는-oninit에서-모듈을-붙이고-스폰-종료에서-정리한다)와 [스킬과 효과는 호출 깊이를 세어 반납을 막는다](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#스킬과-효과는-호출-깊이를-세어-반납을-막는다)를 따른다.

## 호출자는 OnInit에서 모듈을 붙이고 OnEnter에서 스킬과 값을 채운 뒤 등록, 발동, 효과 적용만 한다

- 필요한 Actor만 `OnInit`에서 `AddSkillAgent()`, `AddStatus()`를 호출한다. 같은 모듈을 두 번 추가하면 예외다. 자원 정의(`DefineResource`)는 스폰 종료 뒤에도 남으므로 `OnInit`에서 한 번 호출한다.
- 스폰 종료는 등록된 스킬, 효과, 태그와 Status 값을 비운다. 스폰마다 `OnEnter`에서 `SetBase`로 상한 스탯을 먼저, `SetResource`를 나중에 채우고 `GiveSkill`로 스킬을 다시 부여한다.
- 등록은 `Spawn()`이 `OnEnter` 전에 열고 스폰 종료의 `SkillAgent` 정리가 시작할 때 닫는다. 닫힌 동안 `GiveSkill`·`ApplyEffect`는 `InvalidOperationException`을 던지고 `ActivateSkill`은 무시된다.
- `ActivateSkill`은 등록되지 않았거나, `Idle`이 아니거나, `BlockedTags`를 가졌거나, `CanActivate()`가 false면 조용히 무시된다. 발동 여부는 `OnSkillActivated`로 확인한다.
- 발동·종료 이벤트는 이벤트를 낸 발동마다 한 쌍이고, 종료는 항상 발동 뒤에 나간다. 같은 스킬의 재발동과 연계는 `OnSkillEnded` 핸들러에서 한다. 종료 사유는 `Completed`(`End()`)와 `Cancelled`(`Cancel()`, 태그·비활성화·정리 취소) 두 값이다.
- 실행 클래스는 `Activate()`를 구현하고, 필요하면 `CanActivate()`, `Commit()`, `OnUpdate(float)`, `OnEnd(SkillEndReason)`를 재정의한다. `End()`와 `Cancel()`은 재정의할 수 없다.
- `ActionFactory`는 `GiveSkill`마다, `BehaviorFactory`는 적용마다 새 인스턴스를 돌려줘야 한다. 이미 등록된 실행 인스턴스를 돌려주면 `GiveSkill`이 예외를 던진다.
- 효과의 대상은 실행 클래스가 정해 `ApplyEffects(target)`로 건다. 자신에게 걸 때는 `Owner.SkillAgent`를 넘긴다. `ApplyEffect`의 `source`는 피해 공식에 넘길 시전자이고, 시전자가 없거나 적용 시점에 이미 사라졌으면 호출자가 null을 넘긴다.
- 이벤트 구독은 `Enable`에서 하고 `Disable`에서 해제한다. 스폰 종료의 정리는 태그 해제와 Status 초기화의 이벤트를 내지 않는다. Status 이벤트 핸들러는 인자 대신 `Get`·`GetResource`로 현재 값을 읽는다.
- 스킬·효과 호출과 Status 이벤트 중에는 Actor를 반납할 수 없다. 반납 거부 조건과 반납할 자리는 [Actor](https://github.com/osy9611/ProjectT/wiki/Actor) 페이지에 있다.
- 스킬·효과 콜백의 실패는 그 콜백을 부른 Actor 생명주기 단계의 실패가 된다. `OnEnter`의 `GiveSkill`·`ApplyEffect` 실패는 진입 실패(`EnterFailed`), 비활성화의 스킬 취소 실패는 `Faulted`, 스폰 종료의 `OnRemove`·`OnEnd` 실패는 `EndFaulted`이고, 효과 틱과 활성 스킬 `OnUpdate`의 실패는 Actor를 격리하지 않는다.
- 턴제처럼 프레임 시간과 다른 단위가 필요하면 `AutoTickSkills`를 false로 재정의하고 `TickSkills(float)`로 직접 진행한다. `TurnUnit`은 턴이 끝날 때 `TickSkills(1f)`를 호출한다.

태그 부여 횟수와 이벤트, 스탯 공식과 자원 제한은 상세 문서의 [태그](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#태그는-부여-횟수를-세고-0과-1-사이를-넘을-때만-이벤트를-낸다)와 [Status](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#status는-스탯과-자원을-따로-저장한다) 절을, 실패별 결과는 [스킬과 효과의 실패는 Actor 생명주기 단계의 실패가 된다](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#스킬과-효과의-실패는-actor-생명주기-단계의-실패가-된다)를 따른다.

## 코어는 GAS형 모듈만 맡고 소유는 Actor에, 시간은 틱 하나에, 테이블 해석은 어댑터 한 곳에 둔다

- **목표는 GAS형 모듈화이고 게임 콘텐츠는 범위 밖이다.** 코어는 스킬, 효과, 태그, 스탯의 규칙만 가진다. 타격 판정, 대상 탐색, 피아 구분, 사망 처리, 데미지 공식은 게임마다 다르므로 코어에 두지 않고 교체 지점(`DamageExecution`, `BaseSkillAction` 파생, `EffectBehavior` 파생)만 둔다. 스턴도 코어 규칙이 아니라 어댑터가 정한 태그 데이터다.
- **Actor마다 `SkillAgent` 하나가 스킬과 효과를 직접 소유한다.** 효과가 Actor보다 오래 살지 않으므로 전역 풀의 버프가 겪던 수명 토큰과 씬 전환 문제가 함께 사라졌다. 버린 대안은 전역 풀에서 실행 인스턴스를 대여하는 1차 구조다.
- **스탯은 `SkillAgent`가 아닌 `Status`에 둔다.** 스킬을 쓰지 않는 Actor도 스탯을 가질 수 있다. 정리는 `SkillAgent`, `Status`, 파생 `OnRelease` 순서로 해서, 효과가 건 수정자를 Status를 비우기 전에 제거한다.
- **효과와 스킬은 정의 데이터와 팩토리로 늘린다.** 효과 대부분은 클래스 없이 정의로 표현하고, 실행 클래스가 필요하면 정의의 `ActionFactory`, `BehaviorFactory`로 만든다. 태그와 스탯은 이름 등록으로 늘리므로 새 종류를 추가할 때 코어를 고치지 않는다. 버린 대안은 리플렉션 자동 등록이다. 네임스페이스·어셈블리에 묶인 탐색과 IL2CPP 스트리핑 우려가 있었다.
- **시간은 버프마다 `UniTask.Delay`를 쓰지 않고 deltaTime 틱 하나로 흐른다.** 시간 계산은 `EffectController.AdvanceInternal` 한 함수에 모아, 구동 방식만 `AutoTickSkills`와 `TickSkills`로 바꿀 수 있게 했다.
- **테이블 해석은 `SkillDefinitions` 한 곳에서 한다.** 코어는 정의 타입만 보므로 테이블 열이 바뀌어도 이 파일만 고친다. 테이블에 없는 id는 코어에서 위치 없는 null 참조로 터지지 않게 이 경계에서 `KeyNotFoundException`으로 드러낸다.
- **호출 중 반납을 거부하고, 발동 단계 사이에 반납 여부를 다시 확인하지 않는다.** `SkillAgent`와 `Status`가 호출 깊이를 세고 `IPoolable.OnReturn`이 호출 중 반납을 막는다. 정리를 시작할 때 등록을 닫아, 정리 콜백에서 등록한 것이 다음 스폰으로 넘어가지 않게 한다. 버린 대안은 단계마다 반납 횟수를 비교하던 방식(`IsReleasedSinceInternal`, `ReleaseCount`)이다.
- **시전자 생존은 `SpawnSerial` 비교로 판별한다.** 효과는 적용 시점의 시전자 스폰 번호를 기억하고, 값이 바뀌면(반납, 재스폰, 파괴) 피해 공식의 source를 null로 넘긴다. 강한 참조는 반납·재스폰된 Actor를 같은 시전자로 보므로 버렸다.
- **발동 실패를 되돌리지 않는다.** 개별 호출 경로에 롤백 catch를 두지 않는다는 규칙에 따라 `Activate()`·`Commit()`의 예외는 그대로 전파하고, 남은 상태는 반납의 스폰 종료가 비운다. 부분 상태를 검증 순서로 막을 수 있는 곳(효과 적용 전 Status·피해 자원 확인)은 그렇게 했다.
- **종료 사유는 `Completed`, `Cancelled` 두 값이다.** 정리 중 취소도 `Cancelled`다. 정리와 게임 중 취소를 구분할 실행 클래스가 없어 `Released`는 추가하지 않았다.
- **코어는 asmdef 없이 Assembly-CSharp에 컴파일한다.** 코어를 asmdef로 나눴다가 지웠다. 코어가 `UnityEngine`, `Global`, `DesignTable`, `ComBaseActor`를 참조하지 않는 것은 컴파일러가 아니라 리뷰로 지키고, 게임 코드가 코어의 internal API를 호출할 수 있다는 한계가 남는다.

AbilityTask, EffectSpec, 계층형 태그, 면역, 시전자별 중첩처럼 보류한 항목과 그 이유는 상세 문서의 [한계와 보류 항목](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md#한계와-보류-항목)에 있다.

## SkillTests와 ActorSkillTests가 발동 판정과 효과 적용·제거를 검사한다

이 동작을 확인하는 콘솔 테스트와 Unity 테스트, 실행 방법은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 발동 판정, 효과 제거, 스폰 종료 정리는 각각 한 함수에 있다

`SkillActionController.ActivateSkill()`은 요청 검사를 마친 뒤 발동 판정을 부르고, 활성 목록에 넣은 다음 이벤트를 낸다.

```csharp
public void ActivateSkill(int skillID)
{
    if(actions.TryGetValue(skillID,out var skillAction))
    {
        if (skillAction.State != SkillActionState.Idle)
            return;

        SkillDefinition definition = skillAction.Spec.Definition;
        if (agent.HasAnyTagInternal(definition.BlockedTags))
            return;

        if (!skillAction.TryActivateInternal())
            return;

        if (skillAction.IsActive && !activeActions.Contains(skillAction))
            activeActions.Add(skillAction);

        // 발동 알림 핸들러가 얻은 취소 태그로 이 스킬이 취소되도록 활성 목록에 넣은 뒤 알린다.
        skillAction.CompleteActivationInternal();
    }
}
```

`BaseSkillAction.TryActivateInternal()`은 `CanActivate()` 전에 비활성화 횟수를 기록하고, 발동 직후 취소된 발동은 이벤트 없이 `Idle`로 돌린다.

```csharp
internal bool TryActivateInternal()
{
    // CanActivate의 부작용으로 비활성화되는 경우도 잡도록 판정 전에 기록한다.
    int deactivations = agent.DeactivationCount;
    if (!CanActivate())
        return false;

    State = SkillActionState.Activating;
    Activate(); //실제 발동(애니메이션 판정 등)
    Commit();   //쿨타임 적용, 자원 차감 등

    // 발동 중인 스킬은 태그 획득·비활성화 취소에서 빠지므로, 이미 가졌거나 Activate 중에 얻은 취소 태그와 Activate 중 비활성화는 여기서 처리한다.
    // 이렇게 취소된 스킬은 발동하지 않은 것으로 보고 발동·종료 이벤트를 모두 내지 않는다.
    if (State == SkillActionState.Activating && (deactivations != agent.DeactivationCount || agent.HasAnyTagInternal(Spec.Definition.CancelledByTags)))
    {
        Cancel();
        State = SkillActionState.Idle;
        return false;
    }

    return true;
}
```

`EffectController.EndInternal()`은 만료, `RemoveEffect`, 정리가 함께 지나는 제거 경로이고, 적용의 역순으로 되돌린다.

```csharp
// 적용의 역순으로 동작 콜백, 태그, 수정자 순서로 되돌린 뒤 알린다.
private void EndInternal(ActiveEffect active, EffectRemoveReason reason)
{
    active.Behavior?.OnRemove(reason);
    RevertInternal(active);
    agent.NotifyEffectRemovedInternal(active.Handle, active.Definition, reason);
}
```

`SkillAgent.ReleaseInternal()`은 스폰 종료에서 등록을 먼저 닫은 뒤 효과, 스킬, 태그를 비운다.

```csharp
internal void ReleaseInternal()
{
    if (IsInCall)
        throw new InvalidOperationException("[SkillAgent] Cannot release during a skill or effect call.");

    using var scope = EnterCallInternal();
    // 정리 콜백(OnRemove, Cancel)에서 등록하면 다음 스폰으로 넘어가거나 조용히 버려지므로 정리 전에 닫는다.
    isOpen = false;
    effectController.ReleaseAll();
    actionController.ReleaseAll();
    // 실패한 적용이 남긴 태그도 다음 스폰으로 넘기지 않는다. 구독자는 Disable에서 이미 해제했으므로 알리지 않는다.
    tagCounts.Clear();
}
```

`SampleActor`는 `OnEnter()`에서 반납 때 비워진 Status 값과 스킬을 스폰마다 다시 채운다.

```csharp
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
