작성중
# SkillSystem

<aside>

기존 Project J의 SkillSystem은 Switch 기반의 구조로 인해, 기능 추가 시 유지보수가 어렵고, 구조 확장에 제약이 있었다.
이에 따라 각 스킬/버프 로직을 `BaseAction`, `BaseBuff` 기반의 파생 구조로 분리하고, 등록부터 실행, 해제까지의 전 과정을 컨트롤러에서 일괄 관리하는 구조로 리펙토링을 진행했다.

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

### **구조 리팩토링의 핵심 이유**

| 항목 | 문제점 | 개선 방향 |
| --- | --- | --- |
| 유지보수 | 기능 추가 시 기존 코드 수정 필요 | 자동 등록 구조 도입 (OCP 만족) |
| 최적화 | 매번 객체 생성으로 인한 GC 부담 | 풀링 기반 구조로 메모리 효율화 |
| 의존성 | 모듈 간 경계가 불명확 | Controller 분리 + 단일 책임 구조 적용 |

### 리펙토링 설계 구조

```csharp
[ SkillAgent ]
 ├── SkillActionController
 │     ├── BaseSkillAction (파생: Normal, Melee, Range)
 │     └── SkillSpec (쿨타임 등 상태 관리)
 └── BuffController
       ├── BuffContainer (자동 등록 + 풀링)
       └── BaseBuff (파생: AddATK, LowDEF, Dot 등)
```

### 실행 흐름 예시

1. 플레이어가 Q 키 입력 → `SkillAgent.OnSkill(skillId)`
2. → `SkillActionController.Register(skillId)`
3. → `SkillSpec` 확인 후 쿨타임 OK
4. → `BaseSkillAction.TryActivate()` 실행
5. → 히트 시 `BuffController.Register(buffId)`
6. → `BaseBuff.OnApply()` → `UniTask.Delay()` → `OnExpire()` 자동 제거

### 핵심 코드

- 스킬 등록
    
    ```csharp
    // 1. 스킬 등록 및 Spec 생성
    public void RegisterSkill(int skillID)
    {
        skillInfo info = Global.Table.SkillInfos.Get(skillID);
        SkillSpec spec = new SkillSpec(); 
        spec.Init(info);
    
        // 2. 자동 등록된 SkillAction 인스턴스 풀에서 획득
        BaseSkillAction action = SkillActionContainer.Get(info.skill_type);
        action.Init(owner, spec);
    
        // 3. 등록
        actions.Add(skillID, action);
    }
    ```
    
- 버프 등록
    
    ```csharp
    public void Register(int buffId)
    {
        buffInfo info = Global.Table.BuffInfos.Get(buffId);
        BaseBuff buff = BuffContainer.Get(info.buff_type);
        buff.Init(actor, info);
        buff.OnApply();
    
        CancellationTokenSource tokenSource = new();
        UniTask task = HandlerBuffHandlerExpiration(buff, tokenSource.Token);
        buffTaskHandlers.Add(buffId, new BuffTaskHandler(buff, tokenSource, task));
    }
    ```