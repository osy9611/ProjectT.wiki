# Pool System

`PoolManager`(`Global.Pool`)는 `ResourceScope`와 원본 프리팹마다 `GameObjectPool`을 하나씩 두고, Scope가 해제되면 그 Scope의 풀을 원본 리소스보다 먼저 정리한다. 반납은 `IPoolable.OnReturn` 콜백이 모두 성공한 뒤에만 객체를 쉬는 목록으로 옮기므로, 반납에 실패한 객체도 대여 중으로 남아 상위 정리가 찾을 수 있다.

이 페이지는 풀 수명의 설계 이유와 호출자가 알아야 할 계약을 요약한다. 공개 진입점과 `ClearScope`의 정본은 [구조 문서의 Pool](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#pool)이다. 씬 Scope 풀이 정리되는 시점과 Actor 쪽 반납 규칙은 [Actor 생명주기 문서의 씬 Scope 풀은 씬 정지 직후 정리된다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#씬-scope-풀은-씬-정지-직후-정리된다)와 [반납과 파괴는 같은 스폰 종료 경로를 지난다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#반납과-파괴는-같은-스폰-종료-경로를-지난다)에 있다.

## 이전 구조는 풀을 이름으로 찾고 씬·리소스 수명과 연결하지 않았다

- Project J의 `Pool<T>`는 대여 중인 객체와 쉬는 객체를 `List`로 관리해서 반납 확인(`Contains`)과 제거가 객체 수에 비례했다.
- `PoolManager`는 원본 이름(`original.name`)을 키로 써서 이름이 같은 원본을 구분하지 못했다. 풀과 씬·리소스 수명이 연결되어 있지 않았다.
- 정리를 소멸자(`~Pool`)에서 `Clear()`로도 수행했다.
- 반납할 때 대여 목록에서 먼저 뺀 뒤 `OnReturn`을 호출했다. 콜백이 실패하면 객체가 어느 목록에도 없어서 `Clear`, `Dispose`, 씬 종료가 찾지 못하고 GameObject가 남았다.

## 풀은 Scope와 원본 프리팹마다 하나이고 Scope 해제가 풀 수명을 끝낸다

| 구성 요소 | 책임 |
| --- | --- |
| `PoolManager` | 대여와 반납의 공개 진입점이다. Scope마다 `ScopePools`(원본 프리팹별 풀, Scope 토큰의 해제 등록, 닫힘 표시)를 관리한다 |
| `GameObjectPool` | `Pool<PooledObject>`를 감싼다. 생성자가 비활성 Root를 만들고 그 아래에 인스턴스를 만들며, 파괴된 객체는 `isValid`로 걸러 낸다 |
| `PooledObject` | 인스턴스에 붙어 소유 풀을 기억하고 자식의 `IPoolable` 콜백을 모아 호출한다. 직접 파괴되면 소유 풀에서 빠진다 |
| `Pool<T>` | `GameObjectPool`이 쓰는 일반 객체 풀이다. 쉬는 객체는 `Stack`, 대여 중인 객체는 참조 동등 `HashSet`으로 관리하고 콜백 안의 같은 풀 변경을 막는다 |
| `IPoolable` | 대여와 반납 때 호출되는 `OnGet`, `OnReturn` 콜백이다. `ComBaseActor`가 구현한다 |

같은 원본도 Scope가 다르면 풀이 따로 생겨 인스턴스를 공유하지 않는다. 경로로 대여한 원본은 대여한 Scope 소유로 로드되므로, 같은 경로를 쓰는 다른 Scope가 남아 있으면 원본 리소스는 해제되지 않는다.

## 대여는 Scope와 풀을 확인한 뒤 활성화하고, Scope 정리는 닫은 뒤 풀을 해제한다

아래 그림은 경로로 대여하는 `Global.Pool.Get`부터 `Global.Pool.Return`까지를 `PoolManager`, `GameObjectPool`, `PooledObject` 코드의 호출 순서대로 그렸다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다. 각 상자 아래 줄의 꼬리표는 검증 절 표의 꼬리표 열과 같고, 그 단계나 분기를 검사하는 시나리오를 가리킨다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    S1["Scope 확인, 닫힌 Scope 확인<br/>closed · clear-lease · shutdown"]
    S2["그 Scope로 원본 로드<br/>load-cancel"]
    S3["Scope와 원본의 풀을 찾거나 만든다<br/>scopes · same-name"]
    S4["쉬는 객체를 꺼내거나 만들고 대여 목록에 넣는다<br/>invalid-cached"]
    S5["부모 지정 뒤 자식 OnGet 호출<br/>parent · get-fail"]
    S6["SetActive(true), 대여 완료<br/>parent"]
    S7["반납 요청, 자식 OnReturn 호출<br/>return-fail · return-throw"]
    S8["비활성화, Root로 이동, 쉬는 목록에 넣는다<br/>retry"]
    F1["닫힌 Scope 거부<br/>풀도 로드도 만들지 않는다"]
    F2["수명 토큰 취소 뒤 거부<br/>반납은 계속 받는다"]
    F3["Scope 해제로 로드 취소<br/>늦은 인스턴스를 만들지 않는다"]
    F5["OnGet 실패<br/>예외 전파, 대여 중으로 남아 Clear가 회수"]
    F7["OnReturn 실패<br/>예외 전파, 대여 중으로 남고 다시 내주지 않는다"]
    X["어느 콜백에서든 같은 풀을 바꾸면 거부<br/>풀은 그대로 쓸 수 있다<br/>reentry"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
    S1 -.-> F1
    S1 -.-> F2
    S2 -.-> F3
    S5 -.-> F5
    S7 -.-> F7
    S8 ~~~ X

    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#444441
    classDef step fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef fail fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef stop fill:#FFFFFF,stroke:#5F5E5A,color:#444441,stroke-dasharray:5 4
    class S1,S8 edge
    class S2,S3,S4,S5,S6,S7 step
    class F1,F2,F3,F5,F7 fail
    class X stop
```

그림에 담지 않은 조건은 다음과 같다.

- `scope`가 null이면 현재 씬 Scope를 쓰고, 해제됐거나 `ResourceManager`가 관리하지 않는 Scope는 거부한다.
- 원본으로 대여하는 `Get`과 `CreatePool`은 로드를 건너뛴다. 풀을 찾기 전에 `GetOrCreatePoolInternal`이 수명 토큰과 Ready, Scope를 다시 확인하므로 로드를 기다리는 사이 닫히거나 해제된 Scope도 거부된다.
- Scope의 첫 풀을 만들 때 Scope 토큰에 해제 콜백을 등록한다.

Scope 정리는 다음 순서로 진행한다.

1. `ResourceScope.Dispose`는 토큰을 먼저 취소한다. 등록한 해제 콜백이 그 Scope의 풀을 해제해 대여 중인 객체는 `OnReturn` 뒤에, 쉬는 객체는 바로 파괴를 요청한다. 그다음 `ResourceManager`가 원본 리소스의 소유를 뗀다(`scope-order`).
2. `SceneManager`는 씬 정지 직후 `ClearScope(scope)`를 호출한다. `ClearScope`는 Scope를 닫은 뒤 그 Scope의 풀을 해제하고, 닫힘 표시는 Scope가 실제로 해제될 때 지운다(`clear-scope`, `closed`). 이미 해제된 Scope면 닫지 않고 남은 풀만 정리한다.
3. 종료 정리(`OnShutdown`)는 `Clear()`로 앱 Scope를 포함한 모든 풀을 해제한다.

## 호출자는 수명에 맞는 Scope로 대여하고 Global.Pool로 반납한다

- 대여는 `Global.Pool.Get`(원본 또는 경로)과 `GetAsync`로 한다. `scope`는 생략할 수 없는 인자이고, null을 넘기면 현재 씬 Scope에 묶인다. 씬이 바뀌어도 남아야 하는 객체는 `Global.Resource.AppScope`를 넘기고 소유자가 직접 반납한다.
- 반납은 `Global.Pool.Return(obj)`로 한다. 풀 객체가 아니거나 소유 풀이 이미 정리된 객체면 아무것도 하지 않고 `false`다. 이미 반납한 객체를 다시 반납하면 `InvalidOperationException`을 던진다.
- 반납은 `IPoolable.OnReturn`을 호출한다. 콜백이 예외를 던지면 그 예외가 호출자에게 그대로 전파되고 객체는 대여 중으로 남는다. Actor는 호출 중 반납을 거부하므로 반납은 호출이 끝난 뒤에 한다.
- 풀 객체를 없앨 때는 `Global.Pool.Destroy(obj)`를 쓴다. 대여 중이면 `OnReturn`을 호출한 뒤 파괴하고, 풀 객체가 아니면 그대로 파괴한다. `Object.Destroy`로 직접 파괴한 객체는 `PooledObject.OnDestroy`가 풀에서 빼므로 대여 수와 용량에 남지 않는다.
- 풀 콜백 안에서 같은 풀(같은 Scope, 같은 원본)을 `Get`, `Return`, `Destroy`하면 `InvalidOperationException`이다. 다른 풀은 바꿀 수 있다.
- `ClearScope`가 닫은 Scope로는 그 Scope가 해제될 때까지 새 대여를 거부한다. 수명 토큰이 취소된 뒤에도 반납은 받지만 새 대여는 거부한다.

반납을 거부하는 Actor 상태, 콜백 재진입의 범위, 종료 순서는 [Actor 생명주기 문서의 호출 중 반납은 거부한다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#호출-중-반납은-거부한다)와 [풀 콜백 안에서 같은 풀을 바꾸지 않는다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#풀-콜백-안에서-같은-풀을-바꾸지-않는다)를 따른다.

## 실패를 되돌리지 않고 상태를 바꾸는 순서로 부분 상태를 막는다

- **개별 대여와 반납에는 catch를 두지 않는다.** 콜백이 성공한 뒤에 목록을 바꾸므로, 실패한 객체도 대여 목록에 남아 `Clear`, `Dispose`, 씬 종료가 찾는다. 롤백이나 오류 집계는 버렸고, 일괄 정리(`ReturnAll`, `Clear`, `Dispose`)만 모든 항목을 처리한 뒤 오류를 모아 던진다.
- **풀 키는 이름이 아닌 Scope와 원본 참조다.** 이름이 같은 원본을 구분하고, Scope 하나를 해제해도 다른 Scope의 인스턴스는 남는다. 이름으로 원본을 찾는 `GetOriginal`은 이름이 같은 원본이 둘 이상이면 예외를 던진다.
- **`scope`를 필수 인자로 받는다.** 이전에는 `ResourceManager`가 null을 씬 Scope로, `PoolManager`가 null을 전용 앱 Scope로 해석해서 같은 시그니처가 다른 수명을 뜻했다. 지금은 두 매니저 모두 null을 현재 씬 Scope로 해석하고, 앱 수명은 `AppScope`로 명시한다.
- **Scope 하나의 풀 상태를 `ScopePools`에 모은다.** 풀 목록, 해제 등록, 닫힘 표시를 따로 두지 않아 Scope 하나의 상태를 한 곳에서 읽는다.
- **`ClearScope`는 풀을 해제하기 전에 Scope를 닫는다.** 씬 Scope는 언로드 뒤에 해제되므로, 닫지 않으면 정리 중 `OnRelease` 같은 콜백이나 언로드 전 호출이 같은 Scope로 새 풀을 만든다.
- **활성화는 `Pool<T>.Get`이 끝난 뒤에 한다.** `Awake`, `OnEnable`은 같은 풀 변경 제약 밖에서 실행된다. 대신 활성화 중 그 객체가 반납·파괴되면 `Get`이 예외를 던진다.
- **연쇄 반납은 지원하지 않는다.** 콜백 안에서 같은 풀을 바꾸지 못하게 하는 가드는 원래 있던 안전장치라서 유지했다. 필요해지면 지연 반납을 따로 설계한다.

## PoolTests가 반납 실패 추적, Scope 격리, 닫힌 Scope 거부를 검사한다

콘솔 테스트 `LifecycleTests`의 `PoolTests`는 제품의 `PoolManager`, `GameObjectPool`, `Pool`, `PooledObject`를 그대로 컴파일하고, Unity 객체와 Addressables만 스텁으로 바꿔 실행한다. 주요 시나리오는 다음과 같다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `parent` | `pool: parent and component hooks are prepared before use` | 자식 `OnGet` 전에 부모가 지정되고, 반납하면 `OnReturn` 뒤 비활성화되며 다시 대여하면 같은 컴포넌트를 쓴다 |
| `get-fail` | `pool: get callback failure propagates and clear reclaims the item` | `OnGet` 실패가 전파되고 객체는 대여 중으로 남아 `Clear`가 회수한다 |
| `return-fail` | `pool: return failure keeps item tracked while return all continues` | 반납에 실패한 객체가 대여 중으로 남고 `ReturnAll`은 나머지를 계속 반납한다 |
| `return-throw` | `pool: single return failure propagates unchanged and is never handed out` | 반납 실패 예외가 그대로 전파되고 그 객체를 다시 내주지 않는다 |
| `retry` | `pool: explicit return after a failure makes the item reusable` | 실패 뒤 반납이 성공하면 객체를 다시 쓴다 |
| `clear-fail` | `pool: clear and dispose still destroy items whose return failed` | 반납에 실패한 객체도 `Clear`, `Dispose`가 파괴한다 |
| `reentry` | `pool: callback reentry is rejected and the pool stays usable` | 콜백 안의 같은 풀 변경을 거부하고 풀은 계속 쓸 수 있다 |
| `same-name` | `pool: renamed instances and same-name prefabs return to original owner` | 이름이 바뀐 인스턴스와 이름이 같은 원본이 각자의 풀로 반납된다 |
| `dispose-reject` | `pool: rejected dispose keeps game object pool usable` | 콜백 재진입으로 거부된 해제는 풀과 Root를 남긴다 |
| `dispose-fail` | `pool: failed dispose still destroys the game object pool root` | 해제 중 정리가 실패해도 Root를 파괴한다 |
| `destroy` | `pool: explicit destroy removes active ownership` | `Destroy`가 대여 중인 객체를 풀에서 뺀다 |
| `external-destroy` | `pool: external destroy notification removes borrowed tracking` | 직접 파괴된 대여 객체가 대여 목록에서 빠진다 |
| `invalid-cached` | `pool: invalid cached item is discarded instead of reused` | 파괴된 쉬는 객체를 다시 내주지 않는다 |
| `scopes` | `pool: scopes isolate instances while sharing original resource` | Scope마다 인스턴스는 따로, 원본 리소스는 함께 쓴다 |
| `scope-order` | `pool: scope cleanup requests destruction before resource release` | Scope 해제가 원본 리소스 해제 전에 인스턴스 파괴를 요청한다 |
| `load-cancel` | `pool: cancel during prefab loading creates no late instance` | 원본 로드 중 취소하면 늦은 인스턴스를 만들지 않는다 |
| `shutdown` | `pool: shutdown permits returns but rejects new leases` | 종료 중 반납은 받고 새 대여는 거부한다 |
| `clear-scope` | `pool: scope clear returns borrowed objects once and later scope disposal stays consistent` | `ClearScope`가 대여 객체를 한 번 반납하고 이후 Scope 해제가 반복하지 않는다 |
| `closed` | `pool: cleared scope rejects new leases without creating a pool until disposal removes the mark` | 닫힌 Scope의 대여는 풀과 로드를 만들지 않고 거부되며, 해제가 닫힘 표시를 지운다 |
| `clear-lease` | `pool: lease from a scope during its own clear is rejected and leaves nothing` | 자기 Scope 정리 중의 대여를 거부하고 남는 것이 없다 |

`LifecycleTests`의 `Pool ReturnAll returns every item exactly once and supports reuse`는 `Pool<T>.ReturnAll`을, `ActorSkillTests`의 `pool: object return callback failure propagates unchanged and keeps the object borrowed`는 Actor 반납 실패를 확인한다. 씬 연동은 `SceneTests`의 `scenes: single transition returns scene pool objects at stop before unload and scope disposal`, `scenes: failed single and additive entry return scene pool objects once`, `scenes: manager shutdown returns scene pool objects while the pool manager is ready`가 확인한다. 콘솔 테스트 `SoundTests`는 실제 `PoolManager`로 `Sound pool scope release preserves unrelated pools`, `Canceled lifetime permits returns and rejects new pool gets`를 검사한다. Unity에서는 `ProjectTSamplePlayModeTests.P0FeatureSample`의 `actor` 검사 그룹이 반납한 인스턴스를 다음 스폰이 다시 쓰는지, `scene` 검사 그룹이 씬 전환 뒤 앱 Scope Actor가 남는지 확인한다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 반납 순서, 풀 생성, Scope 정리는 각각 한 함수에 있다

`Pool<T>.ReturnInternal()`은 `OnReturn`이 성공한 뒤에만 객체를 쉬는 목록으로 옮긴다.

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

`PooledObject.OnReturn()`은 자식 콜백을 모두 호출한 뒤에만 `GameObjectPool.FinishReturn`으로 비활성화한다.

```csharp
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

`PoolManager.GetOrCreatePoolInternal()`은 Scope를 확인한 뒤 `(Scope, 원본)`의 풀을 찾거나 만들고, `AddScopeInternal()`이 Scope의 첫 풀을 만들 때 해제 콜백을 등록한다.

```csharp
private GameObjectPool GetOrCreatePoolInternal(GameObject original, int count, ResourceScope scope)
{
    ThrowIfWorkUnavailableInternal();

    if (original == null)
        throw new ArgumentNullException(nameof(original));

    // 해제되었거나 ResourceManager가 관리하지 않는 Scope로는 대여를 시작하지 않는다.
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
}

private ScopePools AddScopeInternal(ResourceScope scope)
{
    var entry = new ScopePools();
    scopes.Add(scope, entry);
    entry.Registration = scope.Token.Register(() => ReleaseScopeInternal(scope));
    return entry;
}
```

`PoolManager.ClearScope()`는 풀을 해제하기 전에 Scope를 닫는다.

```csharp
public void ClearScope(ResourceScope scope)
{
    // 해제된 Scope는 ResolveScope가 거부하므로 닫지 않고 남은 풀만 정리한다.
    if (scope.Token.IsCancellationRequested)
    {
        ReleaseScopeInternal(scope);
        return;
    }

    // 정리 중 콜백의 대여도 거부되도록 풀 해제보다 먼저 닫는다. 닫힌 항목은 Scope가 해제될 때 함께 지워진다.
    if (!scopes.TryGetValue(scope, out var entry))
        entry = AddScopeInternal(scope);

    entry.IsClosed = true;
    ErrorCollector.ThrowIfAny(DisposePoolsInternal(entry));
}
```
