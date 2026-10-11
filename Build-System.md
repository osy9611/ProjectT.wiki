# Build System

<aside>

Jenkins에서 호출하는 Unity 배치 빌드 파이프라인이다. Project J의 단순 Jenkins 빌드에 Firebase용 Addressables 빌드·업로드를 더했고, 리팩토링(R5)과 결함 수정으로 업로드 완료 대기, 실패 전달, 종료 코드, 버전 적용을 갖췄다.

</aside>

### 개요

| 항목 | 내용 |
| --- | --- |
| 진입점 | `build.ps1` → Unity `-executeMethod ProjectT.Build.BuildMgr.PreBuild` |
| 흐름 | 인자 검증 → 버전 적용 → Addressables 빌드 → Firebase 업로드 → 플레이어 빌드 → 로컬 산출물 삭제 |
| 인자 | `-BUILD_TARGET`(Android / iOS / StandaloneWindows), `-BUILD_VERSION`, `-BUILD_NUMBER` |
| 실패 전달 | 어느 단계든 실패하면 이후 단계를 멈추고 `Exit(1)`. 성공은 `Exit(0)` |

### 전체적인 Build 과정

<p align=><img src="https://github.com/user-attachments/assets/2a578a1d-e41f-4e1f-a702-04669b5a919d" width="50%" height="50%"></p>

### 기존 문제

Project J에서는 Jenkins로 Unity 빌드만 간단히 구현했다. Project T에서 Addressables·Firebase 업로드를 추가한 뒤 분석해 보니 빌드 실패가 호출자(CI)에게 전달되지 않았다.

| # | 문제 | 영향 |
| --- | --- | --- |
| D1·D2 | 업로드 람다가 `ContinueWith` Task를 반환해 `Task<Task>`가 됐다. `WhenAll`이 바깥 Task만 기다렸고, 실패는 로그만 남겼다 | 업로드가 끝나기 전에 빌드와 로컬 삭제가 진행됐다 |
| D3 | iOS가 `StartBuild`를 호출하지 않았고 경로도 `test.apk`였다 | iOS 빌드 불가 |
| D4 | `BuildReport` 실패를 로그만 남겼다 | 실패해도 삭제까지 진행 |
| D5 | `async void` 진입점에 `EditorApplication.Exit`가 없었다 | `-quit`를 주면 첫 await에서 종료, 안 주면 끝나지 않음. 종료 코드 없음 |
| D6 | 값이 빠진 인자는 `IndexOutOfRangeException`, 타깃 생략 시 `NoTarget`으로 서버 루트에 업로드 | 잘못된 위치에 업로드 |
| D8 | `-BUILD_VERSION`이 업로드 경로에만 쓰였다 | 앱 버전과 번들 경로 불일치 가능 |

구조 면에서는 `PreBuild`와 `TestBuild`가 업로드 이후 흐름을 중복했고, `PreBuild`에 인자 파싱이 섞여 있었다.

### 현재 구조

| 구성 요소 | 역할 |
| --- | --- |
| `Tools/Build/build.ps1` | Jenkins Slave 실행 스크립트. 인자 사전 검증, `-buildTarget`으로 에디터 플랫폼 지정, Unity 종료 코드 전달 |
| `BuildMgr` | CLI 진입점(`PreBuild`), 인자 검증, 버전 적용, 단계 시간 로그, 플랫폼별 플레이어 빌드, 메뉴 빌드 |
| `AddressableBuild` | Firebase 프로필·빌더 설정 후 Clean + `BuildPlayerContent` |
| `FirebaseUploader` / `UploadData` | 원격 카탈로그 빌드 경로의 파일을 `{플랫폼}/{버전}`에 업로드, 완료 후 로컬 폴더 삭제 |

### 핵심 계약·흐름

```text
build.ps1 (Target/Version/BuildNumber 검증)
└─ Unity -batchmode -buildTarget <플랫폼> -executeMethod BuildMgr.PreBuild
   ├─ TryReadCommandLineInternal   실패 → Exit(1), 외부 작업 없음
   ├─ ApplyVersionInternal         bundleVersion, versionCode/buildNumber
   ├─ AddressableBuild.Build
   └─ UploadAndBuildInternalAsync
      ├─ FirebaseUploader.UploadFiles   모든 파일 완료까지 await, 실패 시 예외
      ├─ Build → StartBuild             Succeeded가 아니면 BuildFailedException
      ├─ PostBuild                      (빈 함수)
      └─ DeleteFiles                    성공했을 때만 도달
```

