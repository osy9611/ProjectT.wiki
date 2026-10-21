# SceneManager

씬마다 `SceneBase` 컴포넌트와 `ResourceScope`를 묶어 전환하는 씬 매니저다. 전환 단계의 순서와 실패했을 때의 정리 순서를 코드 한 곳에 고정했다.

## Project J에서 무엇이 문제였나

씬 로딩, UI 관리, 플레이어·몬스터 로드 같은 초기화가 한곳에 몰려 있었고, 씬을 바꿔도 이전 씬의 리소스가 해제되지 않아 메모리가 늘었다. 첫 개선판은 `SceneBase` 상속을 도입했지만, 전환 때 `DontDestroy`가 아닌 리소스를 전부 해제할 뿐 씬 단위 소유 개념이 없었다. 씬 정지, 풀 정리, 언로드, 리소스 해제의 순서가 정해져 있지 않았고 실패하면 복구하지 않았다.

## 구조

```mermaid
flowchart LR
    A[입력 차단] --> B[전환 화면 표시]
    B --> C[씬 Stop과 Pool.ClearScope]
    C --> D[임시 위젯과 공간 음원 정리]
    D --> E[임시 씬 활성화 후 이전 씬 언로드]
    E --> F[새 Scope 지정, 이전 Scope 해제, 미사용 에셋 정리]
    F --> G[씬 로드]
    G --> H[SceneBase 추가와 EnterAsync]
    H --> I[전환 화면 숨김과 Activate]
```

| 구성 요소 | 역할 |
| --- | --- |
| `SceneManager` | 전환 진입점 `TransitionAsync`, `Transition`, `UnloadAdditiveAsync`와 조회 `GetScene<T>`, `HasScene<T>`, `CurrentScene`, `IsTransitioning`을 제공한다. 전환 화면과 입력 차단도 맡는다 |
| `SceneEntry` | `SceneManager` 안에서 씬 하나의 컴포넌트, Scope, 씬 핸들, Additive 여부를 묶는다 |
| `SceneBase` | 씬 로직의 기반 컴포넌트다. 수명 토큰과 `ResourceScope`를 받고, 상태는 Created, Entering, Prepared, Active, Stopped 순서로 진행한다 |
| `SceneTransitionView` | 전환 화면을 보이고 숨긴다 |

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| 전환 조건 | 매니저가 Ready이고 전환 중이 아니어야 한다. 씬 경로는 `Global.Table.SceneDataInfos`에서 찾는다 |
| 정지 직후 풀 정리 | 씬 Scope는 언로드 뒤에 해제되므로, 그 사이 그 Scope 풀의 객체가 동작하지 않게 `Stop` 직후 `Global.Pool.ClearScope`를 호출한다 |
| 씬 Scope | Single 전환은 이전 씬 언로드가 끝난 뒤 새 Scope를 씬 Scope로 지정하고 이전 Scope를 해제한다. Additive 씬은 자기 Scope를 갖고 언로드할 때 해제한다 |
| 실패 | 실패하면 이번 전환에서 만든 Scope와 엔트리를 정리한다. 정리 오류가 함께 나면 원래 오류를 첫 번째로 둔 `AggregateException`을 던진다 |
| 조회 | `CurrentScene`, `GetScene<T>`, `HasScene<T>`는 Active인 씬만 본다 |

전환 단계의 세부는 [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md)의 Scene 절에 있다.

## 설계 결정

**이전 씬을 언로드한 뒤에 Scope를 해제한다.** 씬 오브젝트가 살아 있는 동안 원본 에셋이 해제되지 않게 하기 위해서다. 그 사이 풀 객체가 움직이지 않도록 정지 직후 `ClearScope`로 그 Scope의 대여를 막는다.

**씬 오브젝트를 참조하는 UI와 공간 음원은 언로드 전에 정리한다.** Single 전환은 언로드 전에 `Global.UI.ClearTransientWidgets()`와 `Global.Sound.StopAllSpatialSounds()`를 호출한다. 언로드 뒤에 남으면 파괴된 오브젝트나 해제된 클립을 참조한다.

