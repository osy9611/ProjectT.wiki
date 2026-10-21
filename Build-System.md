# Build System

Jenkins가 호출하는 Unity 배치 빌드 파이프라인이다. 인자 하나로 플랫폼을 고르고, Addressables 빌드와 업로드, 플레이어 빌드를 한 번에 실행하며, 실패를 종료 코드로 CI에 돌려준다.

## Project J에서 무엇이 문제였나

Project J는 Jenkins로 Unity 플레이어만 빌드했다. Project T에서 Addressables 빌드와 Firebase 업로드를 더한 뒤 확인해 보니 실패가 CI에 전달되지 않았다. 업로드가 끝나기 전에 빌드와 로컬 삭제가 진행됐고, 빌드가 실패해도 종료 코드가 없었으며, iOS는 빌드되지 않았다.

## 구조

![빌드 과정](https://github.com/user-attachments/assets/2a578a1d-e41f-4e1f-a702-04669b5a919d)

| 구성 요소 | 역할 |
| --- | --- |
| `Jenkinsfile` | 저장소 루트의 파이프라인이다. `unity` 라벨 에이전트에서 `build.ps1`을 실행하고, 로그는 항상, 산출물은 성공 때만 보관한다 |
| `Tools/Build/build.ps1` | `-Target`, `-Version`, `-BuildNumber`를 검사하고 Unity를 요청한 플랫폼으로 띄운 뒤 Unity의 종료 코드로 끝난다 |
| `BuildMgr` | CI 진입점 `PreBuild`, 인자 검증, 버전 적용, 플랫폼별 플레이어 빌드, 에디터 메뉴 빌드 |
| `AddressableBuild` | Firebase 프로필과 빌더를 설정하고 `CleanPlayerContent` 뒤 `BuildPlayerContent`를 실행한다 |
| `FirebaseUploader` | 원격 카탈로그 빌드 폴더의 파일을 `{플랫폼}/{버전}` 경로에 올린다 |

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| 단계 순서 | 인자 검증, 버전 적용, Addressables 빌드, 업로드, 플레이어 빌드, 로컬 번들 삭제 순서로 진행한다 |
| 실패 | 어느 단계든 예외가 나면 이후 단계를 실행하지 않고 `EditorApplication.Exit(1)`로 끝난다. 성공하면 `Exit(0)`이다 |
| 입력 검증 | 지원하지 않는 타깃, 빈 버전, 잘못된 빌드 번호는 외부 작업 전에 거부한다 |
| 버전 | `-BUILD_VERSION` 하나가 앱 버전, 업로드 경로, 카탈로그 버전에 함께 쓰인다 |

단계별 세부와 피해야 할 변경은 [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md)의 빌드 절에 있다.

## 설계 결정

**`PreBuild`가 종료 코드를 직접 남긴다.** `-executeMethod`는 async 함수의 완료를 기다리지 않는다. `-quit`를 주면 첫 await에서 에디터가 꺼지고, 주지 않으면 끝나지 않는다. 그래서 `-quit` 없이 실행하고 `PreBuild`가 끝에서 `EditorApplication.Exit`를 호출한다.

**catch는 CLI 경계 한 곳에만 둔다.** 단계 안에서는 예외를 잡지 않고 `PreBuild`에서 `Debug.LogException`으로 한 번 기록한다. 배치 빌드에서는 런타임 `ErrorReporter`가 초기화되지 않으므로 `Global.LogException`을 쓰지 않는다. 버린 대안은 업로드 실패를 로그만 남기고 다음 단계로 넘어가던 이전 방식이다.

**Firebase 설정이 없으면 대체하지 않고 실패한다.** 설정 에셋, `FireBaseBuild` 프로필, Firebase 빌더 중 하나라도 없으면 `BuildFailedException`을 던진다. 이전 프로필이나 빌더로 대체하는 방식은 Firebase용이 아닌 번들을 올릴 수 있어 버렸다.

**Addressables는 플레이어 빌드에 맡기지 않고 명시적으로 빌드한다.** `m_BuildAddressablesWithPlayerBuild`가 0이다. 빌드 여부를 개인 Preferences에 맡기면 머신마다 결과가 달라진다.

**타깃은 명령줄 인자 하나로 고른다.** 타깃과 환경 조합마다 진입점 메서드를 만드는 방식은 버렸다. `build.ps1`은 에디터를 요청한 플랫폼으로 띄운다. Addressables가 활성 타깃 기준으로 빌드되기 때문이다.

**`Task`를 UniTask로 바꾸지 않았다.** 빌드 코드는 Editor와 Firebase SDK의 외부 API 경계라서 `Task`를 유지했다.

## 대표 코드

CI 진입점이다. 로그와 시간 측정 줄은 생략했다. `Client/Assets/Script/Build/Editor/BuildMgr.cs`

```csharp
public static async void PreBuild()
{
    int exitCode = 1;
    try
    {
        if (TryReadCommandLineInternal(out BuildTarget buildTarget, out string buildVersion, out int buildNumber))
        {
            ApplyVersionInternal(buildVersion, buildNumber);
            await AddressableBuild.Build();
            await UploadAndBuildInternalAsync(buildTarget, buildVersion);
            exitCode = 0;
        }
    }
    catch (Exception e)
    {
        Debug.LogException(e);
    }

    EditorApplication.Exit(exitCode);
}
```

업로드는 파일마다 `PutFileAsync`를 await하고 전부 기다린다. 하나라도 실패하면 원래 예외가 `PreBuild`까지 전파된다. 완료 로그는 생략했다. `Client/Assets/Script/Server/Firebase/Editor/FirebaseUploader.cs`

```csharp
var uploadTasks = uploadData.FilePaths.Select(async filePath =>
{
    string fileName = System.IO.Path.GetFileName(filePath);
    StorageReference targetRef = storageRef.Child($"{uploadData.ServerFolderPath}/{fileName}");
    var newMetaData = new MetadataChange();

    await targetRef.PutFileAsync(filePath, newMetaData, new StorageProgress<UploadState>
        (state =>
        {
            Debug.Log($"{fileName} - Progress : {state.BytesTransferred} of {state.TotalByteCount} bytes transferred.");
        }));
});

await Task.WhenAll(uploadTasks);
```

## 이력

- 2026-10-11 인자 파싱을 `TryReadCommandLineInternal`로 분리하고, 두 진입점에 중복되던 업로드 이후 흐름을 `UploadAndBuildInternalAsync`로 합쳤다([`cb178d5b`](https://github.com/osy9611/ProjectT/commit/cb178d5b1f7af5f1559939e69092de370098e69f)).
- 2026-10-11 업로드 완료 대기, iOS 빌드, `BuildReport` 실패 전달, 종료 코드, 인자 검증, 버전 적용을 고치고 `build.ps1`을 추가했다([`399f82c3`](https://github.com/osy9611/ProjectT/commit/399f82c33366cde5e7802224da4a6338e24f1314)).
- 2026-10-17 `Jenkinsfile`을 추적하고, 인자 바인딩 실패가 성공으로 끝나지 않게 `$ErrorActionPreference = 'Stop'`을 앞에 뒀다([`e898da60`](https://github.com/osy9611/ProjectT/commit/e898da60d4a2eed455fd7cd34969b70856f44bb6)).
- 2026-10-17 Addressables 설정이 없거나 빌드 결과에 오류가 있으면 실패하게 했다([`eecc92fe`](https://github.com/osy9611/ProjectT/commit/eecc92fed569f441d23506b640623b1c1a81a9f2)).

## 검증과 남은 과제

- 검증: 콘솔 테스트 `run-build.ps1`이 `BuildMgr`·`AddressableBuild`의 단계 순서, 인자 경우, 종료 코드를, `UploadFlow`가 업로드 대기와 실패 전달을 대체물로 확인한다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)과 [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)에 있다.
- 남은 과제: 메뉴 빌드 세 벌의 중복, `Build/OnlyAddressable`의 메인 스레드 `task.Wait()`, 세 곳에 반복된 설정 경로가 남아 있다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