- **Firebase 업로드 경로**
  - Firebase 주소는 gs:// 형식이라 Unity가 지원하지 않는 URL이다. Addressables 빌드 파일을 올리려면 별도 우회가 필요하다.
  - 우회 툴은 아래 링크를 적용했다.<br/>
    [RobinBird Studios / Libraries / Unity Plugins / Firebase Tools · GitLab](https://gitlab.com/robinbird-studios/libraries/unity-plugins/firebase-tools)
  - `FireBaseBuild` 프로필과 `BuildScriptFirebaseMode` 빌더를 활성화한 뒤 빌드한다.
- **`-quit`를 쓰지 않는다.** `PreBuild`가 async라서 `-quit`를 주면 첫 await에서 에디터가 종료된다. 대신 `PreBuild`가 `EditorApplication.Exit`로 직접 끝낸다.
- **`-buildTarget` 지정**: Addressables는 활성 타깃 기준으로 빌드되므로 에디터를 요청한 플랫폼으로 띄워야 다른 플랫폼 번들이 올라가지 않는다.
- **오류 보고는 CLI 경계 한 곳**: catch는 `PreBuild`에만 있고 `Debug.LogException` 한 번 후 `Exit(1)`이다. 배치 빌드에서는 런타임 ErrorReporter가 초기화되지 않으므로 `Global.LogException`을 쓰지 않는다.
- **버전 일원화**: 같은 `-BUILD_VERSION`이 앱 버전과 업로드 경로에 쓰인다. Addressables 카탈로그 이름도 `bundleVersion`을 따른다(`catalog_{버전}`).
- 메뉴 빌드(`Build/AOS`, `Build/IOS`, `Build/EXE`)는 Exit하지 않는다.

### 주요 코드

**CLI 진입점** — `Client/Assets/Script/Build/Editor/BuildMgr.cs`

```csharp
//-executeMethod는 async 완료를 기다리지 않으므로 -quit 없이 실행하고 여기서 종료 코드를 남긴다.
public static async void PreBuild()
{
    int exitCode = 1;
    try
    {
        if (TryReadCommandLineInternal(out BuildTarget buildTarget, out string buildVersion, out int buildNumber))
        {
            ApplyVersionInternal(buildVersion, buildNumber);

            Debug.Log("Start Addressable Build");
            System.Diagnostics.Stopwatch timer = System.Diagnostics.Stopwatch.StartNew();

            //Addressable FireBase 빌드
            await AddressableBuild.Build();

            LogElapsedInternal("Addressable Build", timer);
            Debug.Log("End Addressable Build");
            Debug.Log("Start Upload Addressabe");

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

**인자 검증과 버전 적용** — `Client/Assets/Script/Build/Editor/BuildMgr.cs`

```csharp
    // ... -BUILD_TARGET / -BUILD_VERSION / -BUILD_NUMBER 파싱
    if (buildTarget != BuildTarget.Android && buildTarget != BuildTarget.iOS && buildTarget != BuildTarget.StandaloneWindows)
    {
        Debug.LogError($"Build Target Is Not Supported : {buildTarget}");
        return false;
    }

    if (string.IsNullOrEmpty(buildVersion) || buildNumber <= 0)
    {
        Debug.LogError($"Build Version Or Number Is Missing : {buildVersion} / {buildNumber}");
        return false;
    }

    return true;
}

