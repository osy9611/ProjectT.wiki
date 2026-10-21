# Sound

BGM·FX·UI 2D 채널과 3D 공간 음원을 재생하는 사운드 매니저(`Global.Sound`)다. 채널마다 페이드 소유권을 따로 두고, Master와 카테고리 볼륨을 제공하며, 공간 음원 오브젝트는 [Pool System](https://github.com/osy9611/ProjectT/wiki/Pool-System)에서 대여한다.

## Project J에서 무엇이 문제였나

BGM·FX·UI가 페이드 취소 토큰 하나를 공유해 서로의 페이드를 취소했고, 일반 `Play`가 진행 중인 페이드를 멈추지 않아 페이드가 끝나면 이전 곡이 다시 재생됐다. 페이드는 `Time.deltaTime`으로 진행해 `timeScale`이 0이면 끝나지 않았다. 모든 클립을 자체 캐시에 보관해 앱 종료까지 상주했고, 볼륨 API와 3D 공간 음원이 없었다.

## 구조

```text
Global.Sound (SoundManager)
 ├─ 2D 채널 3개 (eSound: Bgm, FX, UI)
 │     채널마다 AudioSource 1개, 페이드 취소 토큰 1개
 │     볼륨 = Master × 카테고리 × 페이드 배율
 ├─ 3D 공간 음원 슬롯 (SpatialSound[], 기본 32개)
 │     오브젝트는 Global.Pool에서 대여, 끝나면 반납
 └─ 클립 수명
       BGM: 사운드 전용 bgmScope
       FX·UI·공간: 현재 씬 Scope
```

| 구성 요소 | 책임 |
| --- | --- |
| `SoundManager` | 2D 재생 `Play`, `PlayFade`, `StopBgm`, `CurrentBgm`과 3D 재생 `PlayAt`, `StopAllSpatialSounds`, 볼륨·음소거 설정, `Clear` |
| `SpatialSound` | 공간 음원 슬롯 하나의 상태를 담는 private 구조체다 |
| `PoolManager` | 공간 음원 오브젝트의 생성, 대여, 반납, 파괴를 맡는다. `SoundManager`는 재생 상태와 동시 재생 수만 기록한다 |
| `UIClickSound` | 버튼 클릭음을 등록하고 UI 채널로 재생한다 |

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| 작업 허용 | Ready가 아니거나 수명 토큰이 취소되면 `Play`, `PlayFade`는 아무것도 하지 않고 `PlayAt`은 `false`를 반환한다. 정지, 정리, 볼륨 함수는 종료 중에도 쓸 수 있다 |
| 입력 검증 | pitch는 0 초과 3 이하, 위치·거리·볼륨·페이드 시간은 유한값이어야 한다. 위반하면 리소스를 로드하기 전에 `ArgumentOutOfRangeException`을 던진다 |
| 페이드 | 채널마다 페이드 토큰이 따로 있다. `Play`, `StopBgm`, `Clear`는 그 채널의 페이드를 취소하고 배율을 1로 되돌린다. BGM이 아닌 페이드는 씬 Scope 해제에도 취소된다. 시간은 `Time.unscaledDeltaTime`으로 잰다 |
| 3D 재생 | 빈 슬롯이 없으면 클립을 로드하기 전에 `false`를 반환한다. 끝난 음원은 0.1초 간격으로 풀에 반납한다 |
| 씬 전환 | Single 전환은 씬 Scope를 해제하기 전에 `StopAllSpatialSounds()`를 호출해, 공간 음원이 씬 Scope 클립을 놓게 한다 |

진입점 요약은 [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md)의 Sound 절에 있다.

## 설계 결정

**3D 음원 풀을 따로 만들지 않고 `Global.Pool`을 쓴다.** 생성, 보관, 파괴는 `PoolManager`의 기존 계약을 따르고, `SoundManager`는 재생 상태와 동시 재생 한도만 맡는다.

**3D 핸들 API를 지웠다.** 운영 코드는 `PlayAt`과 `StopAllSpatialSounds`만 썼다. 핸들이 없으므로 슬롯 세대 번호도 필요 없고, 3D 계약은 자동 반납과 씬 전환 정지로 줄었다.

**잘못된 입력은 예외로 드러낸다.** 조용히 무시하면 호출 버그가 소리 없음으로만 나타난다. 2D와 3D가 같은 검증 정책을 쓴다. 종료된 매니저는 인자를 검사하지 않고 무시한다.

**2D 재생 진입점을 `Play`, `PlayFade`, `StopBgm`으로 줄였다.** `PlayBgm`, `PlayOneShot` 오버로드와 BGM `restart` 옵션은 버렸다. 같은 BGM을 처음부터 다시 재생하려면 `StopBgm()` 뒤 `Play`한다.

**Unity에서 일어나지 않는 실패에 대한 방어를 지웠다.** `AudioSource`의 `Play`, `Stop`, `Pause`는 사용자 코드를 동기로 호출하지 않는다. 그 롤백 try/catch는 테스트 스텁을 주입해야만 재현됐다.

**일괄 정리의 오류 집계는 남겼다.** `StopAllSpatialSounds`, `Clear`, `OnShutdown`은 음원 하나의 반납이 실패해도 나머지를 정리한다. 집계는 `ErrorCollector.Run`과 `ThrowIfAny` 한 단으로 줄였다.

## 대표 코드

공간 음원 재생이다. `Client/Assets/Script/Managers/SoundManager.cs`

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

`PlayFade`가 채널의 페이드 소유권을 가져가는 부분이다. BGM이 아니면 씬 Scope 토큰에도 연결한다.

```csharp
ResourceScope sceneScope = type == eSound.Bgm ? null : Global.Resource.SceneScope;
// ... 클립 로드, fadeTime <= 0이면 바로 재생

CancelFadeInternal(type, false);
var cancel = sceneScope == null
    ? CancellationTokenSource.CreateLinkedTokenSource(LifetimeToken)
    : CancellationTokenSource.CreateLinkedTokenSource(LifetimeToken, sceneScope.Token);
fadeCancels[(int)type] = cancel;
ExecuteSoundFadeAsync(clip, type, fadeTime, pitch, cancel).Forget(Global.LogException);
```

## 이력

- 2026-09-26 채널별 페이드 소유권, Master·카테고리 볼륨과 음소거, 풀 기반 `PlayAt`을 넣었다([`943f4b74`](https://github.com/osy9611/ProjectT/commit/943f4b7464f347a65c96e5816633fa2b0cfa8c10)).
- 2026-09-27 자체 클립 캐시를 없애고 클립 수명을 BGM Scope와 씬 Scope로 나눴다. 씬 전환 때 공간 음원을 반납하게 했다([`156ecc82`](https://github.com/osy9611/ProjectT/commit/156ecc8287008e77f4b6ee363fa2e0bb34fd3d34)).
- 2026-10-17 2D와 3D의 입력 검증을 한 예외 정책으로 통일했다([`9f2c75c8`](https://github.com/osy9611/ProjectT/commit/9f2c75c847274e408e10b958d6bb5d3074489e2e)).
- 2026-10-18 운영 호출처가 없는 3D 핸들 API를 지우고, 2D 재생 진입점을 `Play`, `PlayFade`, `StopBgm`으로 통합했다([`629557a9`](https://github.com/osy9611/ProjectT/commit/629557a9c1ffb908e462612766cb3decac396516), [`ac604f4a`](https://github.com/osy9611/ProjectT/commit/ac604f4ad81211869294768324c85b81a43d382f)).

## 검증과 남은 과제

- 검증: 콘솔 테스트 `SoundTests`, `RefactoringTests`의 `UISoundTool`과 Unity 테스트 `UISoundToolPrefabEdits`가 다룬다. 실제 오디오 출력은 테스트가 다루지 않는다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)과 [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)에 있다.
- 남은 과제: `SoundManager` 한 클래스에 2D 채널 믹서와 3D 음원 풀이 함께 있고, `SoundTests`는 아직 가짜 `Global`을 쓴다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
