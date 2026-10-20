# ResourceManager

<aside>

Project J의 Resource 로드 방식을 개선한 내용을 정리했다. 코루틴 로드를 UniTask로 바꿨고, `dontDestroy` 플래그 대신 `ResourceScope` 단위로 리소스 수명을 관리하도록 다시 구성했다. 원격 번들 부팅과 다운로드는 `PatchManager`가 맡는다.

</aside>

### 개요

- 리소스는 Addressables 주소(`string path`)를 키로 한 번만 로드하고, 이를 소유한 `ResourceScope` 집합(`Owners`)으로 참조를 센다. Resources 폴더 로드는 쓰지 않는다.
- 소유 Scope가 0개가 되면 핸들을 Release한다. `scope`를 생략(null)하면 현재 씬 Scope에 묶인다. 앱 수명이 필요하면 `Global.Resource.AppScope`를 명시한다.
- 같은 리소스의 비동기 로드는 하나의 `WhenReady`를 공유한다. 실패하면 `ThrowIfFailed`가 최초 예외를 원래 스택 그대로 모든 대기자에게 다시 던진다.
- 첫 Addressables 호출 전 준비(예외 핸들러, Firebase 프로바이더)와 다운로드는 `PatchManager`로 분리했다.

### 기존 문제

- Project J는 비동기 리소스 로드에 코루틴을 사용했다. 코루틴은 메인 스레드에서 실행되므로 많은 작업을 동시에 처리하면 렉이 생기는 경우가 있었다.
- Project J의 로드 함수는 실패하면 `default`를 반환해서 호출자가 실패를 알 수 없었다.
- 수명 관리는 `Dictionary<string, IResource>`와 `DontDestroy` 플래그뿐이었다.
  - 해제 API가 `ReleaseAll(isAll)` 같은 분기형이었다. 씬 전환 때 `DontDestroy`가 아닌 리소스를 전부 해제했다.
  - 경로만 키로 써서 Addressables와 Resources를 구분하지 못했다. 지금은 Resources 경로를 지워 Addressables만 쓴다.
  - 같은 경로를 동시에 요청하면 호출마다 핸들을 따로 만들었다.

### 현재 구조

| 구성 요소 | 역할 |
| --- | --- |
| `ResourceManager` | 로드·조회 진입점. `resources`(경로 → 리소스), 활성 `scopes`, 씬 Scope·앱 Scope, Addressables 씬 핸들(`loadedScenes`)을 관리한다 |
| `ResourceScope` | `IDisposable` 수명 단위. 내부 CTS의 토큰(internal `Token`)으로 진행 중인 대기를 취소한다 |
| `ResourceBase` | 로드 핸들, 결과, 상태, `Owners`, 공유 `WhenReady`를 가진다. `Resource<T>`가 상속하고, `SpriteAtlasResource`는 `Resource<SpriteAtlas>`를 상속한다 |
| `PatchManager` | Addressables 예외 핸들러 설정, Firebase Addressables 초기화, 다운로드 크기 조회와 다운로드. Resource보다 먼저 초기화된다 |

공개 API: `LoadAndGet/LoadAndGetAsync`, `LoadResource/LoadResourceAsync`, `PreloadAsync/PreloadResourceAsync`, `GetSprite/GetSpriteAsync`, `CreateScope`, `AppScope`.

internal API: `SetSceneScope`, `ReleaseAll`, `LoadSceneAsync`, `UnloadSceneAsync`, `UnloadAddressableSceneAsync`, `UnloadUnusedAssetsAsync`. 씬 로드·언로드와 씬 Scope 교체는 SceneManager가 호출한다.

### 핵심 계약·흐름

