# Sound

`SoundManager`(`Global.Sound`)는 `eSound`(Bgm, FX, UI)마다 2D `AudioSource` 채널을 하나씩 두고, 채널마다 페이드를 따로 소유해 한 채널의 재생과 정지가 다른 채널의 페이드를 끊지 않는다. 3D 공간 음원은 초기화 때 만든 전용 풀에서 대여해 재생하고, 끝난 음원은 0.1초 간격으로 반납한다. 공간 음원과 FX·UI 클립은 씬 Scope 클립을 쓰므로 Single 씬 전환이 씬 Scope를 해제하기 전에 모두 멈춘다.

이 페이지는 사운드 재생의 설계 이유와 호출자가 알아야 할 계약을 요약한다. 공개 진입점, 같은 BGM 처리, 페이드 시간, 3D 볼륨, 완료 검사 제외 조건, `Clear`와 공간 음원 풀 수명의 상세 문서는 [구조 문서의 Sound](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#sound)다. 공간 음원 오브젝트의 대여와 반납은 [Pool System](https://github.com/osy9611/ProjectT/wiki/Pool-System)의 계약을 따른다.

## 이전 구조는 채널이 페이드 토큰을 공유하고 클립이 앱 종료까지 남았다

- BGM·FX·UI가 페이드 취소 토큰 하나를 공유해, 한 채널의 페이드가 다른 채널의 페이드를 취소했다.
- 페이드 중 낮아진 `source.volume`을 다음 페이드의 시작값으로 저장해, 취소 뒤 그 값이 목표 볼륨으로 남았다.
- 일반 `Play`가 진행 중인 페이드를 멈추지 않아, 페이드가 끝나면 이전 요청의 곡이 다시 재생됐다.
- 페이드를 `Time.deltaTime`으로 진행해 `timeScale`이 0이면 끝나지 않았다.
- 모든 클립을 자체 `audioClips` 캐시와 Scope 하나에 보관해 앱 종료까지 남았다.
- 볼륨·음소거 API, BGM 정지·조회, 3D 공간 음원이 없었고, 매니저 종료 뒤의 새 요청도 막지 않았다.

## 2D 채널 세 개와 풀을 쓰는 공간 음원 슬롯을 한 매니저가 가진다

| 구성 요소 | 책임 |
| --- | --- |
| `SoundManager` | 2D 재생(`Play`, `PlayFade`, `StopBgm`, `CurrentBgm`), 3D 재생(`PlayAt`, `StopAllSpatialSounds`), Master·카테고리 볼륨과 음소거, `Clear`를 맡는다 |
| `SpatialSound` | `SoundManager`의 private 구조체다. 공간 음원 슬롯 하나의 인스턴스, `AudioSource`, `PooledObject`, 사용 여부, 요청 볼륨, 재생 시작 프레임을 담는다 |
| `PoolManager` | 공간 음원 오브젝트의 생성, 대여, 반납, 파괴를 맡는다. `SoundManager`는 대여 중인 음원의 재생 상태와 동시 재생 수만 기록한다 |
| `UIClickSound` | `Toggle`, `Button`, `EventTrigger` 중 한 경로에 클릭음을 등록하고 `Play`로 UI 채널에 재생한다 |

수명이 다른 리소스는 Scope를 나눠 소유한다.

| 리소스 | 소유 Scope | 해제 시점 |
| --- | --- | --- |
| BGM 클립 | 사운드 전용 `bgmScope`. 첫 BGM 로드 때 만든다 | `Clear`, 매니저 종료 |
| FX·UI 클립, 경로로 재생한 공간 음원 클립 | `ResourceManager`의 현재 씬 Scope | 씬 Scope 교체 |
| 공간 음원 풀 | 초기화 때 만든 전용 `spatialPoolScope` | 매니저 종료(`OnShutdown`) |

채널 볼륨은 Master × 카테고리 × 페이드 배율이고, 음소거는 볼륨과 따로 둔다. 공간 음원 볼륨은 Master × FX 카테고리 × 요청 볼륨이며 페이드 배율은 적용하지 않는다.

## 2D 재생은 검사, 클립 로드, 채널 페이드 교체 순서로 진행하고 공간 음원은 대여부터 반납까지 슬롯이 추적한다

아래 그림은 `SoundManager` 코드의 호출 순서대로 그렸다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패하거나 중단됐을 때의 결과다. 각 상자 아래 줄의 꼬리표는 검증 절 표의 꼬리표 열과 같고, 그 단계나 분기를 검사하는 시나리오를 가리킨다.

첫 그림은 2D 채널의 `PlayFade`다. 점선 테두리 상자는 페이드아웃과 페이드인 어느 단계에서든 일어나는 취소다.

![2D 재생은 검사, 클립 로드, 채널 페이드 교체 순서로 진행하고 공간 음원은 대여부터 반납까지 슬롯이 추적한다 1](images/sound-1.svg)

두 번째 그림은 공간 음원의 초기화부터 매니저 종료까지다.

![2D 재생은 검사, 클립 로드, 채널 페이드 교체 순서로 진행하고 공간 음원은 대여부터 반납까지 슬롯이 추적한다 2](images/sound-2.svg)

그림에 담지 않은 조건은 다음과 같다.

- `Play`는 첫 그림에서 페이드 단계 없이 채널의 페이드를 취소하고 바로 재생한다. `fadeTime`이 0 이하인 `PlayFade`도 같다. 클립이 null이면 기존 페이드를 건드리지 않는다.
- BGM 페이드는 수명 토큰에만 연결되므로 씬 Scope가 바뀌어도 이어진다(`bgm-fade`). 매니저가 종료되면 모든 페이드가 취소된다.
- 클립 로드가 실패하면 `ResourceManager`의 예외가 호출자에게 전파된다.
- 완료 검사는 앱 일시정지, `AudioListener.pause`, 재생을 시작한 프레임, 로딩 중이거나 언로드된 클립을 끝났다고 판정하지 않는다. 진행 중인 공간 음원이 없으면 주기를 세지 않는다.
- `Clear`는 공간 음원을 반납하고 채널을 정지한 뒤 BGM Scope를 해제하며, 볼륨 설정과 공간 음원 풀은 남긴다(`clear-order`, `clear-throw`).

## 호출자는 경로나 클립으로 재생을 요청하고 공간 음원은 결과만 받는다

- 2D 재생은 `Play(path 또는 clip, type, pitch)`와 `PlayFade(path, type, fadeTime, pitch)`로, BGM 정지는 `StopBgm()`으로 요청한다. 재생 중인 BGM은 `CurrentBgm`으로 조회한다.
- `Play`로 재생 중인 BGM과 같은 클립을 다시 요청하면 처음부터 재생하지 않고 pitch만 바꾼다. 처음부터 다시 재생하려면 `StopBgm()` 뒤에 `Play`하거나 `PlayFade`를 쓴다.
- FX와 UI는 채널의 `AudioSource` 하나에 `PlayOneShot`으로 겹쳐 재생하므로, 겹친 재생의 pitch를 하나씩 조절할 수 없다.
- 3D 재생은 `PlayAt(path 또는 clip, position, minDistance, maxDistance, volume, pitch)`로 요청한다. 반환값은 재생을 시작했는지뿐이고, 재생 중인 공간 음원을 하나씩 제어하는 핸들은 없다. 동시 재생 수는 생성자 인자 `spatialVoiceCapacity`(기본 32)다.
- 매니저가 Ready가 아니거나 수명 토큰이 취소되면 `Play`, `PlayFade`는 아무것도 하지 않고 `PlayAt`은 false를 반환한다. 이때는 인자를 검사하지 않는다. 정지, 정리, 볼륨 함수는 종료 중에도 쓸 수 있다.
- pitch는 0 초과 3 이하, 위치·거리·볼륨·`fadeTime`은 유한값, `minDistance`는 양수, `maxDistance`는 `minDistance`보다 커야 한다. 어기면 클립을 로드하기 전에 `ArgumentOutOfRangeException`을 던진다. 범위 밖의 유한한 볼륨은 0과 1 사이로 자른다.
- 볼륨은 `SetMasterVolume`·`SetMasterMuted`와 카테고리별 `SetCategoryVolume`·`SetCategoryMuted`로 조절한다.
- 씬이 소유하는 FX·UI·공간 음원 클립은 Single 전환 뒤에 남지 않는다. 씬을 넘어 이어야 하는 소리는 BGM 채널로 재생한다.

같은 BGM 처리, 페이드 시간, 3D 볼륨, 완료 검사 제외 조건의 세부는 [구조 문서의 Sound](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#sound)를 따른다.

## 공간 음원은 공용 풀에 맡기고 슬롯은 재생 상태만 기록한다

- **3D 음원 풀을 따로 만들지 않고 `Global.Pool`을 쓴다.** 생성, 보관, 파괴는 `PoolManager`의 기존 계약을 따르고, `SoundManager`는 재생 상태와 동시 재생 한도만 맡는다. 풀은 전용 Scope에 두어, 매니저 종료 때 그 Scope만 해제하면 다른 풀을 건드리지 않고 사운드 풀이 사라진다.
- **채널마다 페이드 토큰과 배율을 따로 둔다.** 새 페이드는 진행 중이던 페이드의 현재 배율에서 시작하고, 끝나거나 취소되면 그 페이드가 여전히 채널의 소유자일 때만 배율을 1로 되돌린다. 그래서 뒤에 들어온 요청을 앞선 페이드의 마무리가 덮지 않는다.
- **클립 수명을 채널 수명에 맞춘다.** 자체 클립 캐시를 버리고, 씬을 넘어 이어지는 BGM만 사운드 전용 Scope에, 나머지는 씬 Scope에 둔다. FX·UI 페이드는 씬 Scope 토큰에도 연결해, 해제된 클립으로 페이드인하지 않게 했다.
- **공간 음원은 씬 Scope를 해제하기 전에 멈춘다.** `SceneManager`가 Single 전환에서 이전 씬을 정지하고 임시 위젯을 정리한 다음 `StopAllSpatialSounds()`를 부른다. Additive 전환은 주 씬이 남으므로 부르지 않는다.
- **완료 검사는 주기를 두고 한 번만 훑는다.** 매 프레임 모든 슬롯을 보지 않고 `Time.unscaledDeltaTime`으로 0.1초를 센다. 긴 프레임 뒤에도 밀린 검사를 몰아서 하지 않는다. 슬롯이 가득 찬 요청은 클립을 로드하기 전에 끝난 음원을 먼저 회수한다.
- **외부에서 풀이 비워져도 재생이 복구된다.** `PoolManager.Clear`로 소유 풀이 없어진 음원은 반납하지 않고 슬롯만 비운 뒤, 다음 재생 요청이 새로 대여한다.
- **3D 핸들 API를 지웠다.** 운영 코드는 `PlayAt`과 `StopAllSpatialSounds`만 썼다. 핸들이 없으므로 슬롯 세대 번호도 지웠고, 3D 계약은 자동 반납과 씬 전환 정지로 줄었다.
- **2D 재생 진입점을 `Play`, `PlayFade`, `StopBgm`으로 줄였다.** `PlayBgm`, `PlayOneShot` 오버로드와 BGM `restart` 옵션은 버렸다.
- **잘못된 입력은 예외로 드러낸다.** 조용히 무시하면 호출 버그가 소리 없음으로만 나타난다. 2D와 3D가 같은 pitch·볼륨 검증을 쓴다.
- **Unity에서 일어나지 않는 실패에 대한 방어를 지웠다.** `AudioSource`의 `Play`, `Stop`, `Pause`는 사용자 코드를 동기로 호출하지 않는다. 그 롤백 try/catch는 테스트 스텁을 주입해야만 재현됐다.
- **일괄 정리의 오류 집계는 남겼다.** `StopAllSpatialSounds`, `Clear`, `OnShutdown`은 음원 하나의 반납이 실패해도 나머지를 정리하고, 모은 예외를 `ErrorCollector.ThrowIfAny`로 한 번 던진다.
- **BGM·FX·공간 음원을 별도 매니저로 나누지 않았다.** 재생, 페이드, 볼륨 함수가 이미 나뉘어 있어 줄 수만으로 나눌 이유가 없다.

## SoundTests가 채널 페이드, 공간 음원 풀, 씬 교체 정리를 검사한다

콘솔 테스트 `SoundTests`는 제품의 `SoundManager`, `PoolManager`, `ManagerBase`, 풀 클래스, `ResourceScope`, `ErrorCollector`, `UIClickSound`를 그대로 컴파일하고, Unity 오디오 타입과 리소스 로더, `Global`을 가짜로 바꿔 실행한다. `UniTask.Yield`는 수동 프레임 스케줄러에 연결해 페이드의 프레임별 상태를 검사한다. 주요 시나리오는 다음과 같다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `canceled` | `Canceled lifetime rejects cached direct and path playback` | 수명 토큰이 취소되면 경로와 클립 재생을 모두 거부한다 |
| `stopped-ignore` | `Stopped manager ignores invalid arguments` | 종료된 매니저는 잘못된 인자도 예외 없이 무시한다 |
| `invalid` | `Invalid requests preserve an existing fade` | 유한하지 않은 `fadeTime`은 로드 전에 거부되고, 잘못된 요청이 진행 중인 페이드를 바꾸지 않는다 |
| `pitch` | `2D and 3D playback apply one pitch policy` | 2D와 3D가 같은 pitch 검증을 쓴다 |
| `clip-scope` | `BGM clips use the sound scope while other channels use the scene scope` | BGM 클립은 사운드 Scope에, 나머지는 씬 Scope에 로드한다 |
| `channel-local` | `Fade replacement is channel-local` | 한 채널의 페이드 교체가 다른 채널의 페이드를 끊지 않는다 |
| `keep-gain` | `Same-channel fade replacement preserves current gain` | 같은 채널의 새 페이드가 현재 배율에서 시작한다 |
| `unscaled` | `Fade advances with unscaled time` | 페이드가 `timeScale`과 무관하게 진행한다 |
| `same-bgm` | `Same BGM keeps playing until StopBgm` | 같은 BGM을 `Play`하면 이어서 재생하고, `StopBgm` 뒤에는 처음부터 재생한다 |
| `volume` | `Volume and mute changes survive fades and clear` | 볼륨과 음소거가 페이드와 `Clear` 뒤에도 유지된다 |
| `latest` | `Latest direct play wins over an in-flight fade` | 페이드 중 들어온 `Play`가 이기고 끝난 페이드가 이전 곡을 되살리지 않는다 |
| `stop-cancel` | `Stop and clear prevent pending fades from resuming` | `StopBgm`과 `Clear`가 진행 중인 페이드를 다시 재생하지 못하게 한다 |
| `scene-fade` | `Scene replacement cancels pending FX and UI fades with a shared live clip` | 씬 Scope 교체가 대기 중인 FX·UI 페이드를 취소한다 |
| `scene-restore` | `Scene replacement restores a started fade without restarting playback` | 이미 시작한 페이드는 재생을 다시 시작하지 않고 배율만 되돌린다 |
| `released-clip` | `A scene clip released during fade-out is not played` | 페이드아웃 중 해제된 씬 클립은 재생하지 않는다 |
| `new-scene-fade` | `A new scene fade survives the old fade completion` | 이전 페이드의 마무리가 새 씬의 페이드를 덮지 않는다 |
| `bgm-fade` | `BGM fade continues across scene replacement` | BGM 페이드는 씬 Scope 교체 뒤에도 이어진다 |
| `prewarm` | `Spatial voices are prewarmed reset and reused` | 초기화 때 음원을 미리 만들고, 반납한 음원을 초기화해 다시 쓴다 |
| `pool-isolation` | `Sound pool scope release preserves unrelated pools` | 사운드 풀 Scope 해제가 다른 풀을 지우지 않는다 |
| `stopped-spatial` | `Stopped manager rejects spatial playback` | 종료된 매니저는 로드 없이 `PlayAt`에 false를 반환한다 |
| `spatial-invalid` | `Spatial validation rejects invalid requests before loading` | 잘못된 위치·거리는 로드 전에 거부되고, 범위 밖 볼륨은 자른다 |
| `volume-policy` | `2D settings and 3D playback apply one volume policy` | 2D 볼륨 설정과 3D 재생이 같은 볼륨 검증을 쓴다 |
| `reclaim` | `Full spatial pool reclaims completed voices before loading` | 가득 찬 풀은 로드 전에 끝난 음원을 회수한다 |
| `reclaim-pause` | `Capacity reclamation honors listener and app pause` | 일시정지 중에는 가득 찬 풀도 음원을 회수하지 않는다 |
| `pool-clear` | `External pool clear is detected and playback recovers` | 외부에서 풀을 비운 뒤 재생이 새 대여로 복구된다 |
| `deferred-clear` | `Deferred pool destruction is repaired by same-frame playback` | 파괴가 지연된 같은 프레임에도 재생이 복구된다 |
| `capacity` | `Spatial capacity rejects before resource loading` | 빈 슬롯이 없으면 클립을 로드하기 전에 거부한다 |
| `spatial-volume` | `Spatial volume follows master and FX without fade gain` | 공간 음원 볼륨에 Master와 FX 카테고리만 적용한다 |
| `polling` | `Spatial polling uses unscaled intervals and skips inactive periods` | 완료 검사는 unscaled 0.1초 주기이고 음원이 없을 때는 세지 않는다 |
| `completion` | `Spatial completion respects frame load and pause state` | 시작 프레임, 로딩 중인 클립, 일시정지 중에는 끝났다고 판정하지 않는다 |
| `long-frame` | `A long frame performs one spatial inspection without catch-up scans` | 긴 프레임 뒤에도 검사를 한 번만 한다 |
| `scene-stop` | `scenes: only single transitions clear transient widgets and spatial sounds` | Single 전환에서만 공간 음원을 멈춘다. `LifecycleTests`의 `SceneTests`에 있다 |
| `return-slot` | `Spatial return clears metadata and tolerates repeated stop` | 반납이 슬롯을 비우고, 거듭 멈춰도 반납이 한 번만 일어난다 |
| `polling-reset` | `Stopping all voices resets the next polling interval` | 모두 멈추면 다음 검사 주기를 처음부터 센다 |
| `clear-order` | `Clear stops playback before releasing its scope` | `Clear`가 재생을 멈춘 뒤 BGM Scope를 해제한다 |
| `clear-throw` | `Clear detaches a scope even when release throws` | Scope 해제가 실패해도 `Clear`가 그 Scope를 떼어 낸다 |
| `spatial-clear` | `Spatial clear stops before scope release` | `Clear`가 공간 음원을 멈춘 뒤 Scope를 해제한다 |
| `failed-return` | `A failed return stays borrowed until shutdown without stopping remaining sound cleanup` | 반납에 실패한 음원은 종료 때까지 대여된 채 남고 나머지 정리는 계속된다 |
| `destroy-order` | `Shutdown destroys pooled copies before the sound template` | 종료 때 풀의 복사본을 원본보다 먼저 파괴한다 |

`UIClickSound`의 등록과 정리는 같은 프로젝트의 `UI registration is idempotent and disable preserves outsiders` 등 네 시나리오가, 에디터 도구 `UISoundTool`은 콘솔 테스트 `RefactoringTests/UISoundTool`과 Unity 테스트 `RefactoringProbeTests.UISoundToolPrefabEdits`가 검사한다. 실제 오디오 출력과 Unity의 파괴 프레임 순서는 테스트가 다루지 않는다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 공간 음원 재생과 반납은 각각 한 함수에 있다

`SoundManager.PlayAt()`은 검사와 회수를 클립 로드보다 먼저 끝낸다.

```csharp
public bool PlayAt(string path, Vector3 position, float minDistance = 1f, float maxDistance = 30f, float volume = 1f, float pitch = 1f)
{
    if (!CanAcceptWorkInternal())
        return false;

    ValidateSpatialInternal(position, minDistance, maxDistance, pitch);
    volume = ToVolumeInternal(volume);
    ReleaseSpatialVoicesBeforePlaybackInternal();
    if (ActiveSpatialVoiceCount >= spatialSounds.Length)
        return false;

    AudioClip clip = LoadClipInternal(path, eSound.FX);
    return SpawnSpatialInternal(clip, position, minDistance, maxDistance, volume, pitch);
}
```

`SoundManager.PlayFade()`는 채널의 이전 페이드를 취소하고, BGM이 아니면 새 페이드를 씬 Scope 토큰에도 연결한다.

```csharp
ResourceScope sceneScope = type == eSound.Bgm ? null : Global.Resource.SceneScope;
// ... 클립 로드, fadeTime이 0 이하이면 바로 재생

CancelFadeInternal(type, false);
var cancel = sceneScope == null
    ? CancellationTokenSource.CreateLinkedTokenSource(LifetimeToken)
    : CancellationTokenSource.CreateLinkedTokenSource(LifetimeToken, sceneScope.Token);
fadeCancels[(int)type] = cancel;
ExecuteSoundFadeAsync(clip, type, fadeTime, pitch, cancel).Forget(Global.LogException);
```

`SoundManager.ReturnSpatialInternal()`은 슬롯을 먼저 비우고 음원을 초기화한 뒤, 소유 풀이 남아 있을 때만 반납한다.

```csharp
private void ReturnSpatialInternal(int index)
{
    SpatialSound voice = spatialSounds[index];
    if (!voice.InUse)
        return;

    spatialSounds[index] = default;
    ActiveSpatialVoiceCount--;
    if (ActiveSpatialVoiceCount == 0)
        spatialVoiceCheckElapsed = 0f;

    if (voice.Source != null)
    {
        voice.Source.Stop();
        voice.Source.clip = null;
        voice.Source.pitch = 1f;
        voice.Source.volume = 0f;
    }

    // 외부에서 풀을 비우면 Owner가 해제된 객체가 파괴 전까지 남아 있으므로 반환하지 않는다.
    if (voice.PooledObject != null && voice.PooledObject.Owner != null)
        Global.Pool.Return(voice.Instance);
}
```