private static void ApplyVersionInternal(string buildVersion, int buildNumber)
{
    PlayerSettings.bundleVersion = buildVersion;
    PlayerSettings.Android.bundleVersionCode = buildNumber;
    PlayerSettings.iOS.buildNumber = buildNumber.ToString();
    Debug.Log($"Build Version {buildVersion} ({buildNumber})");
}
```

**업로드 완료 대기와 실패 전파** — `Client/Assets/Script/Server/Firebase/Editor/FirebaseUploader.cs`

```csharp
public async System.Threading.Tasks.Task UploadFiles()
{
    storage = FirebaseStorage.DefaultInstance;
    storageRef = storage.GetReferenceFromUrl(uploadData.URL);

    Debug.Log($"Upload File Count {uploadData.FilePaths.Length}");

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

        Debug.Log($"{fileName} upload completed successfully.");
    });

    await Task.WhenAll(uploadTasks);

    Debug.Log("All uploads completed successfully.");
}
```

### 리팩토링 기록

**R5 — 순수 리팩토링** ([`cb178d5b`](https://github.com/osy9611/ProjectT/commit/cb178d5b1f7af5f1559939e69092de370098e69f))

- `TryReadCommandLineInternal`: 인자 파싱을 분리했다. 당시 동작(잘못된 타깃 로그 후 중단, 값 누락 예외, 중복 인자는 마지막 값)을 그대로 뒀다.
- `UploadAndBuildInternalAsync`: `TestBuild`와 `PreBuild`에 중복되던 업로드 → 빌드 → PostBuild → 삭제 흐름을 하나로 합쳤다.
- 같은 클래스의 private 함수 두 개로 끝냈다. 새 클래스·인터페이스·설정 에셋은 만들지 않았다. 이득은 중복 약 15줄로 작지만, 이후 결함 수정을 한 곳에만 넣을 수 있게 했다.
- 기각: Task → UniTask 일괄 변환. Editor·Firebase 외부 API 경계라 Task를 유지했다.

**빌드 결함 수정 — 동작 변경, 리팩토링과 별개** ([`399f82c3`](https://github.com/osy9611/ProjectT/commit/399f82c33366cde5e7802224da4a6338e24f1314))

| # | 변경 |
| --- | --- |
| D1·D2 | 각 파일의 `PutFileAsync`를 await. 실패하면 원래 예외가 전파되어 빌드·삭제를 하지 않는다 |
| D3 | iOS `StartBuild` 호출, 출력은 Xcode 프로젝트 폴더 `Builds/IOS` |
| D4 | `Succeeded`가 아니면 `BuildFailedException` |
| D5 | `PreBuild`가 `Exit(0/1)`로 종료. catch는 이 경계 한 곳 |
| D6 | 미지원 타깃·빈 버전·잘못된 빌드 번호를 외부 작업 전에 거부 |
| D8 | `ApplyVersionInternal`로 앱 버전과 빌드 번호 적용, 카탈로그 버전을 `bundleVersion`으로 설정 |
| — | `build.ps1` 추가, 단계별 소요 시간 로그, `TestBuild` 메뉴 제거 |

- 변경된 ProjectSettings는 되돌리지 않는다. Jenkins Job이 checkout할 때 정리한다.

### 검증

`Tools/RefactoringTests` (기록값). 실제 BuildMgr·FirebaseUploader 소스를 .NET에서 컴파일하고, Addressables·Firebase·BuildPipeline·Exit는 호출을 기록하는 대체물로 바꿔 실행했다.

| 항목 | 결과 |
| --- | --- |
| R5 전후 비교 | 시나리오 17개를 포함한 TRACE 19줄 동일 |
| 빌드 흐름(`run-build.ps1`) | 흐름 6개, 인자 12개 통과. 이전 코드에서는 실패해 동작 변경 확인 |
| 업로드(`run-upload.ps1`) | 완료·대기·실패 3개 통과. 원본은 업로드 대기에서 실패 |
| Unity 참조 컴파일 | Assembly-CSharp, Assembly-CSharp-Editor 통과 |
| `build.ps1` | 가짜 Unity로 인자 전달, `-buildTarget` 매핑, 종료 코드 전달, 잘못된 Target 거부 확인 |

### 남은 과제

- 미검증: 실제 Unity 배치 빌드, Firebase 업로드, Addressables 빌드, Jenkins Slave 실행
- D7 Addressables 빌드 결과 미확인
- PostBuild(빌드 결과 업로드) 미구현
- Dev/Live 프로필, Android 서명 환경변수, Crashlytics 심볼 업로드
