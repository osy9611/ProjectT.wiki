# Sound

`SoundManager`(`Global.Sound`)는 `eSound`(Bgm, FX, UI)마다 2D 채널과 페이드를 따로 둔다. 3D 공간 음원은 전용 풀에서 대여하고, Single 씬 전환이 씬 Scope를 해제하기 전에 모두 멈춘다.

세부 규칙은 [구조 문서의 Sound](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#sound)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 채널이 페이드 토큰을 공유하고 클립이 앱 종료까지 남았다

- 채널들이 페이드 취소 토큰 하나를 공유해 서로의 페이드를 취소했다.
- 페이드 중 낮아진 `source.volume`이 다음 목표 볼륨으로 남았다.
- 일반 `Play`가 진행 중인 페이드를 멈추지 않아 이전 곡이 다시 재생됐다.
- 모든 클립을 자체 캐시에 앱 종료까지 보관했다.

## 2D 채널 세 개와 풀을 쓰는 공간 음원 슬롯을 한 매니저가 가진다

| 구성 요소 | 책임 |
| --- | --- |
| `SoundManager` | 2D·3D 재생, 볼륨과 음소거, `Clear`의 공개 진입점 |
| `SpatialSound` | 공간 음원 슬롯 하나의 재생 상태를 담는 private 구조체 |
| `PoolManager` | 공간 음원 오브젝트의 생성, 대여, 반납, 파괴 |
| `UIClickSound` | UI 컴포넌트에 클릭음을 등록해 UI 채널로 재생한다 |

## 2D 재생은 검사, 클립 로드, 채널 페이드 교체 순서로 진행하고 공간 음원은 대여부터 반납까지 슬롯이 추적한다

왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다. 점선 테두리 상자는 페이드 중 어느 단계에서든 일어나는 취소다.

![2D 재생 흐름](images/sound-1.svg)

![공간 음원 흐름](images/sound-2.svg)

- `Play`와 `fadeTime`이 0 이하인 `PlayFade`는 페이드 없이 바로 재생한다.

## 호출자는 경로나 클립으로 재생을 요청하고 공간 음원은 결과만 받는다

- `PlayAt`은 재생을 시작했는지만 반환하고, 재생 중인 공간 음원을 제어하는 핸들은 없다.
- 정지, 정리, 볼륨 함수는 종료 중에도 쓸 수 있다.
- pitch, 거리, 유한하지 않은 값 같은 잘못된 인자는 클립을 로드하기 전에 예외로 거부한다.
- 씬이 소유하는 FX·UI·공간 음원 클립은 Single 전환 뒤에 남지 않으므로, 씬을 넘어 이어야 하는 소리는 BGM 채널로 재생한다.

## 공간 음원은 공용 풀에 맡기고 슬롯은 재생 상태만 기록한다

- **3D 음원 풀을 따로 만들지 않고 `Global.Pool`을 쓴다.** `SoundManager`는 재생 상태와 동시 재생 한도만 맡는다.
- **페이드가 끝나거나 취소되면 여전히 채널의 소유자일 때만 배율을 1로 되돌린다.** 뒤에 들어온 요청을 앞선 페이드의 마무리가 덮지 않게 하기 위해서다.
- **완료 검사는 0.1초 주기로 한 번만 훑는다.** 매 프레임 모든 슬롯을 보지 않는다.
- **3D 핸들 API를 지우고 2D 진입점을 `Play`, `PlayFade`, `StopBgm`으로 줄였다.** 운영 코드가 쓰지 않던 API는 계약만 늘렸다.
- **잘못된 입력은 예외로 드러낸다.** 조용히 무시하면 호출 버그가 소리 없음으로만 나타난다.

## 공간 음원은 검사와 회수를 클립 로드보다 먼저 끝낸다

`SoundManager.PlayAt()`은 슬롯이 가득 차면 클립을 로드하기 전에 false를 반환한다.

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