| 항목 | 계약 |
| --- | --- |
| Scope 선택 | `ResolveScope(scope)`는 `scope`가 있으면 그 Scope, null이면 현재 씬 Scope를 쓴다. 이 매니저가 관리하지 않거나 이미 해제된 Scope는 `InvalidOperationException`으로 거부한다 |
| 소유 | 같은 경로를 다른 Scope에서 요청하면 같은 리소스에 Owner만 추가한다. 이미 다른 리소스 타입으로 관리 중이면 `InvalidOperationException` |
| 상태 | `ResourceBase`의 상태는 `Loading`, `Ready`, `Failed`, `ReleasedBeforeReady`, `Released`다. `Loading`에서만 `Ready`·`Failed`·`ReleasedBeforeReady`로 넘어가고, `Ready`는 해제되면 `Released`가 된다. `IsDone`은 `Ready`·`Failed`·`Released`일 때 true다 |
| Scope 수명 | `Dispose`는 토큰을 Cancel하고, finally에서 이 Scope를 Owner에서 제거해 Owner가 0개가 된 리소스만 Release한 뒤 CTS를 Dispose한다. 두 번째 Dispose는 무시한다 |
| 비동기 대기 | `WhenReady`를 Scope 토큰(호출자 토큰이 있으면 연결 토큰)으로 기다린다. Scope가 해제되면 대기자는 취소된다 |
| 실패 | 실패하면 상태가 `Failed`가 되고, 즉시 `resources`에서 빠지며 핸들을 반환한다. 동기 로드의 `WaitForCompletion` 예외도 같은 경로를 탄다. `ThrowIfFailed`가 최초 예외를 `ExceptionDispatchInfo`로 다시 던지고, 해제된 리소스를 읽으면 `ObjectDisposedException`을 던진다. 다음 요청은 새로 로드한다 |
| 종료 | 종료 토큰이 취소되면 Scope 생성과 새 로드를 시작하지 않는다. `OnShutdown`은 로드한 씬 핸들을 정리하고 남은 Scope를 모두 Dispose한다 |
| 앱 종료 | `ShutdownReason.ApplicationExit`이면 씬 언로드를 건너뛴다. Unity가 씬을 정리하고, 마지막 씬 언로드는 거부하며 경고만 남기기 때문이다 |
| 씬 전환 | 씬 Scope 교체는 SceneManager가 언로드 순서에 맞춰 `SetSceneScope`로 직접 한다. `ReleaseAll()`은 새 씬 Scope를 만든 뒤 이전 Scope를 Dispose한다. 씬 Scope 풀 정리를 거치지 않으므로 internal이다 |
| 씬 언로드 | `UnloadAddressableSceneAsync`는 같은 씬의 진행 중인 언로드를 하나의 대기로 공유한다. `UnloadSceneAsync`는 Addressables로 로드하지 않은 시작 씬을 Unity API로 직접 언로드한다. 언로드 실패는 호출자에게 전파한다 |
| 미사용 에셋 | `UnloadUnusedAssetsAsync`는 매니저 수명 토큰을 확인하고 `Resources.UnloadUnusedAssets`가 끝날 때까지 기다린다. 대기 중 종료 토큰이 취소되면 함께 취소된다 |

### PatchManager

`PatchManager`는 `ResourceManager`보다 먼저 초기화되어 첫 Addressables 호출 전에 아래 준비를 마친다. 근거는 [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md)의 "Patch와 Resource" 절이다.

