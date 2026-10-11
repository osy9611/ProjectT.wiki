# ResourceManager

<aside>

Project J의 Resource 로드 방식을 개선한 내용을 정리했다. 코루틴 로드를 UniTask로 바꿨고, `dontDestroy` 플래그 대신 `ResourceScope` 단위로 리소스 수명을 관리하도록 다시 구성했다.

</aside>

### 개요

- 리소스는 `ResourceKey(ResourceSource, path)`로 한 번만 로드하고, 이를 소유한 `ResourceScope` 집합(`Owners`)으로 참조를 센다.
- 소유 Scope가 0개가 되면 핸들을 Release한다. Scope를 지정하지 않으면 씬 Scope, `dontDestroy`면 앱 Scope에 묶인다.
- 같은 리소스의 비동기 로드는 하나의 `WhenReady`를 공유한다. 실패는 원래 스택 그대로 모든 대기자에게 전달한다.
- Firebase 원격 카탈로그와 다운로드는 `PatchManager`로 분리했다.

### 기존 문제

- Project J는 비동기 리소스 로드에 코루틴을 사용했다. 코루틴은 메인 스레드에서 실행되므로 많은 작업을 동시에 처리하면 렉이 생기는 경우가 있었다.
- Project J의 로드 함수는 실패하면 `default`를 반환해서 호출자가 실패를 알 수 없었다.
- 수명 관리는 `Dictionary<string, IResource>`와 `DontDestroy` 플래그뿐이었다.
  - 해제 API가 `ReleaseAll(isAll)` 같은 분기형이었다. 씬 전환 때 `DontDestroy`가 아닌 리소스를 전부 해제했다.
  - 경로만 키로 써서 Addressables와 Resources를 구분하지 못했다.
  - 같은 경로를 동시에 요청하면 호출마다 핸들을 따로 만들었다.

### 현재 구조

| 구성 요소 | 역할 |
| --- | --- |
| `ResourceManager` | 로드·조회 진입점. `datas`(키 → 리소스), 활성 `scopes`, 씬 Scope·앱 Scope, Addressables 씬 핸들을 관리한다 |
| `ResourceScope` | `IDisposable` 수명 단위. 내부 CTS의 토큰으로 진행 중인 로드를 취소한다 |
| `IResource` | 로드 핸들, 결과, 실패, `Owners`, 공유 `WhenReady`를 가진다. `Resource<T>`, `SpriteAtlasResource`가 구현한다 |
| `ResourceSource` | `Addressables` / `Resources` |
| `PatchManager` | Firebase Addressables 초기화, 다운로드 크기 조회와 다운로드. Resource보다 먼저 초기화된다 |

주요 API: `LoadAndGet/LoadAndGetAsync`, `LoadResource/LoadResourceAsync`, `PreloadAsync`, `GetSprite/GetSpriteAsync`, `CreateScope`, `ReleaseAll`, `LoadSceneAsync/UnLoadSceneAsync`.

### 핵심 계약·흐름

| 항목 | 계약 |
| --- | --- |
| Scope 선택 | `scope`를 지정하면 그 Scope, 없으면 `dontDestroy ? appScope : sceneScope`. 둘을 함께 지정하면 `ArgumentException`. 이 매니저가 관리하지 않거나 이미 해제된 Scope는 거부한다 |
| 소유 | 같은 키를 다른 Scope에서 요청하면 같은 리소스에 Owner만 추가한다. 이미 다른 리소스 타입으로 관리 중이면 예외 |
| Scope 수명 | `Dispose` → 토큰 Cancel → 이 Scope를 Owner에서 제거하고 Owner가 0개가 된 리소스만 Release → CTS Dispose. 두 번째 Dispose는 무시한다 |
| 비동기 대기 | `WhenReady`를 Scope 토큰(호출자 토큰이 있으면 연결 토큰)으로 기다린다. Scope가 해제되면 대기자는 취소된다 |
| 실패 | 실패한 리소스는 즉시 `datas`에서 빠지고 핸들을 반환한다. `GetResult`가 최초 예외를 `ExceptionDispatchInfo`로 다시 던진다. 다음 요청은 새로 로드한다 |
| 종료 | 종료 토큰이 취소되면 Scope 생성과 새 로드를 시작하지 않는다. `OnShutdown`은 로드한 씬 핸들을 정리하고 남은 Scope를 모두 Dispose한다 |
| 씬 전환 | 씬 Scope 교체는 `SceneManager`가 언로드 순서에 맞춰 `SetSceneScope`로 직접 한다. 그 외의 일괄 반환은 `ReleaseAll()`(새 씬 Scope 생성 후 이전 Scope Dispose)을 쓴다 |
| 미사용 에셋 | `UnloadUnusedAssetsAsync`는 진행 중인 `Resources.LoadAsync`가 끝난 뒤 `Resources.UnloadUnusedAssets`를 실행한다 |

