# ResourceManager

`ResourceManager`는 Addressables 에셋을 `ResourceScope` 단위로 소유하고, 소유한 Scope가 모두 해제되면 핸들을 해제한다. 같은 주소는 한 번만 로드한다. 로드가 실패하면 기다리던 호출자는 모두 최초 예외를 원래 스택 그대로 받는다.

세부 규칙은 [구조 문서의 Patch와 Resource](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#patch와-resource)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 실패를 알리지 못하고 수명을 플래그 하나로 정했다

- Project J의 로드 함수는 코루틴이었고, 실패하면 `default`를 반환해서 호출자가 실패를 알 수 없었다.
- 수명을 `DontDestroy` 플래그로만 정해, 씬 전환 때 플래그가 없는 리소스를 전부 해제했다.
- 같은 경로를 동시에 요청하면 호출마다 핸들을 따로 만들었다.

## 리소스는 주소마다 하나이고 소유 Scope 집합으로 수명을 정한다

| 구성 요소 | 책임 |
| --- | --- |
| `ResourceManager` | 로드와 조회의 공개 진입점. 주소별 리소스와 Scope, 씬 핸들을 관리한다 |
| `ResourceScope` | `IDisposable` 수명 단위. 해제되면 내부 토큰을 취소한다 |
| `ResourceBase` | 로드 핸들, 결과, 상태, 소유 Scope 집합(`Owners`), 공유 대기(`WhenReady`)를 가진다 |
| `Resource<T>`, `SpriteAtlasResource` | 에셋 하나와 스프라이트 아틀라스를 로드한다 |
| `PatchManager` | 원격 카탈로그 준비와 다운로드를 맡고 `ResourceManager`보다 먼저 초기화된다 |

## 리소스 로드 시 Scope를 선택하여 공유하고, Scope 해제 시에는 이를 취소한 뒤 소유권을 해제한다.

왼쪽 줄이 정상 흐름이고, 점선으로 이은 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![로드 흐름](images/resourcemanager-1.svg)

![Scope 해제 흐름](images/resourcemanager-2.svg)

## 호출자는 수명에 맞는 Scope를 넘기고 실패를 예외로 받는다

- `scope`를 생략하면 현재 씬 Scope에 묶인다.
- 다른 수명은 `Global.Resource.AppScope`나 직접 `Dispose`할 `CreateScope()` Scope를 넘긴다.
- 한 Scope를 해제해도 같은 리소스에 대한 다른 Scope의 소유는 남는다.
- 호출자 토큰 취소는 그 대기만 끝낸다.
- 잘못된 Scope, 빈 주소, 다른 타입으로 관리 중인 주소는 예외로 거부한다.

## 보존할 리소스를 직접 선택하지 않고, 소유자가 사라진 리소스만 자동으로 해제한다.

- **씬 전환마다 남길 것을 플래그로 고르지 않는다.** 씬과 앱이 같은 리소스를 함께 써도 한쪽 해제가 다른 쪽에 영향을 주지 않는다.
- **실패는 반환값이 아닌 예외로 알린다.** 공유 로드의 실패는 여러 호출자에게 가므로 최초 실패 지점의 스택을 보존한다.
- **원격 번들 부팅을 `PatchManager`로 분리했다.** Firebase SDK 의존은 에셋 소유권과 변경 이유가 다르다.
- **씬 Scope 교체를 공개하지 않는다.** 씬 Scope 풀 정리와 언로드 순서를 `SceneManager`가 맞춰야 한다.

## 소유 해제는 한 함수에 있다

`ResourceManager.ReleaseScope()`는 소유 Scope가 0개가 된 리소스만 해제한다.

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
