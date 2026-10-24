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

아래 두 그림은 `SkillAgent`, `SkillActionController`, `BaseSkillAction`, `EffectController`의 호출 순서대로 그렸다. 첫 그림은 스킬 발동과 종료, 둘째 그림은 효과와 Status의 적용, 틱, 제거, 스폰 종료의 정리다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다. 각 상자 아래 줄의 꼬리표는 검증 절 표의 꼬리표 열과 같고, 그 단계나 분기를 검사하는 시나리오를 가리킨다.

![발동은 요청 검사, 판정, Activate와 Commit, 취소 확인 순서로 진행하고 효과는 적용의 역순으로 제거한다 1](images/skill-system-2.svg)

효과는 다음 그림의 경로로 적용되고 제거된다.

![발동은 요청 검사, 판정, Activate와 Commit, 취소 확인 순서로 진행하고 효과는 적용의 역순으로 제거한다 2](images/skill-system-3.svg)

그림에 담지 않은 조건은 다음과 같다.

- 발동의 요청 검사는 등록 열림, 스킬 등록, `Idle` 상태, `BlockedTags` 미보유를 확인한다. `CanActivate()`의 기본 구현은 쿨다운이 끝났고 비용 자원이 모두 충분한지 본다. `Commit()`은 쿨다운을 시작하고 비용을 차감한다.
- `Activate()` 안에서 `End()`·`Cancel()`한 스킬은 종료 이벤트를 미뤘다가 `OnSkillActivated` 뒤에 `OnSkillEnded`를 낸다. 그동안과 `OnEnd` 실행 중에는 상태가 `Ending`이라 같은 스킬을 다시 발동할 수 없다.
- 활성 스킬은 그 스킬의 `CancelledByTags` 중 하나를 새로 얻거나, `CancelSkill`, Actor 비활성화, 스폰 종료의 정리로도 `Cancelled`로 끝난다.
- `Activate()`나 `Commit()`이 예외를 던지면 상태를 되돌리는 catch가 없어 그 스킬은 반납 전까지 `Activating`으로 남는다.
- 효과의 요청 검사는 등록이 열렸는지와 같은 Id가 이미 적용 중인지 확인한다. 같은 Id의 효과를 다시 적용하면 Status 확인부터 등록까지 건너뛰고 처음 정의의 중첩 정책(`Refresh`, `Ignore`, `Stack`)만 적용해 같은 핸들을 돌려준다. `Instant`는 등록하지 않으므로 Id가 0인 핸들을 돌려주고 제거 단계가 없다.
- 제거는 만료, `RemoveEffect`, 스폰 종료의 정리가 모두 같은 제거 단계를 지나고 사유는 각각 `Expired`, `Removed`, `Released`다. 한 틱에 만료가 확정된 효과는 모두 목록에서 뗀 뒤 제거 콜백을 부른다. 만료 제거 콜백이 실패하면 남은 만료 효과는 다음 정리가 `Released`로 한 번 제거한다(`expire-fail`).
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