| 항목 | 내용과 이유 |
| --- | --- |
| ExceptionHandler | `UnityEngine.ResourceManagement.ResourceManager.ExceptionHandler`를 빈 핸들러로 채운다. 실패는 예외로 호출자에게 전달되어 경계에서 한 번 보고되므로, 작업마다 오류 로그를 남기는 기본 핸들러를 쓰지 않는다. Addressables는 첫 초기화 때 핸들러가 비어 있을 때만 기본 핸들러를 넣으므로 첫 Addressables 호출보다 먼저 채운다 |
| Firebase 프로바이더 | `UseRemoteResource`가 true면 `FirebaseAddressablesManager.InitializeAsync`가 `gs://` 주소용 프로바이더 3종(`FirebaseStorageAssetBundleProvider`, `FirebaseStorageJsonAssetProvider`, `FirebaseStorageHashProvider`)과 `Addressables.WebRequestOverride`를 등록한다. 이어서 Firebase 의존성을 확인하고 `Addressables.InitializeAsync`를 기다린다 |
| WebRequestOverride | 주소는 `gs://`로 두고, 나가는 웹 요청의 URL만 `FirebaseAddressablesCache.OverrideWebRequest`가 받아 둔 다운로드 URL로 바꾼다. 번들 캐시 키가 요청 시점의 주소로 정해지므로, 주소 자체를 바꾸면 같은 번들을 두 번 로드한다 |
| PreWarm | 공개 진입점 `GetDownloadSizeAsync`와 `DownloadAsync`는 먼저 `FirebaseAddressablesCache.PreWarmDependenciesAsync`로 대상 번들의 `gs://` 주소와 다운로드 URL 매핑을 채운다. 크기 조회와 내려받기가 같은 위치를 쓰게 하기 위해서다 |

Firebase Storage는 배포용으로 붙인 것이고, 배포 저장소는 S3로 바뀔 수 있다.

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
        onRelease(this);
        lifetime.Dispose();
    }
}
```

Scope 선택과 참조 카운트 해제.

```csharp
// Client/Assets/Script/Managers/ResourceManager.cs
internal ResourceScope ResolveScope(ResourceScope scope)
{
    LifetimeToken.ThrowIfCancellationRequested();

    scope = scope ?? sceneScope;

    if (scope == null || !scopes.Contains(scope))
        throw new InvalidOperationException("Resource scope is not active in this manager.");

    scope.Token.ThrowIfCancellationRequested();

    return scope;
}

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

공유 로드의 실패 전달.

```csharp
// Client/Assets/Script/Addressable/ResourceBase.cs
internal void ThrowIfFailed()
{
    // 공유 리소스의 실패는 여러 호출자에게 전달되므로 최초 실패 지점의 스택을 보존한다.
    if (state == State.Failed)
        ExceptionDispatchInfo.Capture(error).Throw();

    if (state == State.Released || state == State.ReleasedBeforeReady)
        throw new ObjectDisposedException(Path);
}
```

### 리팩토링 기록

