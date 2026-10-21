# ResourceManager

Addressables 에셋을 `ResourceScope` 단위로 소유하는 리소스 매니저다. 같은 주소는 한 번만 로드하고, 그 리소스를 소유한 Scope가 모두 해제되면 핸들을 해제한다. 원격 번들 부팅과 다운로드는 `PatchManager`가 따로 맡는다.

## Project J에서 무엇이 문제였나

비동기 로드가 코루틴이었고, 로드 함수는 실패하면 `default`를 반환해서 호출자가 실패를 알 수 없었다. 수명 관리는 `DontDestroy` 플래그 하나여서 씬 전환 때 플래그가 없는 리소스를 전부 해제했다. 같은 경로를 동시에 요청하면 호출마다 핸들을 따로 만들었다.

## 구조

```text
Global.Resource (ResourceManager)
 ├─ resources: 주소별 ResourceBase
 │     Owners: 이 리소스를 소유한 ResourceScope 집합
 │     WhenReady: 같은 리소스의 비동기 대기자가 공유
 ├─ scopes: 활성 Scope 목록
 │     AppScope (앱 수명), 씬 Scope (SceneManager가 교체)
 └─ loadedScenes: Addressables 씬 핸들
Global.Patch (PatchManager) ── 첫 Addressables 호출 전 준비, 다운로드
```

| 구성 요소 | 역할 |
| --- | --- |
| `ResourceManager` | 로드와 조회의 공개 진입점이다. 리소스, 활성 Scope, 씬 Scope와 앱 Scope, 씬 핸들을 관리한다 |
| `ResourceScope` | `IDisposable` 수명 단위다. 해제되면 내부 토큰을 취소해 진행 중인 대기를 끝낸다 |
| `ResourceBase` | 로드 핸들, 결과, 상태, 소유 Scope 집합, 공유 대기를 가진다. `Resource<T>`와 `SpriteAtlasResource`가 상속한다 |
| `PatchManager` | Addressables 예외 핸들러 설정, Firebase 원격 카탈로그 준비, 다운로드 크기 조회와 다운로드를 맡는다. `ResourceManager`보다 먼저 초기화된다 |

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| Scope 선택 | `scope`를 생략하면 현재 씬 Scope에 묶인다. 앱 수명이 필요하면 `Global.Resource.AppScope`를 넘긴다. 해제됐거나 이 매니저가 관리하지 않는 Scope는 `InvalidOperationException`으로 거부한다 |
| 소유 | 같은 주소를 다른 Scope에서 요청하면 같은 리소스에 소유 Scope만 더한다. 마지막 소유 Scope가 해제될 때 핸들을 해제한다 |
| Scope 해제 | `Dispose`는 토큰을 먼저 취소해 대기자와 풀 같은 구독자가 정리하게 한 뒤 리소스를 해제한다. 두 번째 `Dispose`는 무시한다 |
| 실패 | 실패한 리소스는 즉시 목록에서 빠지고 핸들을 해제한다. 공유 대기자 모두에게 최초 예외를 원래 스택 그대로 다시 던지고, 다음 요청은 새로 로드한다 |
| 종료 | 수명 토큰이 취소되면 Scope 생성과 새 로드를 시작하지 않는다. 종료 정리는 씬 핸들을 정리하고 남은 Scope를 모두 해제한다 |

공개 진입점과 `PatchManager`의 초기화 순서는 [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md)의 Patch와 Resource 절에 있다.

## 설계 결정

**씬 전환마다 남길 것을 플래그로 고르지 않고, 소유자가 사라진 리소스만 해제한다.** 씬과 앱이 같은 리소스를 함께 써도 한쪽 해제가 다른 쪽에 영향을 주지 않는다. `ReleaseAll(isAll)`처럼 분기 인자로 해제 범위를 고르는 API는 버렸다.

**실패는 반환값이 아닌 예외로 알린다.** `default`를 반환하면 호출자가 실패를 놓친다. 공유 로드의 실패는 여러 호출자에게 전달되므로 `ExceptionDispatchInfo`로 최초 실패 지점의 스택을 보존한다.

**원격 번들 부팅을 `PatchManager`로 분리한다.** 원격 번들과 다운로드는 Firebase SDK에 의존하므로 에셋 소유권과 변경 이유가 다르다. `PatchManager`를 먼저 초기화해서, 첫 Addressables 호출 전에 기본 예외 핸들러 대신 빈 핸들러를 채운다. 실패는 예외로 경계에서 한 번 보고되므로 작업마다 로그를 남기는 기본 핸들러는 중복 보고가 된다.

**`gs://` 주소는 그대로 두고 나가는 요청의 URL만 바꾼다.** 번들 캐시 키는 요청 시점의 주소로 정해진다. 주소 자체를 다운로드 URL로 바꾸면 같은 번들을 두 번 로드한다. Firebase Storage는 배포용으로 붙인 것이고, 배포 저장소는 S3로 바뀔 수 있다.

**Resources 폴더 로드를 지웠다.** 프로덕션 호출이 없어서 `source` 인자와 출처별 키를 함께 정리했다. 지금은 Addressables 주소 문자열 하나가 키다.

## 대표 코드

Scope 해제다. 취소를 먼저 알린 뒤 리소스를 해제한다. `Client/Assets/Script/Addressable/ResourceScope.cs`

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

`onRelease`가 가리키는 소유 해제다. 소유 Scope가 0개가 된 리소스만 해제한다. `Client/Assets/Script/Managers/ResourceManager.cs`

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

## 이력

- 2026-09-12 `ResourceScope`를 추가하고 `dontDestroy` 플래그 수명을 Scope 소유로 바꿨다. 같은 리소스의 대기를 `WhenReady`로 공유했다([`1006153e`](https://github.com/osy9611/ProjectT/commit/1006153e9c17a6527b1c6491e3defb255bb7e6aa)).
- 2026-09-20 리소스를 타입 계층으로 재구성하고 Firebase 부팅과 다운로드를 `PatchManager`로 분리했다([`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1275e3fb4f9864d67695eecf6137b856c)).
- 2026-10-17 `ResourceBase`의 완료·실패·해제 플래그를 상태 enum 하나로 모았다([`f581900f`](https://github.com/osy9611/ProjectT/commit/f581900f5b9c55d44434e92b8d8e476532d69d9f)).
- 2026-10-18 쓰지 않는 Resources 경로를 지우고, 씬 언로드 실패를 전파하고, `gs://` 매핑을 `WebRequestOverride`로 옮겼다([`9f067f13`](https://github.com/osy9611/ProjectT/commit/9f067f133ac994b23bc584e5355cea401b0bb148), [`fd45944e`](https://github.com/osy9611/ProjectT/commit/fd45944e8236b9b06ac3c26e4dfc7e1ed0909b0e)).

## 검증과 남은 과제

- 검증: 콘솔 테스트 `LifecycleTests`의 `ResourceTests`가 다룬다. 원격 번들 경로는 `RefactoringTests`의 `Downloader`, `FirebaseCache`가 다룬다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)과 [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)에 있다.
- 남은 과제: `ResourceBase`가 실패 콜백으로 매니저 사전을 거꾸로 고치고, 테스트 때문에 남은 공개 멤버가 있다. 닫힌 Scope로의 로드를 거부할지는 정하지 않았다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
