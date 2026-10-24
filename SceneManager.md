# SceneManager

`SceneManager`는 씬마다 `SceneBase`와 `ResourceScope`를 묶어 한 번에 하나씩 전환한다. 전환 중에는 입력을 막고, 이전 씬의 Scope는 언로드가 끝난 뒤에 해제한다.

세부 규칙은 [구조 문서의 Scene](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#scene)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 씬 단위 소유가 없었다

- 전환할 때 `DontDestroy`가 아닌 리소스를 전부 해제했다.
- 정지, 풀 정리, 언로드의 순서가 정해져 있지 않았다.
- `OnEnter(float progress, ...)`, `SubScenes`처럼 쓰지 않는 진입점이 남아 있었다.

## 씬마다 SceneBase와 ResourceScope를 SceneEntry 하나로 묶는다

| 구성 요소 | 책임 |
| --- | --- |
| `SceneManager` | 전환과 조회의 공개 진입점. 전환 화면과 입력 차단을 맡는다 |
| `SceneEntry` | 씬 컴포넌트, 씬 Scope, Addressables 씬 핸들을 묶는 내부 클래스 |
| `SceneBase` | 씬 로직의 기반 컴포넌트. 씬 Scope와 씬 수명 토큰을 받는다 |
| `SceneTransitionView` | 전환 중에 보이는 페이드 화면 |

![SceneBase 상태](images/scenemanager-1.svg)

## Single 전환은 정지, 언로드, Scope 교체, 로드, 진입 순서로 진행한다

왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![Single 전환 흐름](images/scenemanager-2.svg)

- Additive 전환은 이전 씬을 건드리지 않고 자기 Scope로 로드한다.
- 이미 로드된 시작 씬을 첫 전환 대상으로 쓰면 로드를 건너뛰고 현재 씬 Scope를 이어받는다.

## 호출자는 전환을 하나씩 요청하고 Active인 씬만 조회한다

- 전환은 `TransitionAsync<T>(resourceName, mode, data)`로, Additive 씬 언로드는 `UnloadAdditiveAsync<T>`로 요청한다. `resourceName`은 `SceneData` 테이블 키다.
- 전환 중에 들어온 요청은 `InvalidOperationException`으로 거부되고, 현재 씬은 그대로 남는다.
- `CurrentScene`과 `GetScene<T>`는 Active인 씬만 반환한다.
- 씬의 비동기 작업은 `LifetimeToken`으로 취소한다.
- 씬 수명의 리소스와 Actor는 씬 Scope로 로드하고 대여한다.

## 소유는 씬 Scope로 정하고 해제는 언로드 뒤로 미룬다

- **언로드가 끝난 뒤 Scope를 해제한다.** 씬 오브젝트가 쓰는 에셋이 먼저 사라지지 않게 하기 위해서다.
- **그 사이 씬 Scope 풀은 정지 직후 닫는다.** 언로드를 기다리는 동안 풀의 Actor가 입력과 프레임 처리를 계속하지 않게 한다.
- **실패하면 이번 전환에서 만든 것만 되돌린다.** 진입에 실패한 씬은 다음 Single 전환이 정리한다.
- **`SceneBase`에 매니저 기능을 다시 노출하지 않는다.** 풀과 리소스는 사용 지점에서 `Global`로 호출한다.

## 전환 단계는 한 함수에서 차례로 부른다

`SceneManager.TransitionInternalAsync()`는 Single 정지, 로드, 진입을 차례로 부른다.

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
