# Pool System

<aside>

일반 객체 풀 `Pool<T>`와 GameObject 풀을 `ResourceScope` 단위로 관리하도록 재구성했다. 반납 콜백이 성공한 뒤에만 비활성 목록으로 옮겨서, 실패한 객체도 추적이 끊기지 않게 했다.

</aside>

### 개요

| 대상 | 핵심 |
| --- | --- |
| `Pool<T>` | inactive는 Stack, active는 참조 동등 HashSet. 콜백 재진입을 막고, Return은 `OnReturn` 성공 뒤에만 inactive로 옮긴다 |
| `GameObjectPool` / `PooledObject` | 모든 `IPoolable` 콜백이 성공해야 비활성화하고 Root로 옮긴다 |
| `PoolManager` | GameObject 풀 키는 `PoolKey(ResourceScope, original)`. Scope가 해제되면 그 Scope의 풀을 Dispose한다 |

### 기존 문제

- Project J의 `Pool<T>`는 active/inactive를 `List`로 관리해서 반납 확인(`Contains`)과 제거가 객체 수에 비례했다.
- `PoolManager`는 원본 이름(`original.name`)을 키로 써서 이름이 같은 원본을 구분하지 못했다. 풀과 씬·리소스 수명이 연결되어 있지 않았다.
- 정리를 소멸자(`~Pool`)에서 `Clear()`로도 수행했다.
- 반납할 때 활성 목록에서 먼저 제거한 뒤 `OnReturn`을 호출했다. 콜백이 실패하면 객체가 어느 목록에도 없어서 Clear·Dispose·씬 종료가 찾지 못하고 GameObject가 남았다. 이 순서는 리팩토링 뒤에도 남아 있다가 Actor 통합 작업에서 수정했다.

### 현재 구조

| 구성 요소 | 역할 |
| --- | --- |
| `Pool<T>` | `Get`, `Return`, `ReturnAll`, `Remove`, `Clear`, `Dispose`. 생성기, `destroy`, `isValid`, 최대 크기를 받는다 |
| `IPoolable` | `OnGet` / `OnReturn` 콜백 |
| `GameObjectPool` | `Pool<PooledObject>`를 감싼다. 비활성 Root 아래에 인스턴스를 만들고, 파괴된 객체는 `isValid`로 걸러낸다 |
| `PooledObject` | GameObject에 붙어 소유 풀을 기억하고, 자식의 `IPoolable` 콜백을 모아 호출한다. 직접 파괴되면 풀에서 제거된다 |
| `PoolManager` | Scope별 GameObject 풀, 타입별 일반 풀, Scope 해제 구독, 닫힌 Scope 목록. 기본 Scope는 매니저가 만든 앱 Scope |

### 핵심 계약·흐름

| 항목 | 계약 |
| --- | --- |
| Get | 비활성 객체를 꺼내 `isValid`를 확인하고 active에 넣은 뒤 `OnGet`을 호출한다. 최대 크기에 도달하면 예외 |
| Return | 대여 중이 아니면 `collectionChecks`일 때 예외. `OnReturn` 성공 → active에서 제거 → inactive Push. **`OnReturn`이 실패하면 대여 상태로 남는다** |
| 반납 실패 객체 | 대여 수와 용량에 계속 포함되고, Get이 다시 내주지 않는다. 이후 Return이 성공하면 재사용된다. 남은 객체는 Clear·Dispose·씬 종료가 정리한다 |
| GameObject 반납 | `PooledObject.OnReturn`이 자식 콜백을 모두 호출한 뒤에만 `FinishReturn`(비활성화, Root로 이동)을 실행한다. 콜백이 반납을 거부하거나 실패하면 활성 상태로 남는다 |
| 재진입 | 풀 콜백 안에서 같은 풀을 Get/Return/Remove하면 예외. 연쇄 반납은 지원하지 않는다 |
| 오류 처리 | 개별 Get/Return 경로에는 catch가 없다. 실패는 그대로 전파하고, 남은 상태는 상위 정리(Clear, Dispose, 씬 종료)에 맡긴다. 일괄 정리(`ReturnAll`, `Clear`)만 모든 항목을 처리한 뒤 오류를 모아 던진다 |
| Scope 연결 | 풀을 처음 만들 때 Scope 토큰에 해제 콜백을 등록한다. Scope Dispose는 취소 콜백을 리소스 반환보다 먼저 실행하므로, 원본 에셋이 해제되기 전에 인스턴스가 파괴된다 |
| `ClearScope` | 씬 정지 직후 호출된다. Scope를 닫힌 상태로 표시한 뒤 그 Scope의 풀을 Dispose한다. Scope가 실제로 해제될 때까지 같은 Scope로 새 대여를 거부한다 |
| 새 대여 거부 | `ThrowIfWorkUnavailableInternal`로 종료 토큰 취소와 Ready를 확인하고, `Resource.ResolveScope`로 해제됐거나 관리 밖인 Scope를 거부한다 |
| Dispose 실패 | 해제가 시작된 뒤 정리가 실패해도 Root를 파괴한다. 콜백 재진입으로 거부된 해제는 풀을 바꾸지 않으므로 Root를 남긴다 |

