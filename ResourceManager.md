# ResourceManager

`ResourceManager`는 Addressables 에셋을 `ResourceScope` 단위로 소유한다. 같은 주소는 한 번만 로드하고, 그 리소스를 소유한 Scope가 모두 해제되면 핸들을 해제한다. 같은 리소스를 기다리는 호출자는 로드 하나를 공유하고, 로드가 실패하면 모두 최초 예외를 원래 스택 그대로 받는다.

이 페이지는 리소스 수명의 설계 이유와 호출자가 알아야 할 계약을 요약한다. 공개 진입점, 리소스 상태, `PatchManager`의 초기화 세부의 정본은 [구조 문서의 Patch와 Resource](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#patch와-resource)다. 씬 Scope 풀이 정리되는 시점은 [Actor 생명주기 문서의 씬 Scope 풀은 씬 정지 직후 정리된다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#씬-scope-풀은-씬-정지-직후-정리된다)에 있다.

## 이전 구조는 실패를 알리지 못하고 수명을 플래그 하나로 정했다

- Project J는 비동기 로드에 코루틴을 썼고, 로드 함수는 실패하면 `default`를 반환해서 호출자가 실패를 알 수 없었다.
- 수명 관리는 `Dictionary<string, IResource>`와 `DontDestroy` 플래그뿐이었다. 해제 API는 `ReleaseAll(isAll)` 같은 분기형이었고, 씬 전환 때 플래그가 없는 리소스를 전부 해제했다.
- 같은 경로를 동시에 요청하면 호출마다 핸들을 따로 만들었다.

## 리소스는 주소마다 하나이고 소유 Scope 집합으로 수명을 정한다

| 구성 요소 | 책임 |
| --- | --- |
| `ResourceManager` | 로드와 조회의 공개 진입점이다. 주소별 리소스(`resources`), 활성 Scope 목록, 씬 Scope와 앱 Scope, Addressables 씬 핸들을 관리한다 |
| `ResourceScope` | `IDisposable` 수명 단위다. 해제되면 내부 토큰을 취소해 그 Scope로 진행 중인 대기를 끝낸다 |
| `ResourceBase` | 로드 핸들, 결과, 상태, 소유 Scope 집합(`Owners`), 공유 대기(`WhenReady`)를 가진다 |
| `Resource<T>` | `ResourceBase`를 상속해 `Addressables.LoadAssetAsync<T>`로 로드하고 `Asset`으로 결과를 준다 |
| `SpriteAtlasResource` | `Resource<SpriteAtlas>`를 상속한다. 이름별 스프라이트를 캐시하고, 리소스가 해제될 때 캐시한 스프라이트를 파괴한다 |
| `PatchManager` | Addressables 예외 핸들러 설정, Firebase 원격 카탈로그 준비, 다운로드 크기 조회와 다운로드를 맡는다. `ResourceManager`보다 먼저 초기화된다 |

키는 Addressables 주소 문자열 하나다. 앱 Scope와 첫 씬 Scope는 `ResourceManager` 초기화에서 만든다. 씬 Scope는 `SceneManager`가 씬 전환마다 교체한다.

## 로드는 Scope를 고른 뒤 리소스를 공유하고, Scope 해제는 취소 뒤 소유를 뗀다

아래 두 그림은 `LoadResourceAsync`의 로드와 `ResourceScope.Dispose`의 Scope 해제를 코드의 호출 순서대로 그렸고, 왼쪽 줄이 정상 흐름, 점선으로 이은 오른쪽 상자가 그 단계에서 실패했을 때의 결과, 각 상자 아랫줄이 검증 절 표의 꼬리표다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    S1["호출자 토큰 확인, Scope 선택,<br/>주소와 타입 검사<br/>pre-canceled · reject"]
    S2["리소스를 쓰거나 새로 만들어 로드 시작,<br/>Owners에 Scope 추가<br/>share · app-owner · derived · preload"]
    S3["대기: 비동기는 Scope·호출자 토큰으로,<br/>동기는 핸들 완료로<br/>sync-join · cancel-one<br/>scene-reset · sprite-cancel"]
    S4["실패 검사<br/>throw-start · sync-throw · fail-retry<br/>fail-same · preload-fail"]
    S5["결과 반환(Asset, GetSprite)<br/>sprite-share · sprite-name · disposed-read"]
    F1["거부<br/>로드를 시작하지 않고<br/>리소스를 남기지 않는다"]
    F3["대기 취소<br/>호출자 토큰은 그 대기만,<br/>Scope 해제는 그 Scope의 대기자 모두"]
    F4["로드 실패<br/>목록에서 빠지고 핸들을 한 번 해제,<br/>대기자 모두 최초 예외,<br/>다음 요청은 새로 로드"]
    F5["해제된 리소스 읽기<br/>ObjectDisposedException"]
    X["어느 단계에서든 매니저 종료<br/>남은 Scope를 모두 해제해 대기를 취소하고<br/>이후 로드는 거부한다<br/>shutdown"]

    S1 --> S2 --> S3 --> S4 --> S5
    S1 -.-> F1
    S3 -.-> F3
    S4 -.-> F4
    S5 -.-> F5
    S5 ~~~ X

    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#444441
    classDef step fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef fail fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef stop fill:#FFFFFF,stroke:#5F5E5A,color:#444441,stroke-dasharray:5 4
    class S1,S5 edge
    class S2,S3,S4 step
    class F1,F3,F4,F5 fail
    class X stop
```

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    R1["ResourceScope.Dispose, 두 번째 호출은 무시<br/>retain"]
    R2["Scope 토큰 취소:<br/>대기자와 풀 같은 구독자가 먼저 정리<br/>pool-order · scene-reset"]
    R3["Scope 목록에서 빼고<br/>모든 리소스의 Owners에서 뗀다<br/>retain · sprite-app"]
    R4["소유 Scope가 0개인 리소스만<br/>목록에서 빼고 해제(OnRelease, 핸들 해제)<br/>sprite-share · disposed-read"]
    R5["토큰 소스 정리"]
    G4["로드가 끝나기 전에 해제<br/>늦게 끝난 로드는 무시되고<br/>새 요청은 새로 로드<br/>stale-op"]

    R1 --> R2 --> R3 --> R4 --> R5
    R4 -.-> G4

    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#444441
    classDef step fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef fail fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef stop fill:#FFFFFF,stroke:#5F5E5A,color:#444441,stroke-dasharray:5 4
    class R1,R5 edge
    class R2,R3,R4 step
    class G4 fail
```

그림에 담지 않은 조건은 다음과 같다.

- `scope`를 생략하면 현재 씬 Scope를 쓴다. 거부는 이 매니저가 관리하지 않거나 해제된 Scope, 다른 타입으로 이미 관리 중인 주소에서 `InvalidOperationException`, 빈 주소에서 `ArgumentException`, 취소된 토큰에서 `OperationCanceledException`이다.
- 캐시된 리소스가 요청한 타입의 파생 타입이면 같은 리소스를 쓴다. `SpriteAtlasResource`를 `LoadAndGet<SpriteAtlas>`로 읽는 경우다.
- 호출자 토큰으로 대기를 취소해도 요청한 Scope는 `Owners`에 남고, 리소스는 그 Scope가 해제될 때 함께 정리된다.
- 한 리소스의 해제가 실패해도 나머지 리소스는 해제하고, 예외를 모아 마지막에 던진다.
- Single 씬 전환은 새 씬의 Scope를 `SetSceneScope`로 씬 Scope로 지정한 뒤 이전 씬들의 Scope를 해제하고 `UnloadUnusedAssetsAsync`를 기다린다. 씬 Scope 풀은 그보다 먼저 씬 정지 직후 정리된다(`scene-pool`). Additive 씬도 자기 Scope를 가지며 언로드할 때 해제된다.
- 종료 정리(`OnShutdown`)는 로드한 Addressables 씬을 언로드하고 남은 Scope를 모두 해제한다. 앱 종료(`ApplicationExit`)에서는 씬 언로드를 건너뛴다(`scene-exit`).

## 호출자는 수명에 맞는 Scope를 넘기고 실패를 예외로 받는다

- `scope`를 생략한 로드는 현재 씬 Scope에 묶여 씬 전환 때 해제된다. 앱 수명이 필요하면 `Global.Resource.AppScope`를, 따로 정리할 묶음이 필요하면 `CreateScope()`로 만든 Scope를 넘기고 직접 `Dispose`한다.
- 같은 주소를 다른 Scope에서 요청하면 같은 리소스를 함께 소유한다. 한 Scope를 해제해도 다른 Scope가 소유한 리소스는 남는다.
- 같은 주소를 다른 리소스 타입으로 이미 관리 중이면 `InvalidOperationException`을 던진다.
- 호출자 토큰을 취소하면 그 대기만 끝난다. Scope가 해제되면 그 Scope로 기다리던 호출자는 모두 취소된다.
- 실패한 로드는 동기·비동기 함수 모두 최초 예외를 다시 던지고, 다음 요청은 새로 로드한다. 해제된 리소스의 결과를 읽으면 `ObjectDisposedException`을 던진다.
- 수명 토큰이 취소된 뒤에는 Scope 생성과 새 로드를 시작하지 않는다.
- 씬 로드·언로드와 씬 Scope 교체는 internal이고 `SceneManager`만 호출한다.

리소스 상태 다섯 가지와 결과를 읽을 때의 동작, 씬 언로드 공유와 `PatchManager`의 원격 카탈로그 처리는 [구조 문서의 Patch와 Resource](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#patch와-resource)를 따른다.

## 남길 리소스를 고르지 않고 소유자가 사라진 리소스만 해제한다

- **씬 전환마다 남길 것을 플래그로 고르지 않는다.** 소유 Scope가 모두 사라진 리소스만 해제하므로 씬과 앱이 같은 리소스를 함께 써도 한쪽 해제가 다른 쪽에 영향을 주지 않는다. `ReleaseAll(isAll)`처럼 분기 인자로 해제 범위를 고르는 API는 버렸다.
- **Scope 해제는 취소를 먼저 알린다.** 진행 중인 대기와 Scope 토큰에 등록한 풀 같은 구독자가 먼저 정리한 뒤 리소스 핸들을 해제한다.
- **실패는 반환값이 아닌 예외로 알린다.** `default`를 반환하면 호출자가 실패를 놓친다. 공유 로드의 실패는 여러 호출자에게 전달되므로 `ExceptionDispatchInfo`로 최초 실패 지점의 스택을 보존한다.
- **원격 번들 부팅을 `PatchManager`로 분리했다.** 원격 카탈로그와 다운로드는 Firebase SDK에 의존하므로 에셋 소유권과 변경 이유가 다르다. Firebase Storage는 배포용으로 붙인 것이고 배포 저장소는 S3로 바뀔 수 있다. `PatchManager`가 먼저 초기화되어 첫 로드가 준비된 카탈로그를 쓴다.
- **씬 Scope 교체를 공개하지 않는다.** 씬 Scope 풀 정리와 언로드 순서를 `SceneManager`가 맞춰야 하므로 교체는 internal `SetSceneScope`로만 한다.
- **Resources 폴더 로드를 지웠다.** 프로덕션 호출이 없어서 출처 인자와 출처별 키를 함께 정리했고, 키는 Addressables 주소 하나가 되었다.

## ResourceTests가 공유 로드, Scope 소유, 실패 전달을 검사한다

콘솔 테스트 `LifecycleTests`의 `ResourceTests`는 제품의 `ResourceManager`, `Resource`, `ResourceBase`, `ResourceScope`, `SpriteAtlasResource`를 그대로 컴파일하고, Addressables와 Unity 씬 로드만 스텁으로 바꿔 실행한다. 아래 표는 `ResourceTests`의 모든 시나리오와 다른 테스트의 Scope 연동 시나리오다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `pre-canceled` | `resources: already canceled request does not start or retain a load` | 이미 취소된 요청은 로드를 시작하지 않고 리소스를 남기지 않는다 |
| `reject` | `resources: foreign/disposed scopes, empty keys and incompatible types are rejected` | 다른 매니저의 Scope, 해제된 Scope, 빈 주소, 다른 타입을 거부한다 |
| `share` | `resources: concurrent requests share one pending handle` | 동시 요청이 핸들 하나를 공유한다 |
| `app-owner` | `resources: cache hit can add app ownership` | 캐시된 리소스에 앱 Scope 소유를 더할 수 있다 |
| `derived` | `resources: derived resource is shared by raw and typed loads until last scope` | 파생 리소스 타입과 기본 타입 로드가 마지막 Scope까지 같은 리소스를 쓴다(`SceneContractTests`) |
| `preload` | `preload: normal request shares handle and scope release owns cleanup` | preload와 일반 요청이 핸들을 공유하고 Scope 해제가 정리한다 |
| `sync-join` | `resources: synchronous request joins pending async load` | 동기 요청이 진행 중인 비동기 로드에 합류한다 |
| `cancel-one` | `resources: individual cancellation only cancels the waiter` | 호출자 토큰 취소는 그 대기만 끝낸다 |
| `scene-reset` | `resources: scene reset cancels its waiter while app request survives` | 씬 Scope 교체는 씬 대기만 취소하고 앱 Scope 요청은 유지한다 |
| `sprite-cancel` | `sprites: canceled scene waiter cannot create sprite while app waiter survives` | 취소된 씬 대기자는 스프라이트를 만들지 않고 앱 대기자는 남는다 |
| `throw-start` | `resources: throwing load does not leave pending cache entry` | 로드 시작 중 예외가 나도 목록에 리소스를 남기지 않는다 |
| `sync-throw` | `resources: exception during synchronous wait also settles existing async waiters` | 동기 대기 중 예외가 기존 비동기 대기자에게도 전달되고 핸들을 해제한다 |
| `fail-retry` | `resources: failed shared load releases once and permits retry` | 공유 로드 실패 시 핸들을 한 번 해제하고 재시도를 허용한다 |
| `fail-same` | `resources: completed failures throw consistently in sync and async APIs` | 완료된 실패를 동기·비동기 함수가 같은 예외로 던진다 |
| `preload-fail` | `preload: failure releases handle and allows retry` | preload 실패가 핸들을 해제하고 재시도를 허용한다 |
| `sprite-share` | `sprites: reuse per atlas and destroy after last owner before atlas release` | 아틀라스별 스프라이트를 재사용하고, 마지막 소유 Scope가 해제되면 아틀라스 해제 전에 파괴한다 |
| `sprite-name` | `sprites: missing name is not cached and different names are separate` | 없는 이름은 캐시하지 않고 이름마다 따로 캐시한다 |
| `disposed-read` | `resources: a resource released with its last scope stays done and rejects reads as disposed` | 마지막 Scope와 함께 해제된 리소스는 읽기를 `ObjectDisposedException`으로 거부한다 |
| `shutdown` | `resources: shutdown cancels pending scopes and forbids subsequent loads` | 종료가 진행 중인 대기를 취소하고 이후 로드를 거부한다 |
| `retain` | `resources: explicit scopes retain independently and dispose idempotently` | 명시 Scope가 따로 소유하고 두 번째 `Dispose`는 무시된다 |
| `pool-order` | `pool: scope cleanup requests destruction before resource release` | Scope 해제 때 풀 객체 파괴가 리소스 해제보다 먼저다(`PoolTests`) |
| `sprite-app` | `sprites: app ownership survives scene reset while scene sprite is destroyed` | 씬 Scope 교체 뒤 앱 Scope 스프라이트는 남고 씬 스프라이트는 파괴된다 |
| `stale-op` | `resources: released pending operation cannot replace new scene cache` | 로드 중에 해제된 리소스의 늦은 완료가 새 요청의 캐시를 바꾸지 않는다 |
| `scene-pool` | `scenes: single transition returns scene pool objects at stop before unload and scope disposal` | Single 전환이 언로드와 Scope 해제 전, 정지 직후에 씬 Scope 풀 객체를 반납한다(`SceneTests`) |
| `scene-exit` | `scenes: application exit skips unloading loaded scenes while normal shutdown unloads them` | 앱 종료에서는 씬 언로드를 건너뛰고 일반 종료에서는 언로드한다 |

원격 번들 경로는 `RefactoringTests`의 `Downloader`와 `FirebaseCache`가 다룬다. Unity에서는 `ProjectTSamplePlayModeTests.P0FeatureSample`의 `scene` 검사 그룹이 실제 씬 전환에서 앱 Scope Actor가 남고 씬 Scope Actor가 해제되는지 확인한다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## Scope 해제, 소유 해제, 실패 전달은 각각 한 함수에 있다

`ResourceScope.Dispose()`는 토큰을 먼저 취소한 뒤 매니저의 소유 해제를 호출한다.

```csharp
public void Dispose()
{
    if (isDisposed)
        return;

    isDisposed = true;

    try
    {
        lifetime.Cancel();
    }
    finally
    {
        onRelease(this);
        lifetime.Dispose();
    }
}
```

`onRelease`가 가리키는 `ResourceManager.ReleaseScope()`는 소유 Scope가 0개가 된 리소스만 해제한다.

```csharp
private void ReleaseScope(ResourceScope scope)
{
    if (!scopes.Remove(scope))
        return;

    List<Exception> errors = null;

    foreach (var pair in new List<KeyValuePair<string, ResourceBase>>(resources))
    {
        if (!pair.Value.Owners.Remove(scope) || pair.Value.Owners.Count > 0)
            continue;

        resources.Remove(pair.Key);
        ErrorCollector.Run(ref errors, pair.Value, resource => resource.Dispose());
    }

    ErrorCollector.ThrowIfAny(errors);
}
```

`ResourceBase.ThrowIfFailed()`는 결과를 읽는 모든 호출자에게 최초 예외를 원래 스택 그대로 다시 던진다.

```csharp
internal void ThrowIfFailed()
{
    // 공유 리소스의 실패는 여러 호출자에게 전달되므로 최초 실패 지점의 스택을 보존한다.
    if (state == State.Failed)
        ExceptionDispatchInfo.Capture(error).Throw();

    if (state == State.Released || state == State.ReleasedBeforeReady)
        throw new ObjectDisposedException(Path);
}
```
