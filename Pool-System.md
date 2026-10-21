# Pool System

GameObject 풀을 `ResourceScope` 단위로 관리하는 풀 시스템이다. `PoolManager`(`Global.Pool`)가 Scope마다 원본 프리팹별 풀을 두고, Scope가 해제되면 그 Scope의 풀을 함께 정리한다.

## Project J에서 무엇이 문제였나

`Pool<T>`가 대여 중인 객체와 쉬는 객체를 `List`로 관리해 반납 확인과 제거가 객체 수에 비례했다. `PoolManager`는 원본 이름을 키로 써서 이름이 같은 원본을 구분하지 못했고, 풀이 씬·리소스 수명과 연결되어 있지 않았다. 반납 때 대여 목록에서 먼저 뺀 뒤 콜백을 호출해서, 콜백이 실패하면 객체가 어느 목록에도 없이 남았다.

## 구조

```text
Global.Pool (PoolManager)
 └─ Dictionary<ResourceScope, ScopePools>
       ScopePools
        ├─ Pools: 원본 프리팹별 GameObjectPool
        ├─ Registration: Scope 토큰의 해제 콜백
        └─ IsClosed: ClearScope 뒤 새 대여 거부
GameObjectPool ── Pool<PooledObject>, 비활성 Root 아래에 인스턴스 생성
PooledObject   ── 소유 풀 기억, 자식의 IPoolable 콜백 호출
```

| 구성 요소 | 역할 |
| --- | --- |
| `Pool<T>` | 일반 객체 풀이다. 쉬는 객체는 `Stack`, 대여 중인 객체는 참조 동등 `HashSet`으로 관리하고 콜백 재진입을 막는다 |
| `IPoolable` | 대여와 반납 때 호출되는 `OnGet`, `OnReturn` 콜백 |
| `GameObjectPool` | `Pool<PooledObject>`를 감싼다. 생성자가 비활성 Root를 만들고 그 아래에 인스턴스를 만든다 |
| `PooledObject` | GameObject에 붙어 소유 풀을 기억하고 자식의 `IPoolable` 콜백을 모아 호출한다. 직접 파괴되면 풀에서 빠진다 |
| `PoolManager` | Scope별 풀을 관리한다. `CreatePool`, `Get`, `GetAsync`는 `scope` 인자가 필수다 |

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| 반납 순서 | `OnReturn`이 성공한 뒤에만 대여 목록에서 빼서 쉬는 목록에 넣는다. 콜백이 실패하거나 반납을 거부하면 객체는 대여 상태로 남고, 남은 객체는 `Clear`·`Dispose`·씬 종료가 정리한다 |
| 재진입 | 풀 콜백 안에서 같은 풀을 `Get`, `Return`, `Remove`하면 `InvalidOperationException`이다. 연쇄 반납은 지원하지 않는다 |
| Scope 수명 | Scope 해제는 리소스 해제보다 취소 콜백을 먼저 실행하므로, 원본 에셋이 해제되기 전에 인스턴스가 파괴된다 |
| `ClearScope` | 씬 정지 직후 호출된다. Scope를 닫고 그 Scope의 풀을 정리하며, Scope가 실제로 해제될 때까지 같은 Scope로 들어오는 대여를 거부한다 |
| 새 대여 거부 | 수명 토큰이 취소됐거나 Ready가 아니면 거부하고, 해제됐거나 `ResourceManager`가 관리하지 않는 Scope도 거부한다 |

진입점 요약은 [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md)의 Pool 절에, Actor가 반납을 거부하는 조건은 [actor-lifecycle.md](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md)에 있다.

## 설계 결정

**실패를 잡아 되돌리지 않고 상태를 바꾸는 순서로 부분 상태를 막는다.** 개별 반납에는 롤백이나 오류 집계용 catch를 두지 않는다. 콜백이 성공한 뒤에 목록을 바꾸므로, 실패한 객체도 대여 목록에 남아 상위 정리가 찾을 수 있다. 일괄 정리(`ReturnAll`, `Clear`)만 모든 항목을 처리한 뒤 오류를 모아 던진다.

**`scope`를 필수 인자로 받는다.** 이전에는 `ResourceManager`가 null을 씬 Scope로, `PoolManager`가 null을 전용 앱 Scope로 해석해서 같은 시그니처가 다른 수명을 뜻했다. 지금은 null을 현재 씬 Scope로 해석하고, 앱 수명 객체는 `Global.Resource.AppScope`를 넘긴다.

**Scope의 풀 상태를 `ScopePools` 하나에 모은다.** 풀 목록, 해제 등록, 닫힘 표시를 각각의 딕셔너리로 두던 구조를 합쳤다. Scope 하나의 상태를 한 곳에서 읽을 수 있다.

**연쇄 반납은 지원하지 않는다.** 콜백 안에서 같은 풀을 바꾸지 못하게 하는 가드는 원래 있던 안전장치라서 유지했다. 필요해지면 지연 반납을 따로 설계한다.

## 대표 코드

반납 순서다. `Client/Assets/Script/Pool/Pool.cs`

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

Scope별 풀 생성과 해제 구독이다. `Client/Assets/Script/Managers/PoolManager.cs`

```csharp
scope = Global.Resource.ResolveScope(scope);
ThrowIfScopeClosedInternal(scope);

scopes.TryGetValue(scope, out var entry);
if (entry != null && entry.Pools.TryGetValue(original, out var pool))
    return pool;

pool = new GameObjectPool(original, count, RootObject);
if (entry == null)
    entry = AddScopeInternal(scope);

entry.Pools.Add(original, pool);
return pool;
```

`AddScopeInternal`은 새 `ScopePools`를 만들고 `scope.Token.Register`로 Scope 해제 때 그 Scope의 풀을 정리하게 한다.

## 이력

- 2026-09-20 `PooledObject`를 추가하고 풀을 Scope 수명에 연결했다. `Pool<T>`를 `Stack`과 참조 동등 `HashSet`, 재진입 가드로 바꿨다([`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1275e3fb4f9864d67695eecf6137b856c)).
- 2026-10-06 반납 순서를 콜백 성공 뒤 목록 이동으로 고치고, 씬 정지 직후 `ClearScope`를 호출하게 했다([`61799bd4`](https://github.com/osy9611/ProjectT/commit/61799bd49a14800aec579e398f635968dfe5e023)).
- 2026-10-09 거부된 반납도 비활성화되던 결함과 정리 실패 때 Root가 남던 결함을 고쳤다([`41c1f6c4`](https://github.com/osy9611/ProjectT/commit/41c1f6c4c72cd900a899931890130120ebe2a380)).
- 2026-10-17 Scope별 상태를 `ScopePools` 하나로 합쳤다([`ab819f4e`](https://github.com/osy9611/ProjectT/commit/ab819f4e7c8607fafa1203844a832df8b9a39250)).
- 2026-10-18 `scope` 인자를 필수로 바꾸고 `PoolManager` 전용 앱 Scope를 지웠다([`4a3c4ed6`](https://github.com/osy9611/ProjectT/commit/4a3c4ed6155a22635fc7a8484d217b082b890ee1)).

## 검증과 남은 과제

- 검증: 콘솔 테스트 `LifecycleTests`의 `PoolTests`, `SoundTests`와 Unity 테스트 `P0FeatureSample`의 `actor` 검사 그룹이 다룬다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)과 [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)에 있다.
- 남은 과제: 대여 한 번에 `GameObjectPool`과 `PooledObject` 사이를 콜백이 왕복하고, `Pool<T>`에 쓰이지 않는 멤버가 남아 있다. 닫힌 Scope로의 리소스 로드는 아직 허용한다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