- [`1006153e`](https://github.com/osy9611/ProjectT/commit/1006153e9c17a6527b1c6491e3defb255bb7e6aa): `ResourceScope`를 추가하고 `dontDestroy` 플래그 기반 수명을 Scope 소유 방식으로 바꿨다. 키를 (Source, path)로 나누고 같은 리소스의 대기를 `WhenReady`로 공유했다. (이후 변경: [`fd195121`](https://github.com/osy9611/ProjectT/commit/fd1951217bb429e79d143c5fe6608df92313a504)에서 `dontDestroy` 인자를 `AppScope` 지정으로 바꿨고, [`9f067f13`](https://github.com/osy9611/ProjectT/commit/9f067f133ac994b23bc584e5355cea401b0bb148)에서 키를 경로 문자열로 되돌렸다)
- [`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1275e3fb4f9864d67695eecf6137b856c): `ResourceEntry`를 `IResource` 계층(`Resource<T>`, `SpriteAtlasResource`)으로 재구성하고, 키를 `ResourceKey` 구조체로 바꿨다. Firebase 부팅과 다운로드를 `PatchManager`로 분리했다. (이후 변경: [`c5e08727`](https://github.com/osy9611/ProjectT/commit/c5e08727dd55b4b84a19a80fb1d1450f8f706aab)에서 `IResource`를 `ResourceBase`로 바꿨고, `9f067f13`에서 `ResourceKey`를 지웠다)
- [`f581900f`](https://github.com/osy9611/ProjectT/commit/f581900f5b9c55d44434e92b8d8e476532d69d9f) (10-17): `ResourceBase`의 완료·실패·해제 플래그를 상태 enum 하나로 모았다. 해제된 리소스를 읽으면 `ObjectDisposedException`이 나는 계약을 테스트로 고정했다.
- [`f83c3547`](https://github.com/osy9611/ProjectT/commit/f83c3547748087f434451f54959a351575f3fa21) (10-17): URL 요청이 진행 중일 때 PreWarm을 다시 호출하면 대기가 끝나지 않던 결함을 고쳤다. 남은 요청 수를 호출마다 따로 센다.
- [`9f067f13`](https://github.com/osy9611/ProjectT/commit/9f067f133ac994b23bc584e5355cea401b0bb148) (10-18): 프로덕션 호출이 없는 `ResourceSource.Resources` 경로를 지웠다. 공개 API의 `source` 인자, `ResourceKey`, Resources 요청 추적을 함께 정리했다.
- [`4107515f`](https://github.com/osy9611/ProjectT/commit/4107515f374224603836ceb83f00e7c0ddb267ab) (10-18): `ReleaseScene`이 버리던 씬 언로드 실패를 호출 경계로 전파한다.
- [`2f4db954`](https://github.com/osy9611/ProjectT/commit/2f4db9548fe7d22862ba5f98ce0d8dfd67919fce) (10-18): Addressables 기본 `ExceptionHandler`를 무동작으로 설정해 같은 오류의 중복 보고를 없앴다.
- [`fd45944e`](https://github.com/osy9611/ProjectT/commit/fd45944e8236b9b06ac3c26e4dfc7e1ed0909b0e) (10-18): `gs://` 매핑을 `WebRequestOverride`로 옮겨 번들 캐시 키를 `gs://` 주소로 고정했다.
- 결정과 이유
  - **Scope 참조 카운트**: 씬 전환마다 "남길 것"을 플래그로 고르는 대신, 소유자가 사라진 리소스만 해제한다. 씬과 앱이 같은 리소스를 함께 써도 한쪽 해제가 다른 쪽에 영향을 주지 않는다.
  - **PatchManager 분리**: 원격 번들 부팅과 패치는 Firebase SDK에 의존하므로 에셋 소유권과 변경 이유가 다르다. Resource보다 먼저 초기화해서 첫 로드가 준비된 카탈로그를 쓰게 했다.
  - **실패를 반환값이 아닌 예외로**: `default` 반환은 호출자가 실패를 놓친다. 공유 실패는 원래 스택을 보존해 다시 던진다.
- 기각한 대안: `ReleaseAll(isAll)`처럼 분기 인자로 해제 범위를 고르는 API는 제거했다.

### 검증

- `Tools/LifecycleTests`의 리소스 시나리오: 동시 요청의 핸들 공유, 개별 대기자 취소, 실패 후 1회 해제와 재시도, 명시 Scope의 독립 소유와 중복 Dispose, 씬 리셋 중 앱 요청 유지, 종료 후 로드 거부, 해제된 리소스 읽기 거부, 아틀라스 스프라이트 소유, 앱 종료 시 씬 언로드 생략.
- main `e6847f1d`에서 LifecycleTests는 PASS 252, FAIL 0이다. 전체 기준선(Unity Test Runner P0 `pass=103` 등)은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.
- 실제 Addressables 빌드와 원격 다운로드는 미검증이다. Firebase 실환경 검증은 배포 저장소가 정해질 때까지 범위 밖이다.

### 남은 과제

- `ResourceBase.Initialize`가 받는 `onFailed` 콜백으로 리소스가 매니저 사전을 거꾸로 고친다.
- 프로덕션 호출 없이 테스트 때문에 남은 공개 멤버(`LoadResource*`, `PreloadAsync`, `PreloadResourceAsync`, `GetSpriteAsync` 등)를 줄인다. 공개 API 변경이다.
- 스프라이트 이름 공백 검사가 `GetSprite`, `GetSpriteAsync`, `SpriteAtlasResource.GetSprite` 세 곳에 있다.
- 보류: 닫힌 Scope로의 리소스 로드를 거부할지 정하지 않았다.

자세한 근거와 다시 볼 조건은 [Open-Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
