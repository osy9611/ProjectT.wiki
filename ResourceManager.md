# ResourceManager

`ResourceManager`는 Addressables 에셋을 `ResourceScope` 단위로 소유한다. 같은 주소는 한 번만 로드하고, 그 리소스를 소유한 Scope가 모두 해제되면 핸들을 해제한다. 같은 리소스를 기다리는 호출자는 로드 하나를 공유하고, 로드가 실패하면 모두 최초 예외를 원래 스택 그대로 받는다.

이 페이지는 리소스 수명의 설계 이유와 호출자가 알아야 할 계약을 요약한다. 공개 진입점, 리소스 상태, `PatchManager`의 초기화 세부의 상세 문서는 [구조 문서의 Patch와 Resource](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#patch와-resource)다. 씬 Scope 풀이 정리되는 시점은 [Actor 생명주기 문서의 씬 Scope 풀은 씬 정지 직후 정리된다](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md#씬-scope-풀은-씬-정지-직후-정리된다)에 있다.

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

아래 두 그림은 `LoadResourceAsync`의 로드와 `ResourceScope.Dispose`의 Scope 해제를 코드의 호출 순서대로 그렸다. 왼쪽 줄이 정상 흐름이고, 점선으로 이은 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![로드는 Scope를 고른 뒤 리소스를 공유하고, Scope 해제는 취소 뒤 소유를 뗀다 1](images/resourcemanager-1.svg)

![로드는 Scope를 고른 뒤 리소스를 공유하고, Scope 해제는 취소 뒤 소유를 뗀다 2](images/resourcemanager-2.svg)

그림에 담지 않은 조건은 다음과 같다.

- `scope`를 생략하면 현재 씬 Scope를 쓴다. 거부는 이 매니저가 관리하지 않거나 해제된 Scope, 다른 타입으로 이미 관리 중인 주소에서 `InvalidOperationException`, 빈 주소에서 `ArgumentException`, 취소된 토큰에서 `OperationCanceledException`이다.
- 캐시된 리소스가 요청한 타입의 파생 타입이면 같은 리소스를 쓴다. `SpriteAtlasResource`를 `LoadAndGet<SpriteAtlas>`로 읽는 경우다.
- 호출자 토큰으로 대기를 취소해도 요청한 Scope는 `Owners`에 남고, 리소스는 그 Scope가 해제될 때 함께 정리된다.
- 한 리소스의 해제가 실패해도 나머지 리소스는 해제하고, 예외를 모아 마지막에 던진다.
- Single 씬 전환은 새 씬의 Scope를 `SetSceneScope`로 씬 Scope로 지정한 뒤 이전 씬들의 Scope를 해제하고 `UnloadUnusedAssetsAsync`를 기다린다. 씬 Scope 풀은 그보다 먼저 씬 정지 직후 정리된다. Additive 씬도 자기 Scope를 가지며 언로드할 때 해제된다.
- 종료 정리(`OnShutdown`)는 로드한 Addressables 씬을 언로드하고 남은 Scope를 모두 해제한다. 앱 종료(`ApplicationExit`)에서는 씬 언로드를 건너뛴다.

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

이 동작을 확인하는 콘솔 테스트와 Unity 테스트, 실행 방법은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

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