콘솔 테스트 `SkillTests`는 제품의 `AbilitySystem` 전체와 `SkillAdapter`를 그대로 컴파일하고 테이블, `Global`, `ComBaseActor`를 스텁으로 바꿔 실행한다. `LifecycleTests`의 `ActorSkillTests`는 제품의 `ComBaseActor`, `PoolManager`와 스킬 시스템을 함께 컴파일해 Actor 생명주기 연동을 검사한다. 이름 앞의 `actor skill:`은 출력에 붙는 접두어다. 주요 시나리오는 다음과 같다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `closed` | `[M5 리뷰] 정리 중 효과 제거 콜백의 발동은 무시되고 비용·이벤트 없이 정리가 끝난다` | 등록이 닫힌 정리 중의 발동은 비용과 이벤트 없이 무시된다 |
| `block-tag` | `[M3 능력] 스킬은 자기 BlockedTags로만 막히고 태그 없는 스킬은 스턴 중에도 발동한다` | 스킬은 자기 `BlockedTags`로만 막힌다 |
| `blocked` | `[M5 이벤트] 막힌 발동(차단 태그·쿨다운·비용·이미 활성)은 알리지 않는다` | 차단 태그, 쿨다운, 비용 부족, 이미 활성인 발동은 이벤트를 내지 않는다 |
| `cost` | `[M5 비용] 자원이 부족하면 발동·쿨다운·이벤트·차감이 없다` | 자원이 부족하면 발동, 쿨다운, 이벤트, 차감이 모두 없다 |
| `commit` | `[M5 비용] 비용은 Activate 뒤 Commit에서 차감되고 자원이 비용과 같아도 발동한다` | 비용은 `Activate` 뒤 `Commit`에서 차감된다 |
| `cooldown-rate` | `[P3 D-7] 쿨다운 감소율을 적용하고 1 이상은 0, Status 없는 Actor는 기본값이다` | `Commit`의 쿨다운이 감소율을 반영하고 1 이상은 0이 된다 |
| `activate-throw` | 테스트 없음 | `Activate()`·`Commit()` 예외 뒤 스킬이 `Activating`으로 남는다 |
| `cancel-after` | `[M5 이벤트] 발동 직후 취소 태그로 취소되면 발동·종료 모두 알리지 않는다` | 발동 직후 취소 태그로 취소된 발동은 쿨다운만 남기고 이벤트를 내지 않는다 |
| `deactivate-during` | `[M5 리뷰] Activate 중 비활성화되면 발동 중인 스킬도 이벤트 없이 취소된다(첫 발동·목록에 남은 이전 항목)` | `Activate` 중 비활성화된 발동은 이벤트 없이 취소된다 |
| `events` | `[M5 이벤트] 발동은 Activate·Commit 뒤에, 종료는 End에서 Completed로 알린다` | 발동 이벤트는 `Activate`·`Commit` 뒤에, 종료 이벤트는 `End()`에서 `Completed`로 나간다 |
| `end-in-activate` | `[M5 이벤트] Activate 중 끝난 스킬은 발동 알림 뒤에 종료를 알린다(즉시형·Activate 중 취소)` | `Activate` 중 끝난 스킬의 종료 이벤트는 발동 이벤트 뒤에 나간다 |
| `tag-in-handler` | `[M5 이벤트] 발동 알림에서 얻은 취소 태그는 그 스킬을 취소한다` | 발동 이벤트 핸들러가 얻은 취소 태그가 그 스킬을 취소한다 |
| `cancel-once` | `[M5 이벤트] 태그·직접 취소·비활성화·정리 취소는 Cancelled로 한 번만 알린다` | 모든 취소 경로가 `Cancelled`로 한 번만 종료 이벤트를 낸다 |
| `reactivate` | `[M5 리뷰] Activate 중 끝난 스킬을 발동 알림에서 다시 발동하면 무시되고 발동·종료가 한 쌍이며 종료 알림에서는 다시 발동된다` | 재발동은 `OnSkillEnded`에서만 되고 발동·종료가 한 쌍으로 남는다 |
| `on-end` | `[M6 리뷰] OnEnd 중 같은 스킬의 재발동은 무시되어 발동·종료 순서가 유지된다` | `OnEnd` 중 재발동은 무시된다 |
| `agent-reject` | `[반납 거부] 스킬·효과 호출 중(발동 조건, Activate, 발동 알림, 효과 적용·실행·제거, 갱신, 취소, 다른 대상 적용) Agent 정리는 예외이고 호출이 끝난 뒤에는 정리된다` | 호출 중 `SkillAgent.ReleaseInternal()`은 예외이고 호출이 끝나면 정리된다 |
| `call-reject` | `actor skill: returning from a skill, effect or status callback is rejected, keeps the spawn and a return after the call releases once` | 스킬·효과·Status 콜백 안의 반납은 거부되고, 호출 뒤 반납은 한 번 정리한다 |
| `closed-apply` | `[P1] 닫힌 SkillAgent는 GiveSkill/ApplyEffect를 거부한다` | 등록이 닫힌 `SkillAgent`는 `GiveSkill`과 `ApplyEffect`를 거부한다 |
| `reapply` | `[M2 이벤트] Refresh·Ignore·Stack 재적용은 같은 핸들을 돌려주고 이벤트를 내지 않는다` | 같은 Id 재적용은 같은 핸들을 돌려주고 이벤트를 내지 않는다 |
| `no-status` | `[P2b] Status 없는 Actor에 수정자 효과를 적용하면 예외이고 등록되지 않는다` | Status 없는 Actor에 수정자 효과를 적용하면 예외이고 등록되지 않는다 |
| `no-resource` | `[M4 피해] 대상에 피해 자원이 정의되지 않았으면 아무것도 바꾸기 전에 예외다` | 피해 자원이 없으면 아무것도 바꾸기 전에 예외다 |
| `behavior` | `[M2 동작] 팩토리는 적용마다 새 동작을 만들고 훅은 내장 효과 적용 뒤·되돌리기 전에 사유와 함께 호출된다` | `EffectBehavior`는 적용마다 새로 만들어지고 훅이 내장 처리 앞뒤 정해진 자리에서 불린다 |
| `apply-fail` | `[정책] OnApply 실패는 전파되고 효과는 등록되지 않는다` | `OnApply` 실패는 전파되고 효과는 등록되지 않는다 |
| `instant` | `[M2 Instant] 피해와 실행을 한 번만 하고 등록·핸들·이벤트·제거 콜백이 없다` | `Instant`는 한 번 실행하고 등록, 핸들, 이벤트, 제거 콜백이 없다 |
| `period` | `[P1 시간] 주기 효과는 0부터 period마다 ticks회 실행 후 만료된다` | 주기 효과는 경과 0부터 주기마다 정해진 횟수만큼 실행한 뒤 만료된다 |
| `catch-up` | `[P1 시간] 큰 deltaTime은 ticks 한도 안에서 한 번에 따라잡는다` | 밀린 실행은 한 틱에 몰아서 하되 횟수 한도를 넘지 않는다 |
| `expire-order` | `[M2 만료 A] 같은 Tick의 만료는 목록 순서와 관계없이 같고 제거 콜백의 재적용은 새 적용이다` | 같은 틱의 만료 결과는 목록 순서와 관계없고, 제거 콜백의 재적용은 새로 적용된다 |
| `remove` | `[M2 핸들] RemoveEffect는 Removed로 제거하고 수정자·태그를 되돌린다` | `RemoveEffect`는 `Removed`로 제거하고 수정자와 태그를 되돌린다 |
| `tag-overlap` | `[P3 태그] 겹친 스턴은 마지막 스턴이 끝날 때 해제되고 이벤트는 0과 1 사이 전환에서만 발생한다` | 겹친 효과의 태그는 마지막 효과가 끝날 때 해제된다 |
| `expire-fail` | `[M2 만료 A] 만료 제거 콜백이 실패하면 남은 만료 효과는 정리에서 Released로 한 번 제거된다` | 만료 제거 콜백 실패는 회수와 제거 이벤트 없이 전파되고, 남은 효과는 정리가 한 번 제거한다 |
| `release-order` | `[계약] ReleaseInternal은 효과를 스킬보다 먼저 정리한다` | `SkillAgent` 정리는 효과를 스킬보다 먼저 제거한다 |
| `module-order` | `actor skill: a stat effect raises the stat, pool return removes its modifier in the agent release before the status is cleared and a respawn starts clean` | 반납은 `Status`를 비우기 전에 `SkillAgent` 정리에서 수정자를 제거한다 |
| `release-fail` | `actor skill: effect remove failure during return propagates unchanged, skips the status release and the release hook and dispose destroys without releasing` | 반납 중 `OnRemove` 실패는 그대로 전파되고 Status 정리와 `OnRelease`를 건너뛰며, 풀 정리는 다시 정리하지 않고 파괴한다 |
| `respawn` | `actor skill: pool return removes every effect once before the release hook and a respawn starts with an empty agent` | 반납이 모든 효과를 한 번 제거하고 재스폰은 빈 `SkillAgent`로 시작한다 |
| `source` | `[M6 출처] 적용 뒤 시전자의 스폰 번호가 바뀌면(반납·재스폰·파괴) 주기 피해의 source는 null이고 피해는 계속된다` | 시전자의 스폰 번호가 바뀌면 피해 공식의 source는 null이고 피해는 계속된다 |

Unity에서는 `ProjectTSamplePlayModeTests.P0FeatureSample`의 `skill` 검사 그룹이 `SampleActor`의 스폰 스탯, 발동과 쿨다운, 버프, 스턴 차단·만료, 재스폰을 확인하고, `TurnBattleSample`이 `TurnUnit`의 수동 틱 경로를 확인한다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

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
