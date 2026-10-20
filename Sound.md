# Sound

<aside>

BGM·FX·UI 채널 재생에 채널별 페이드 소유권과 Master·카테고리 볼륨을 넣고, 공용 풀 기반 3D 공간 음원 `PlayAt`을 추가했다. 클립 수명은 BGM은 사운드 전용 Scope, 나머지는 씬 Scope로 나눴다. 잘못된 입력은 `ArgumentOutOfRangeException`으로 드러낸다.

</aside>

### 개요

- 채널은 `eSound { Bgm, FX, UI }`이며 채널마다 2D AudioSource 하나와 페이드 취소 토큰 하나를 가진다.
- 2D 공개 재생 API는 `Play`(경로 또는 `AudioClip`), `PlayFade`, `StopBgm`, `CurrentBgm`이다.
- 2D 채널 볼륨 = Master × 카테고리 × 페이드 배율이다. 음소거는 볼륨과 별도 상태로 관리한다.
- 3D 공간 음원은 `PlayAt`(경로 또는 `AudioClip`)으로 재생하고 `bool`을 반환한다. 기본 동시 재생 수는 32이고, 오브젝트는 [Pool System](https://github.com/osy9611/ProjectT/wiki/Pool-System)에서 빌린다. 끝난 음원은 항상 풀에 반환한다.
- 싱글 씬 전환 때 공간 음원을 모두 반환하고, FX·UI 페이드는 씬 Scope 취소에 연결된다.

### 기존 문제

- **페이드 간섭**: BGM·FX·UI가 페이드 취소 토큰 하나를 공유해 서로의 페이드를 취소했다.
- **볼륨 잔존**: 페이드 중 낮아진 `source.volume`을 시작값으로 저장해, 취소 뒤 그 값이 다음 목표 볼륨이 됐다.
- **최신 요청 무시**: 일반 `Play`가 진행 중인 페이드를 멈추지 않아 페이드가 끝나면 이전 곡이 다시 재생됐다.
- **시간 기준**: `Time.deltaTime`으로 진행해 `timeScale = 0`이면 페이드가 끝나지 않았다.
- **클립 수명**: 자체 `audioClips` 캐시와 단일 Scope에 모든 경로 클립을 보관해 앱 종료까지 상주했다.
- **기능 부재**: 볼륨·음소거 API, BGM 정지·조회, 3D 공간 음원이 없었다. 종료 토큰도 확인하지 않았다.

### 현재 구조

| 구성 요소 | 책임 |
| --- | --- |
| `SoundManager` | 2D 채널 재생(`Play/PlayFade/StopBgm/CurrentBgm`), 볼륨·음소거, 3D 공간 음원 슬롯(`PlayAt/StopAllSpatialSounds`), `Clear` |
| `SpatialSound` (private struct) | 슬롯 상태: `Instance`, `Source`, `PooledObject`, `InUse`, `Volume`, `StartFrame` |
| `PoolManager` | 공간 음원 오브젝트 생성·대여·반환·파괴. SoundManager는 대여 중인 객체와 재생 상태만 기록한다 |
| `UIClickSound` | Button·Toggle·EventTrigger 중 한 경로에 클릭음을 등록하고 `Play(..., eSound.UI)`로 재생 |

**공개 API** (`Global.Sound`)

| API | 설명 |
| --- | --- |
| `Play(string path, eSound type = FX, float pitch = 1)` / `Play(AudioClip clip, ...)` | 해당 채널의 페이드를 취소하고 바로 재생한다 |
| `PlayFade(string path, eSound type = FX, float fadeTime = 1, float pitch = 1)` | 현재 소리를 페이드아웃한 뒤 새 클립을 페이드인한다 |
| `StopBgm()` / `CurrentBgm` | BGM 정지와 현재 BGM 클립 |
| `PlayAt(string path 또는 AudioClip clip, Vector3 position, float minDistance = 1, float maxDistance = 30, float volume = 1, float pitch = 1)` | 3D 음원을 재생한다. 재생하지 못하면 `false` |
| `StopAllSpatialSounds()` | 모든 공간 음원을 멈추고 풀에 반환한다 |
| `SpatialVoiceCapacity` / `ActiveSpatialVoiceCount` | 동시 재생 한도(생성자 인자 `spatialVoiceCapacity`, 기본 32)와 재생 중인 수 |
| `SetMasterVolume` / `SetMasterMuted` / `SetCategoryVolume` / `SetCategoryMuted` | 볼륨·음소거 설정. `MasterVolume`, `MasterMuted`, `GetCategoryVolume`, `GetCategoryMuted`로 조회한다 |
| `Clear()` | 공간 음원 반환, 채널 정지, BGM Scope 해제 |

| 수명 | 소유 Scope |
| --- | --- |
| BGM 클립 | 사운드 전용 `bgmScope`. 첫 BGM 로드 때 만들고 `Clear`에서 해제한다. 씬 전환 뒤에도 이어서 재생한다 |
| FX·UI·공간 클립 | ResourceManager 현재 씬 Scope(`scope` 인자를 생략한 `LoadAndGet`) |
| 공간 음원 풀 | 사운드 전용 `spatialPoolScope`. 매니저 종료 시 해제한다 |

### 핵심 계약·흐름

| 항목 | 계약 |
| --- | --- |
| 작업 허용 | Ready가 아니거나 종료 토큰이 취소되면 `Play`·`PlayFade`는 아무것도 하지 않고 `PlayAt`은 `false`를 반환한다. 이 확인이 인자 검사보다 먼저라서 종료된 매니저는 잘못된 인자도 무시한다. 정지·정리·볼륨 함수는 종료 중에도 쓸 수 있다 |
| 입력 검증 | pitch는 0 초과 3 이하, 위치·거리·볼륨·`fadeTime`은 유한값이어야 한다. 3D는 `minDistance > 0`, `maxDistance > minDistance`도 요구한다. 위반하면 리소스를 로드하기 전에 `ArgumentOutOfRangeException`을 던진다. 볼륨은 `Mathf.Clamp01`로 자른다 |
| 빈 입력 | 빈 경로나 null 클립은 재생하지 않는다. `PlayAt`은 `false`를 반환한다 |
| BGM | `Play`로 같은 클립이 재생 중이면 다시 시작하지 않고 pitch만 갱신한다. 처음부터 다시 재생하려면 `StopBgm()` 뒤 `Play`한다. `PlayFade`는 같은 클립도 처음부터 재생한다 |
| FX·UI | 채널 AudioSource의 `PlayOneShot`으로 재생한다. 채널을 공유하므로 겹치는 재생의 pitch를 개별 제어할 수 없다 |
| 페이드 | `fadeTime`은 페이드아웃·페이드인 각 구간의 시간이다. 채널이 재생 중이 아니면 페이드아웃을 건너뛰고, `fadeTime <= 0`이면 바로 재생한다. 새 페이드는 현재 배율을 이어받고, `Play`·`StopBgm`·`Clear`는 해당 채널의 페이드를 취소하고 배율을 1로 되돌린다. `Time.unscaledDeltaTime`으로 진행한다 |
| 페이드 소유권 | 페이드 취소 토큰은 매니저 종료 토큰에 연결되고, BGM이 아니면 씬 Scope 토큰에도 연결된다. 페이드가 끝나거나 취소되면 자신이 아직 그 채널의 소유자일 때만 배율을 1로 되돌린다 |
| 3D 볼륨 | Master × FX 카테고리 × 요청 볼륨이다. 페이드 배율은 적용하지 않는다 |
| 3D 재생 | 검증 뒤 오브젝트가 깨진 음원을 반환하고, 슬롯이 가득 차면 끝난 음원을 먼저 반환한다. 그래도 빈 슬롯이 없으면 클립을 로드하기 전에 `false`를 반환한다. `loadState`가 `Failed`인 클립도 `false`다 |
| 완료 검사 | `OnUpdate`에서 0.1초(unscaled) 주기로 끝났거나 오브젝트가 깨진 음원을 풀에 반환한다. 앱 일시정지, `AudioListener.pause`, 재생 시작 프레임, 로딩 중이거나 언로드된 클립은 판정하지 않는다 |
| 씬 전환 | SceneManager가 Single 전환에서 `ClearTransientWidgets()` 다음에 `StopAllSpatialSounds()`를 호출한다. 씬 Scope 해제 전에 공간 음원이 클립 참조를 놓는다 |
| 정리 | `Clear`는 공간 음원 반환, 채널 페이드 취소·정지, `bgmScope` 해제를 수행하고 볼륨 설정은 유지한다. 오류는 목록 하나에 모아 마지막에 한 번 던진다. `OnShutdown`은 같은 정리 뒤 `spatialPoolScope`를 해제한다 |

### 주요 코드

채널별 페이드와 씬 Scope 연결 (`Client/Assets/Script/Managers/SoundManager.cs`)

```csharp
public void PlayFade(string path, eSound type = eSound.FX, float fadeTime = 1.0f, float pitch = 1.0f)
{
    if (!CanAcceptWorkInternal())
        return;

    ValidateFiniteInternal(fadeTime, nameof(fadeTime));
    ValidatePitchInternal(pitch);

    ResourceScope sceneScope = type == eSound.Bgm ? null : Global.Resource.SceneScope;
    AudioClip clip = LoadClipInternal(path, type);
    if (!CanAcceptWorkInternal() || clip == null || sceneScope != null && sceneScope.Token.IsCancellationRequested)
        return;

    if (fadeTime <= 0f)
    {
        PlayImmediateInternal(clip, type, pitch);
        return;
    }

    CancelFadeInternal(type, false);
    var cancel = sceneScope == null
        ? CancellationTokenSource.CreateLinkedTokenSource(LifetimeToken)
        : CancellationTokenSource.CreateLinkedTokenSource(LifetimeToken, sceneScope.Token);
    fadeCancels[(int)type] = cancel;
    ExecuteSoundFadeAsync(clip, type, fadeTime, pitch, cancel).Forget(Global.LogException);
}
```

공간 음원 재생 (`Client/Assets/Script/Managers/SoundManager.cs`)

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

private bool SpawnSpatialInternal(AudioClip clip, Vector3 position, float minDistance, float maxDistance, float volume, float pitch)
{
    // ... 빈 슬롯 탐색, 없으면 false

    GameObject instance = Global.Pool.Get(spatialOriginal, RootObject, spatialPoolScope);
    AudioSource source = instance.GetComponent<AudioSource>();
    // ... 위치·거리·pitch·clip 설정

    spatialSounds[index] = new SpatialSound
    {
        Instance = instance,
        Source = source,
        PooledObject = instance.GetComponent<PooledObject>(),
        InUse = true,
        Volume = volume,
        StartFrame = Time.frameCount
    };

    ActiveSpatialVoiceCount++;
    ApplySpatialVolumeInternal(index);
    source.Play();
    return true;
}
```

슬롯 반환 (`Client/Assets/Script/Managers/SoundManager.cs`)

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

### 리팩토링 기록

| 커밋 | 내용 |
| --- | --- |
| [`943f4b74`](https://github.com/osy9611/ProjectT/commit/943f4b7464f347a65c96e5816633fa2b0cfa8c10) | 채널별 페이드 소유권, Master·카테고리 볼륨과 음소거, `PlayBgm/StopBgm/CurrentBgm`, `PlayAt`과 공용 풀 통합, `UIClickSound` 이벤트 등록 정리, `UISoundTool` 프리팹 편집 수명 정리 (이후 변경: `PlayBgm` 삭제 [`ac604f4a`](https://github.com/osy9611/ProjectT/commit/ac604f4ad81211869294768324c85b81a43d382f)) |
| [`156ecc82`](https://github.com/osy9611/ProjectT/commit/156ecc8287008e77f4b6ee363fa2e0bb34fd3d34) | `SpatialSoundHandle`과 제어 API, 0.1초 완료 검사 주기를 추가했다. R3(슬롯 해제 중복 통합) 후 병렬 배열 10개를 `SpatialSound` 구조체 배열로 합쳤다. 자체 클립 캐시를 없애고 BGM/씬 Scope로 클립 수명을 나눴으며, 씬 전환 시 공간 음원을 반환하고 FX·UI 페이드를 씬 Scope 취소에 연결했다 (이후 변경: 핸들과 제어 API 삭제 [`629557a9`](https://github.com/osy9611/ProjectT/commit/629557a9c1ffb908e462612766cb3decac396516)) |
| [`9f2c75c8`](https://github.com/osy9611/ProjectT/commit/9f2c75c847274e408e10b958d6bb5d3074489e2e) | 2D·3D 입력 검증을 하나의 예외 정책으로 통일했다. non-finite 값과 (0, 3] 밖 pitch는 `ArgumentOutOfRangeException`이고, 볼륨 클램프는 `ToVolumeInternal` 한 곳에서 한다. `TryGetSource`, `NormalizePitch`를 지웠다. 테스트는 [`f4353172`](https://github.com/osy9611/ProjectT/commit/f43531721d374c54609a6221b06bdf5ae01200aa) |
| [`629557a9`](https://github.com/osy9611/ProjectT/commit/629557a9c1ffb908e462612766cb3decac396516) | 운영 호출처가 없는 `SpatialSoundHandle`, `SpawnAt`, 핸들 API 7개, `SpatialSound`의 `AutoRelease·Paused·Finished·Generation`을 지웠다. 3D 음원 계약은 자동 반환과 씬 전환 정지로 줄었다 |
| [`8c0eaf8e`](https://github.com/osy9611/ProjectT/commit/8c0eaf8e66a82bd451a405831fb1b672dce03f84) | `OnShutdown`·`Clear`의 정리 오류를 목록 하나에 모아 한 번만 던진다. `AggregateException` 중첩이 3단에서 1단으로 줄었다 |
| [`8b8103a6`](https://github.com/osy9611/ProjectT/commit/8b8103a63a97e34b4c637b28c9a882d1620d51c6) | `UIClickSound`의 새 작업 허용 판단을 `Global.IsReady`로 바꿨다 |
| [`460e0ff6`](https://github.com/osy9611/ProjectT/commit/460e0ff6fa0e9af1bc6872ca243eb94889531226), [`ac604f4a`](https://github.com/osy9611/ProjectT/commit/ac604f4ad81211869294768324c85b81a43d382f) | 2D 재생 진입점을 `Play(path 또는 clip)`·`PlayFade`·`StopBgm`으로 통합했다. `PlayBgm`·`PlayOneShot` 오버로드와 BGM `restart` 옵션을 지웠다. `Play`는 pitch를 로드 전에 검증한다(460e0ff6이 먼저 실패하는 단언을 추가) |

**결정과 이유**
- **3D 음원 풀을 자체 구현하지 않고 `Global.Pool`에 통합했다.** 생성·보관·파괴는 PoolManager의 기존 계약을 쓰고, SoundManager는 재생 상태와 동시 재생 한도만 맡는다.
- **3D 핸들 API를 지웠다.** 운영 코드는 `PlayAt`과 `StopAllSpatialSounds`만 썼다. 핸들이 없으므로 슬롯 세대 번호도 필요 없다.
- **잘못된 입력은 예외로 드러낸다.** 조용히 무시하면 호출 버그가 소리 없음으로만 나타난다. 종료된 매니저는 인자를 검사하지 않고 무시한다.
- **같은 BGM 재시작은 `StopBgm()` 뒤 `Play`로 한다.** `restart` 옵션 대신 공개 진입점을 줄였다.
- **Unity에서 발생하지 않는 실패에 대한 방어를 제거했다.** `AudioSource.Play/Stop/Pause`는 사용자 코드를 동기 호출하지 않는다. 해당 롤백 try/catch는 테스트 스텁 주입으로만 재현됐다.
- **유지: `StopAllSpatialSounds`, `Clear`, `OnShutdown`의 오류 집계.** 한 반환이 실패해도 나머지를 정리한다. 집계는 `ErrorCollector.Run`과 `ThrowIfAny` 1단으로 줄였다.
- **해결: pitch 정책 통일.** 2D·3D가 같은 pitch 범위를 검증한다(`9f2c75c8`). FX·UI가 채널 AudioSource를 공유해 겹치는 재생의 pitch를 개별 제어할 수 없는 제약은 남아 있다.

### 검증

실행 방법과 전체 기준선은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

| 대상 | 현재 기준선 |
| --- | --- |
| `Tools/SoundTests` | 43/43. 채널·페이드, 공간 음원 슬롯·완료 검사·풀 복구, 2D·3D 입력 정책, 클립 Scope와 씬 교체, `UIClickSound`. 실제 `SoundManager`·`PoolManager`·`GameObjectPool`·`PooledObject`·`UIClickSound` 소스를 컴파일하고 `Global`과 엔진은 스텁으로 대체 |
| `Tools/run-tests.ps1` | 10 test runs 통과(기록값) |

### 남은 과제

자세한 내용은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)의 "UI와 Sound"와 "보류 결정과 알려진 위험"에 있다.

- `SoundManager.cs` 629줄 한 클래스에 2D 채널 믹서와 3D 음원 풀이 함께 있다.
- `UIClickSound`: `clickSoundType`은 실제로 Addressable 경로이고, 경로를 비울 때 `"None"` 문자열을 쓴다. 이름 변경은 직렬화 필드 변경이다.
- `SoundTests`가 가짜 `Global`을 쓴다. 실물 Global 전환이 남았다.
- 보류(21 StopAllSpatialSounds 집계): 오류 집계를 1단으로 줄이고 유지했다.
- 실제 오디오 출력과 Play Mode는 미검증이다. Play Mode 프로브에 Sound 단계가 없다.