**실패하면 전환 중에 만든 것만 되돌린다.** Single 전환이 로드 전에 실패하면 이전 씬 Scope는 이미 해제됐으므로 빈 Scope를 씬 Scope로 지정해 다음 전환이 쓸 수 있게 한다. 진입이나 활성화에서 실패한 Single 씬은 정지된 엔트리로 남겨, 다음 Single 전환이 언로드와 Scope 해제를 맡는다.

**`SceneBase`에 매니저 기능을 다시 노출하지 않는다.** 씬은 `ResourceScope`와 수명 토큰만 제공한다. 풀과 리소스는 사용 지점에서 `Global.Pool`, `Global.Resource`로 직접 호출한다. 씬 기반 클래스에 전달용 함수를 두는 방식은 버렸다.

## 대표 코드

전환의 세 단계다. `path`가 null이면 이미 로드된 시작 씬을 그대로 쓰고 현재 씬 Scope를 이어받는다. `Client/Assets/Script/Managers/SceneManager.cs`

```csharp
private async UniTask TransitionInternalAsync<T>(string path, LoadSceneMode mode, object[] data) where T : SceneBase
{
    if (mode == LoadSceneMode.Single)
        await StopScenesForSingleAsync();

    var entry = path == null
        ? new SceneEntry { Scope = Global.Resource.SceneScope }
        : await LoadEntryAsync(path, mode);

    await EnterEntryAsync<T>(entry, data);
}
```

씬 정지와 그 Scope의 풀 정리다. 두 단계는 모두 실행하고 오류는 모아서 상위로 던진다.

```csharp
private void StopEntryInternal(SceneEntry entry, ref List<Exception> errors)
{
    if (entry.Scene != null)
        ErrorCollector.Run(ref errors, entry.Scene, scene => scene.Stop());

    ErrorCollector.Run(ref errors, entry.Scope, scope => Global.Pool.ClearScope(scope));
}
```

## 이력

- 2025-04-28 Unity 6의 Addressables 씬 로딩 방식에 맞춰 `SceneData` 테이블에서 씬 경로를 찾게 했다([`d1167faa`](https://github.com/osy9611/ProjectT/commit/d1167faabb739870c1a0771205651510f0be4f54)).
- 2026-09-12 씬마다 Scope를 두고, `SceneBase`에 상태와 수명 토큰을, 실패 시 Scope 정리와 오류 전달을 넣었다([`1006153e`](https://github.com/osy9611/ProjectT/commit/1006153e9c17a6527b1c6491e3defb255bb7e6aa)).
- 2026-10-06 씬 정지 직후 그 Scope의 풀을 정리하는 `StopEntryInternal`을 추가했다([`61799bd4`](https://github.com/osy9611/ProjectT/commit/61799bd49a14800aec579e398f635968dfe5e023)).
- 2026-10-13 전환 처리를 단계별 함수로 나누고 활성 씬을 다시 쓰는 조건을 명시했다([`c0c95bd8`](https://github.com/osy9611/ProjectT/commit/c0c95bd8766e2b0ae6f6791fd32566bb492bc58b)).
- 2026-10-18 버려지던 씬 언로드 실패를 호출 경계까지 전파했다([`4107515f`](https://github.com/osy9611/ProjectT/commit/4107515f374224603836ceb83f00e7c0ddb267ab)).

## 검증과 남은 과제

- 검증: 콘솔 테스트 `LifecycleTests`의 `SceneTests`, `SceneContractTests`와 Unity 테스트 `P0FeatureSample`의 `scene` 검사 그룹이 다룬다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)과 [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)에 있다.
- 남은 과제: 콜백형 `Transition<T>`이 `TransitionAsync`와 함께 공개 진입점을 둘로 만들고, 씬 이름 전환이 테이블 로드를 한 씬 구현에 기대고 있다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