### 주요 코드

반납 순서. 콜백이 성공한 뒤에만 비활성 목록으로 옮긴다.

```csharp
// Client/Assets/Script/Pool/Pool.cs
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

GameObject 반납. 모든 콜백이 끝난 뒤에만 비활성화한다.

```csharp
// Client/Assets/Script/Pool/PooledObject.cs
// 콜백이 반납을 거부하거나 실패하면 객체는 대여 중으로 남으므로 모든 콜백이 끝난 뒤에만 비활성화한다.
public void OnReturn()
{
    foreach (var callback in callbacks)
    {
        if (callback is UnityEngine.Object component && component == null)
            continue;

        callback.OnReturn();
    }

    Owner?.FinishReturn(this);
}
```

Scope 기반 풀 생성과 해제 구독.

```csharp
// Client/Assets/Script/Managers/PoolManager.cs
private GameObjectPool GetOrCreatePoolInternal(GameObject original, int count, ResourceScope scope)
{
    ThrowIfWorkUnavailableInternal();
    // ...
    // 해제되었거나 ResourceManager가 관리하지 않는 Scope로는 대여를 시작하지 않는다.
    scope = Global.Resource.ResolveScope(false, scope ?? appScope);
    ThrowIfScopeClosedInternal(scope);

    var key = new PoolKey(scope, original);
    if (gameObjectPools.TryGetValue(key, out var pool))
        return pool;

    pool = new GameObjectPool();
    pool.Init(original, count, RootObject);
    gameObjectPools.Add(key, pool);

    if (!scopeRegistrations.ContainsKey(scope))
        scopeRegistrations.Add(scope, scope.Token.Register(() => ReleaseScopeInternal(scope)));

    return pool;
}
```

### 리팩토링 기록

- [`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1275e3fb4f9864d67695eecf6137b856c): `PooledObject`를 추가하고 `PoolKey(ResourceScope, original)` 기반으로 풀을 Scope 수명에 연결했다. `Pool<T>`를 Stack + 참조 동등 HashSet과 재진입 가드로 바꿨다.
- [`1341c564`](https://github.com/osy9611/ProjectT/commit/1341c564bb2bc94dfa13645fa719666019a343e4): Actor·UI·Pool 경로의 과도한 try/catch를 제거했다.
- [`61799bd4`](https://github.com/osy9611/ProjectT/commit/61799bd49a14800aec579e398f635968dfe5e023): `ReturnInternal` 순서를 검증 → `OnReturn` → active 제거 → Push로 고쳤다. 같은 작업에서 씬 정지 직후 `ClearScope`를 호출하도록 했다.
- [`41c1f6c4`](https://github.com/osy9611/ProjectT/commit/41c1f6c4c72cd900a899931890130120ebe2a380): 거부된 반납도 비활성화되던 결함(B7)과 Dispose 실패 시 Root 누수(B5)를 고쳤다.
- 결정과 이유
  - **롤백·집계 catch 대신 상태 순서 조정**: 개별 반납에서 실패를 잡아 되돌리지 않고, 콜백 성공 뒤에 상태를 바꾸는 순서로 부분 상태를 막았다.
  - **연쇄 반납 미지원**: 콜백 안에서 같은 풀을 바꾸지 못하게 하는 가드는 원래 있던 안전장치라서 유지했다. 필요해지면 지연 반납을 설계한다.

### 검증

- `Tools/LifecycleTests`의 Pool 시나리오: 0·1·4·127개 전부 반환, 중복 반환 방지, 반납 실패 객체 추적·재반납·Clear/Dispose·용량, 씬 정지 직후 씬 Scope 풀 반환, 실패한 Single·Additive 진입의 풀 객체 1회 반환. 최종 기록값은 LifecycleTests 전체 246 통과다.
- 반납 순서는 이전 순서로 되돌렸을 때 테스트가 실패하는지 확인했다.
- Play Mode: FeatureSample 프로브의 Actor/Pool 단계를 포함해 107/107(기록값).

### 남은 과제

- 반납 실패 오류의 이중 보고 여부 측정 후 결정
- 종료 시 일반 풀과 GameObject 풀의 정리 순서 검토
- 연쇄 반납이 필요할 때 지연 반납 설계
