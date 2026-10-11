# Sound

<aside>

BGM·FX·UI 채널 재생에 채널별 페이드 소유권과 Master·카테고리 볼륨을 넣고, 공용 풀 기반 3D 공간 음원과 세대 번호가 있는 핸들을 추가했다. 클립 수명은 BGM은 사운드 전용 Scope, 나머지는 씬 Scope로 나눴다.

</aside>

### 개요

- 채널은 `eSound { Bgm, FX, UI }`이며 채널마다 AudioSource 하나와 페이드 취소 토큰 하나를 가진다.
- 최종 볼륨 = Master × 카테고리 × 페이드 배율. 음소거는 볼륨과 별도 상태로 관리한다.
- 공간 음원은 `PlayAt`(재생만) 또는 `SpawnAt`(핸들 반환)으로 재생한다. 기본 동시 재생 수는 32이고, 오브젝트는 [Pool System](https://github.com/osy9611/ProjectT/wiki/Pool-System)에서 빌린다.
- 핸들(`SpatialSoundHandle`)은 슬롯 번호와 세대 번호를 가진다. 슬롯이 재사용되면 이전 핸들은 무효가 된다.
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
| `SoundManager` | 채널 재생(`Play/PlayBgm/PlayOneShot/PlayFade/StopBgm`), 볼륨·음소거, 공간 음원 슬롯과 핸들 제어, `Clear` |
| `SpatialSound` (private struct) | 슬롯 상태: 인스턴스·AudioSource·`PooledObject`·사용 중·자동 반환·일시정지·완료·세대·볼륨·시작 프레임 |
| `PoolManager` | 공간 음원 오브젝트 생성·대여·반환·파괴. SoundManager는 대여 중인 객체와 재생 상태만 기록한다 |
| `UIClickSound` | Button·Toggle·EventTrigger 중 한 경로에 클릭음을 등록하고 UI 채널로 재생 |

| 수명 | 소유 Scope |
| --- | --- |
| BGM 클립 | 사운드 전용 `bgmScope` (씬 전환 뒤에도 이어서 재생) |
| FX·UI·공간 클립 | ResourceManager 현재 씬 Scope |
| 공간 음원 풀 | 사운드 전용 `spatialPoolScope` (매니저 종료 시 해제) |

### 핵심 계약·흐름

| 항목 | 계약 |
| --- | --- |
| 작업 허용 | Ready가 아니거나 종료 토큰이 취소되면 새 재생·로드를 시작하지 않는다. 정지·정리 함수는 종료 중에도 쓸 수 있다 |
| BGM | 같은 클립이 재생 중이면 다시 시작하지 않고 pitch만 갱신한다. `restart: true`면 처음부터 재생한다 |
| 페이드 | `fadeTime`은 페이드아웃·페이드인 각 구간의 시간이다. 새 페이드는 현재 배율을 이어받고, 일반 재생·정지·`Clear`는 해당 채널의 페이드를 취소한다. `Time.unscaledDeltaTime`으로 진행한다 |
| 공간 음원 대여 | 입력값(위치·거리·볼륨·pitch)이 유효하지 않거나 슬롯이 가득 차면 로드·생성 전에 거절하고 기본 핸들을 반환한다 |
| 완료 검사 | 0.1초 주기로 끝난 음원을 찾는다. `autoRelease`면 풀에 반환하고, 아니면 완료 상태로 두어 `Restart`할 수 있다. 앱 일시정지와 시작 프레임에는 판정하지 않는다 |
| 핸들 | `IsValid/Pause/Resume/SetLoop/Stop/Release/Restart`는 세대가 맞을 때만 동작하고 bool로 결과를 알린다 |
| 씬 전환 | SceneManager가 UI 정리 다음에 `StopAllSpatialSounds()`를 호출한다. 씬 Scope 해제 전에 공간 음원이 클립 참조를 놓는다 |
| 정리 | `Clear`는 공간 음원 반환, 채널 정지, BGM Scope 해제를 수행하고 볼륨 설정은 유지한다. 여러 소유 객체 정리는 오류를 모아 마지막에 전달한다 |

### 주요 코드

채널별 페이드와 씬 Scope 연결 (`Client/Assets/Script/Managers/SoundManager.cs`)

```csharp
public void PlayFade(string path, eSound type = eSound.FX, float fadeTime = 1.0f, float pitch = 1.0f)
{
    if (!CanStartPlayback() || !TryGetSource(type, out _) || !IsFinite(fadeTime))
        return;

    ResourceScope sceneScope = type == eSound.Bgm ? null : Global.Resource.SceneScope;
    AudioClip clip = LoadClipInternal(path, type, sceneScope);
    if (!CanStartPlayback() || clip == null || sceneScope != null && sceneScope.Token.IsCancellationRequested)
        return;

    if (fadeTime <= 0f)
    {
        CancelFadeInternal(type, true);
        PlayInternal(clip, type, pitch, false);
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

공간 음원 대여와 세대 번호 (`Client/Assets/Script/Managers/SoundManager.cs`)

```csharp
private SpatialSoundHandle SpawnSpatialInternal(AudioClip clip, Vector3 position, float minDistance, float maxDistance, float volume, float pitch, bool loop, bool autoRelease)
{
    // ... 빈 슬롯 탐색

    GameObject instance = Global.Pool.Get(spatialOriginal, RootObject, spatialPoolScope);
    AudioSource source = instance.GetComponent<AudioSource>();
    // ... 위치·거리·pitch·loop·clip 설정

    long generation = spatialSounds[index].Generation + 1;
    spatialSounds[index] = new SpatialSound
    {
        Instance = instance,
        Source = source,
        PooledObject = instance.GetComponent<PooledObject>(),
        InUse = true,
        AutoRelease = autoRelease,
        Generation = generation,
        Volume = Mathf.Clamp01(volume),
        StartFrame = Time.frameCount
    };

    ActiveSpatialVoiceCount++;
    ApplySpatialVolumeInternal(index);
    source.Play();
    return new SpatialSoundHandle(spatialManagerId, index, generation);
}
```

슬롯 반환 (`Client/Assets/Script/Managers/SoundManager.cs`)

```csharp
private void ReturnSpatialInternal(int index)
{
    SpatialSound voice = spatialSounds[index];
    if (!voice.InUse)
        return;

    spatialSounds[index] = new SpatialSound { Generation = voice.Generation };
    ActiveSpatialVoiceCount--;
    if (ActiveSpatialVoiceCount == 0)
        spatialVoiceCheckElapsed = 0f;

    if (voice.Source != null)
    {
        voice.Source.Stop();
        voice.Source.clip = null;
        voice.Source.pitch = 1f;
        voice.Source.loop = false;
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
| [`943f4b74`](https://github.com/osy9611/ProjectT/commit/943f4b7464f347a65c96e5816633fa2b0cfa8c10) | 채널별 페이드 소유권, Master·카테고리 볼륨과 음소거, `PlayBgm/StopBgm/CurrentBgm`, `PlayAt`과 공용 풀 통합, `UIClickSound` 이벤트 등록 정리, `UISoundTool` 프리팹 편집 수명 정리 |
| [`156ecc82`](https://github.com/osy9611/ProjectT/commit/156ecc8287008e77f4b6ee363fa2e0bb34fd3d34) | `SpatialSoundHandle`과 제어 API, 0.1초 완료 검사 주기를 추가했다. R3(슬롯 해제 중복 통합) 후 병렬 배열 10개를 `SpatialSound` 구조체 배열로 합쳤다. 자체 클립 캐시를 없애고 BGM/씬 Scope로 클립 수명을 나눴으며, 씬 전환 시 공간 음원을 반환하고 FX·UI 페이드를 씬 Scope 취소에 연결했다 |

**결정과 이유**
- **3D 음원 풀을 자체 구현하지 않고 `Global.Pool`에 통합했다.** 생성·보관·파괴는 PoolManager의 기존 계약을 쓰고, SoundManager는 재생 상태와 동시 재생 한도만 맡는다.
- **반환된 슬롯은 세대 번호만 남긴다.** 슬롯 상태를 추가할 때 고칠 곳이 구조체 하나로 줄고, 이전 핸들이 새 음원을 제어하지 못한다.
- **Unity에서 발생하지 않는 실패에 대한 방어를 제거했다.** `AudioSource.Play/Stop/Pause`는 사용자 코드를 동기 호출하지 않는다. 해당 롤백 try/catch는 테스트 스텁 주입으로만 재현됐다.
- **유지: `StopAllSpatialSounds`, `Clear`, `OnShutdown`의 오류 집계.** 여러 소유 객체 정리에서 한 반환 콜백이 실패해도 나머지를 정리한다.
- **기각: BGM·FX·공간음을 별도 매니저로 분리.** 줄 수만으로 나누지 않는다. 재생·페이드·볼륨 함수는 이미 분리돼 있다.
- **보류: pitch 정책 통일.** 동작 변경이라 범위에서 제외했다. FX·UI는 채널 AudioSource를 공유하므로 겹치는 재생의 pitch를 개별 제어할 수 없다.

### 검증

| 대상 | 결과 (기록값) |
| --- | --- |
| `Tools/SoundTests` | 52/52 (씬 페이드 수명 수정 전 50/52). 실제 `SoundManager`·`PoolManager`·`GameObjectPool`·`PooledObject`·`UIClickSound` 소스를 컴파일하고 `UniTask.Yield`를 수동 프레임 스케줄러에 연결 |
| R3 | 원본·수정본 각각 31/31 |
| Unity 참조 컴파일 | 런타임·에디터 어셈블리 통과 |

### 남은 과제

- 실제 오디오 출력과 Play Mode 파괴 프레임·콜백 순서 미검증
- pitch 정책 통일(동작 변경)
- GC 할당량 미측정
