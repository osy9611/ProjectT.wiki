# Actor

Actor는 MonoBehaviour 하나(`ComBaseActor`)이고, 풀에서 대여한 뒤 `Spawn()`으로 스폰을 시작하고 반납이나 파괴로 스폰을 끝낸다. 생명주기 단계가 실패하면 첫 예외를 그대로 전파하고 Actor를 격리 상태로 바꿔 파괴할 때까지 다시 쓰지 않는다.

세부 규칙은 [Actor 생명주기 문서](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 로직과 몸체가 나뉘어 수명과 소유자를 따로 맞춰야 했다

- Actor 하나에 로직 객체(`BaseActor`)와 몸체 컴포넌트(`ComBaseActor`) 두 클래스가 필요했다.
- 두 객체의 수명이 따로 움직여 훅마다 소유자를 다시 검사했다.
- 씬 정지와 씬 Scope 해제 사이에 씬 Scope 풀의 Actor가 입력과 Update를 계속 받았다.

## ComBaseActor 하나가 상태, 입력 등록, 모듈 정리 순서를 가진다

| 구성 요소 | 책임 |
| --- | --- |
| `ComBaseActor` | 생명주기와 상태(`ActorState`), 입력 컨텍스트 목록, 풀 콜백, 기반 모듈 정리 순서 |
| `InputContext` | 파생 Actor가 등록하고, Actor가 `Active`인 동안만 입력을 받는다 |
| `SkillAgent`, `Status` | 필요한 파생 Actor만 `OnInit`에서 붙이고, 정리는 기반 클래스가 부른다 |
| `PoolManager` | 대여, 반납, 파괴의 진입점. 씬 정지 직후 씬 Scope 풀을 정리한다 |

## 스폰은 검사, 초기화 보정, 진입, 활성화 순서로 진행하고 스폰 종료는 반납과 파괴가 맡는다

왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![스폰 흐름](images/actor-1.svg)

![스폰 종료 흐름](images/actor-2.svg)

- 초기화가 끝나지 않은 Actor가 비활성 계층에 있으면 `Spawn()`은 훅을 부르지 않고 거부한다.
- 씬이 정지하면 그 씬 Scope 풀의 Actor는 반납된 뒤 파괴된다.

## Actor 구현은 훅만 재정의하고 Spawn과 반납으로 스폰을 시작하고 끝낸다

- 파생 클래스는 `OnInit`, `OnEnter`, `Enable`, `Disable`, `OnRelease` 같은 빈 훅을 재정의하고, `Awake`를 재정의하면 `base.Awake()`를 호출한다.
- 스폰은 `Global.Pool.Get(...)`, 설정 함수, `Spawn()` 순서로 호출하고, 스폰 종료는 `Global.Pool.Return(obj)`이나 파괴로만 한다.
- `OnEnter`에서 채운 스폰 단위 상태는 `OnRelease`에서 비운다.
- 재사용할 입력 컨텍스트는 `OnInit`에서 만들어 `RegisterInputContext`로 등록하고, Actor끼리 공유하지 않는다.
- 격리된 Actor는 `Spawn()`과 반납을 거부하므로 `Global.Pool.Destroy(obj)`나 풀 정리로 파괴한다.

## 하나로 합친 Actor는 Spawn 한 진입점으로 시작하고 실패하면 정리를 멈추고 격리한다

- **로직 객체와 컴포넌트를 나누지 않는다.** 분리 구조의 이점 가운데 실제로 쓰인 것은 대여마다 새 상태 하나였고, 이는 `OnEnter`와 `OnRelease`의 계약으로 대신했다.
- **스폰 진입은 공개 `Spawn()` 하나다.** 첫 대여 때는 `OnGet`이 `Awake`보다 먼저 와서, 생명주기만으로는 스포너가 데이터를 넣은 뒤에 진입한다고 보장할 수 없다.
- **스폰 종료는 반납과 파괴 두 경로로 고정한다.** 진입점이 늘면 정리 순서를 맞출 곳도 늘어난다.
- **실패한 Actor는 정리를 이어 가지 않고 격리한다.** 단계마다 try/finally를 겹치면 앞 단계가 실패한 상태로 뒤 훅이 실행되고 첫 예외가 가려진다.
- **호출 중 반납은 반납 진입점에서 거부한다.** 진행 중인 처리가 반납된 객체나 다음 스폰에 상태를 남기기 때문이다.

## 스폰 종료는 completed 플래그 하나로 격리 여부를 정한다

`ComBaseActor.EndSpawnInternal()`은 반납과 파괴가 함께 지나는 스폰 종료 경로이고, catch 없이 finally에서 `None`이나 `EndFaulted`를 정한다.

```csharp
private void EndSpawnInternal(ActorState ending)
{
    // ...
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