### 주요 코드

Scope 해제. 취소를 먼저 알려서 진행 중인 대기와 풀 같은 구독자가 정리하게 한 뒤 리소스를 반환한다.

```csharp
// Client/Assets/Script/Addressable/ResourceScope.cs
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
        try
        {
            onRelease(this);
        }
        finally
        {
            lifetime.Dispose();
        }
    }
}
```

Scope 선택과 참조 카운트 해제.

```csharp
// Client/Assets/Script/Managers/ResourceManager.cs
internal ResourceScope ResolveScope(bool dontDestroy, ResourceScope scope)
{
    LifetimeToken.ThrowIfCancellationRequested();

    if (scope != null && dontDestroy)
        throw new ArgumentException("Choose either an explicit scope or dontDestroy.");

    scope = scope ?? (dontDestroy ? appScope : sceneScope);

    if (scope == null || !scopes.Contains(scope))
        throw new InvalidOperationException("Resource scope is not active in this manager.");

    scope.Token.ThrowIfCancellationRequested();

    return scope;
}
// ...
private void ReleaseScope(ResourceScope scope)
{
    // ...
    foreach (var pair in new List<KeyValuePair<ResourceKey, IResource>>(datas))
    {
        if (!pair.Value.Owners.Remove(scope) || pair.Value.Owners.Count > 0)
            continue;

        datas.Remove(pair.Key);
        ErrorCollector.Run(ref errors, pair.Value, resource => resource.Dispose());
    }
    // ...
}
```

공유 로드의 실패 전달.

```csharp
// Client/Assets/Script/Addressable/IResource.cs
public T GetResult<T>()
{
    // 공유 리소스의 실패는 여러 호출자에게 전달되므로 최초 실패 지점의 스택을 보존한다.
    if (error != null)
        ExceptionDispatchInfo.Capture(error).Throw();

    if (isReleased)
        throw new ObjectDisposedException(Path);

    return (T)resourceData;
}
```

### 리팩토링 기록

- [`1006153e`](https://github.com/osy9611/ProjectT/commit/1006153e9c17a6527b1c6491e3defb255bb7e6aa): `ResourceScope`를 추가하고 `dontDestroy` 플래그 기반 수명을 Scope 소유 방식으로 바꿨다. 키를 (Source, path)로 나누고 같은 리소스의 대기를 `WhenReady`로 공유했다.
- [`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1275e3fb4f9864d67695eecf6137b856c): `ResourceEntry`를 `IResource` 계층(`Resource<T>`, `SpriteAtlasResource`)으로 재구성하고, 키를 `ResourceKey` 구조체로 바꿨다. Firebase 부팅과 다운로드를 `PatchManager`로 분리했다.
- 결정과 이유
  - **Scope 참조 카운트**: 씬 전환마다 "남길 것"을 플래그로 고르는 대신, 소유자가 사라진 리소스만 해제한다. 씬과 앱이 같은 리소스를 함께 써도 한쪽 해제가 다른 쪽에 영향을 주지 않는다.
  - **PatchManager 분리**: 원격 번들 부팅과 패치는 Firebase SDK에 의존하므로 에셋 소유권과 변경 이유가 다르다. Resource보다 먼저 초기화해서 첫 로드가 준비된 카탈로그를 쓰게 했다.
  - **실패를 반환값이 아닌 예외로**: `default` 반환은 호출자가 실패를 놓친다. 공유 실패는 원래 스택을 보존해 다시 던진다.
- 기각한 대안: `ReleaseAll(isAll)`처럼 분기 인자로 해제 범위를 고르는 API는 제거했다.

### 검증

- `Tools/LifecycleTests`의 리소스 시나리오: 동시 요청의 핸들 공유, 개별 대기자 취소, 실패 후 1회 해제와 재시도, 명시 Scope의 독립 소유와 중복 Dispose, 씬 리셋 중 앱 요청 유지, 종료 후 로드 거부, Addressables·Resources 키 분리, 아틀라스 스프라이트 소유. 최종 기록값은 LifecycleTests 전체 246 통과다.
- 실제 Addressables 빌드와 원격 다운로드는 미검증이다.

### 남은 과제

- Firebase URL 준비 동시 요청 결함 (원격 패치 운영 시 우선 수정)
- `IResource.cs`의 catch 규칙 미적용 부분 정리
- `ReleaseScope` 전체 복사 비용 측정 후 결정
