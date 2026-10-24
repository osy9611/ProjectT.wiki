# Pool System

`PoolManager`는 `ResourceScope`와 원본 프리팹마다 풀을 둔다. Scope가 해제되면 그 풀을 원본 리소스보다 먼저 정리한다. 반납에 실패한 객체는 대여 중으로 남아 상위 정리가 찾는다.

세부 규칙은 [구조 문서의 Pool](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#pool)과 [Actor 생명주기 문서의 씬 Scope 풀은 씬 정지 직후 정리된다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#씬-scope-풀은-씬-정지-직후-정리된다)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 풀을 이름으로 찾고 수명과 연결하지 않았다

- Project J의 `Pool<T>`는 `List`로 객체를 관리해 반납 확인이 객체 수에 비례했다.
- 원본 이름(`original.name`)이 키라 이름이 같은 원본을 구분하지 못했고, 풀이 씬·리소스 수명과 무관했다.
- 대여 목록에서 먼저 뺀 뒤 `OnReturn`을 호출해, 콜백이 실패하면 객체가 어느 목록에도 없었다.

## 풀은 Scope와 원본 프리팹마다 하나다

| 구성 요소 | 책임 |
| --- | --- |
| `PoolManager` | 공개 진입점. Scope마다 원본별 풀을 둔다 |
| `GameObjectPool` | 원본 하나의 인스턴스를 비활성 Root 아래에 만든다 |
| `PooledObject` | 소유 풀을 기억하고 자식의 `IPoolable` 콜백을 호출한다 |
| `Pool<T>` | 쉬는 객체와 대여 중인 객체 목록을 관리한다 |
| `IPoolable` | `OnGet`, `OnReturn` 콜백. `ComBaseActor`가 구현한다 |

## 대여는 Scope를 확인한 뒤 활성화하고, 반납은 콜백 성공 뒤 목록을 옮긴다

왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![대여와 반납 흐름](images/pool-system-1.svg)

- `ResourceScope.Dispose`는 토큰을 먼저 취소해, 풀이 인스턴스를 파괴한 뒤에 원본 소유를 뗀다.

## 호출자는 수명에 맞는 Scope로 대여하고 Global.Pool로 반납한다

- 씬을 넘어 남을 객체는 `Global.Pool.Get`·`GetAsync`에 `AppScope`를 넘기고, null을 넘기면 현재 씬 Scope에 묶인다.
- `Return`은 풀 객체가 아니거나 소유 풀이 정리됐으면 `false`이고, 이미 반납한 객체면 예외를 던진다.
- 반납 콜백의 예외는 호출자에게 그대로 전파되며, Actor는 호출이 끝난 뒤에 반납한다.
- 풀 객체는 `Global.Pool.Destroy`로 없앤다.

## 실패를 되돌리지 않고 상태를 바꾸는 순서로 부분 상태를 막는다

- **개별 대여와 반납에는 catch를 두지 않는다.** 콜백 성공 뒤에 목록을 바꾸면 실패한 객체를 `Clear`나 씬 종료가 찾기 때문이다.
- **풀 키는 Scope와 원본 참조다.** 같은 이름의 원본을 구분하고 Scope별로 정리하기 위해서다.
- **`scope`를 필수 인자로 받는다.** null의 뜻이 매니저마다 달랐던 문제를 없앴다.
- **`ClearScope`는 풀 해제 전에 Scope를 닫는다.** 씬 Scope는 언로드 뒤에 해제되므로, 그 사이 새 풀이 생기지 않게 한다.
- **연쇄 반납은 지원하지 않는다.** 같은 풀 변경을 막는 가드는 원래 있던 안전장치라서 유지했다.

## 반납은 콜백이 성공한 뒤에만 목록을 옮긴다

`Pool<T>.ReturnInternal()`이 그 순서를 지킨다.

```csharp
private void ReturnInternal(T item)
{
    if (!activeObjects.Contains(item))
    {
        if (collectionChecks)
            throw new InvalidOperationException("Object is not borrowed from this pool.");
        return;
    }

    // OnReturn이 실패한 객체도 Clear·Dispose가 정리하도록 성공한 뒤에만 비활성 목록으로 옮긴다.
    (item as IPoolable)?.OnReturn();
    activeObjects.Remove(item);
    inactiveObjects.Push(item);
}
```
