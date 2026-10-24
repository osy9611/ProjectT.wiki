# Build System

Jenkins 빌드 한 번은 Unity를 요청한 타깃으로 띄워 Addressables 빌드, Firebase 업로드, 플레이어 빌드를 차례로 실행한다. 어느 단계든 실패하면 그 뒤 단계를 실행하지 않고 Unity가 종료 코드 1로 끝나며, `build.ps1`과 Jenkins가 그 코드를 그대로 받는다.

이 페이지는 빌드 파이프라인의 설계 이유와 빌드를 돌리는 사람이 알아야 할 계약을 요약한다. 단계 순서, 인자, `build.ps1`과 `Jenkinsfile`의 정본은 [구조 문서의 빌드](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#빌드)이고, 버린 방식의 정본은 [구조 문서의 빌드 흐름에서 버린 방식](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#빌드-흐름에서-버린-방식)이다.

## 이전 구조는 업로드와 빌드의 실패가 CI에 전달되지 않았다

Project J는 Jenkins로 Unity 플레이어만 빌드했다. Project T에서 Addressables 빌드와 Firebase 업로드를 더한 뒤 확인해 보니 다음 문제가 있었다.

- 업로드 람다가 `ContinueWith` Task를 반환해 `Task<Task>`가 됐고, `WhenAll`은 바깥 Task만 기다렸다. 업로드가 끝나기 전에 플레이어 빌드와 로컬 삭제가 진행됐고, 업로드 실패는 로그만 남았다.
- 플레이어 빌드의 `BuildReport` 실패를 로그만 남겨, 빌드가 실패해도 로컬 삭제까지 진행했다.
- `async void` 진입점이 `EditorApplication.Exit`를 호출하지 않았다. `-quit`를 주면 첫 await에서 에디터가 꺼졌고, 주지 않으면 끝나지 않았다. 어느 쪽이든 종료 코드가 없었다.
- iOS는 플레이어 빌드를 호출하지 않았고, 출력 경로도 `test.apk`였다.
- 값이 빠진 인자는 처리되지 않은 예외가 됐고, 타깃을 빠뜨리면 `NoTarget`으로 서버 루트에 업로드했다.
- `-BUILD_VERSION`이 업로드 경로에만 쓰여 앱 버전과 번들 경로가 어긋날 수 있었다.
- CI 진입점과 테스트 빌드 메뉴가 업로드 이후 흐름을 따로 갖고 있어, 고칠 곳이 두 군데였다.

## Jenkinsfile, build.ps1, BuildMgr.PreBuild가 차례로 빌드를 넘겨받는다

| 구성 요소 | 책임 |
| --- | --- |
| `Jenkinsfile` | 저장소 루트의 파이프라인이다. `unity` 라벨 에이전트에서 Git LFS와 함께 checkout하고 `build.ps1`을 실행한다. 로그는 항상, 플레이어 산출물은 성공 때만 보관한다 |
| `Tools/Build/build.ps1` | `-Target`, `-Version`, `-BuildNumber`를 검사하고 Unity를 요청한 타깃으로 `-batchmode` 실행한다. Unity의 종료를 기다려 그 종료 코드로 끝난다 |
| `BuildMgr` | CI 진입점 `PreBuild`, 명령줄 인자 검증, 버전 적용, 단계 시간 로그, 플랫폼별 플레이어 빌드, 에디터 메뉴 빌드를 맡는다 |
| `AddressableBuild` | `FireBaseBuild` 프로필과 `BuildScriptFirebaseMode` 빌더를 활성화하고 `CleanPlayerContent` 뒤 `BuildPlayerContent`를 실행한다 |
| `FireStorageBuildScript` | `BuildScriptFirebaseMode` 빌더 에셋의 스크립트다. `BuildScriptPackedMode`를 상속해 원격 데이터를 Firebase Storage 로더로 받도록 설정을 바꾼다 |
| `FirebaseUploader`, `UploadData` | 원격 카탈로그 빌드 폴더의 파일을 플랫폼과 버전 경로에 올리고, 성공한 뒤 그 로컬 폴더를 지운다 |

## Jenkins 빌드는 인자 검사, 버전 적용, Addressables 빌드, 업로드, 플레이어 빌드 순서로 진행한다

아래 두 그림은 Jenkins 빌드 한 번을 `Jenkinsfile`, `build.ps1`, `BuildMgr`, `AddressableBuild` 코드의 실행 순서대로 그렸다. 첫 그림은 Jenkins에서 버전 적용까지, 둘째 그림은 Addressables 빌드부터 종료까지다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다. 각 상자 아래 줄의 꼬리표는 검증 절 표의 꼬리표 열과 같고, 그 단계나 분기를 검사하는 시나리오를 가리킨다.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    J1["Checkout, Git LFS 받기<br/>테스트 없음"]
    J2["build.ps1 인자 바인딩과 범위 검사<br/>테스트 없음"]
    J3["Unity를 요청한 타깃으로 -batchmode 실행<br/>테스트 없음"]
    J4["PreBuild 명령줄 인자 읽기, 검증<br/>args-reject · args-missing · args-number · args-accept"]
    J5["앱 버전, 빌드 번호 적용<br/>version"]
    J6["Addressables 빌드로 이어짐<br/>둘째 그림"]
    F1["Checkout 실패<br/>Build 단계를 실행하지 않음"]
    F2["바인딩 오류<br/>Unity를 띄우지 않고 Jenkins 실패"]
    F4["거부<br/>버전 적용과 외부 작업 전에 Exit(1)"]

    J1 --> J2 --> J3 --> J4 --> J5 --> J6
    J1 -.-> F1
    J2 -.-> F2
    J4 -.-> F4

    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#444441
    classDef step fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef fail fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef stop fill:#FFFFFF,stroke:#5F5E5A,color:#444441,stroke-dasharray:5 4
    class J1,J6 edge
    class J2,J3,J4,J5 step
    class F1,F2,F4 fail
```

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TD
    A1["Firebase 프로필, 빌더 활성화<br/>settings"]
    A2["CleanPlayerContent, BuildPlayerContent<br/>content"]
    A3["번들 업로드, 모든 파일 완료까지 대기<br/>upload-wait · upload-fail"]
    A4["플랫폼별 플레이어 빌드<br/>player-fail"]
    A5["PostBuild, 로컬 번들 폴더 삭제<br/>success"]
    A6["Exit(0), Jenkins가 로그와 산출물 보관<br/>exit-once"]
    G1["설정 에셋, 프로필, 빌더 없음<br/>콘텐츠 빌드 전에 Exit(1)"]
    G2["빌드 예외나 결과 Error<br/>업로드 전에 Exit(1)"]
    G3["업로드 실패<br/>원래 예외로 Exit(1), 빌드와 삭제 안 함"]
    G4["예외나 Succeeded가 아닌 결과<br/>Exit(1), 로컬 번들은 남음"]
    X["어느 단계든 Exit(1)이면<br/>build.ps1이 1로 끝나고 Jenkins는 로그만 보관<br/>exit-once"]

    A1 --> A2 --> A3 --> A4 --> A5 --> A6
    A1 -.-> G1
    A2 -.-> G2
    A3 -.-> G3
    A4 -.-> G4
    A6 ~~~ X

    classDef edge fill:#F1EFE8,stroke:#5F5E5A,color:#444441
    classDef step fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef fail fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef stop fill:#FFFFFF,stroke:#5F5E5A,color:#444441,stroke-dasharray:5 4
    class A1,A6 edge
    class A2,A3,A4,A5 step
    class G1,G2,G3,G4 fail
    class X stop
```

그림에 담지 않은 조건은 다음과 같다.

- 실패한 단계의 예외는 `PreBuild`의 catch가 `Debug.LogException`으로 한 번 기록하고, `EditorApplication.Exit`는 성공과 실패 모두 마지막에 한 번만 호출된다.
- 인자 검증에서 지원하지 않는 타깃, 빈 버전, 0 이하나 숫자가 아닌 빌드 번호는 로그를 남기고 거부한다. 값 없이 끝난 인자는 `IndexOutOfRangeException`이 되어 catch를 거쳐 `Exit(1)`로 끝난다. 같은 인자를 여러 번 주면 마지막 값을 쓴다.
- Addressables 빌드는 에디터가 컴파일 중이면 끝날 때까지 5초 간격으로 기다린 뒤 시작한다.
- 업로드할 파일 목록은 Addressables 빌드가 끝난 뒤 `FirebaseUploader`를 만들 때 원격 카탈로그 빌드 폴더에서 읽는다. 하위 폴더는 포함하지 않는다.

## 빌드는 Jenkinsfile이나 build.ps1로 돌리고 종료 코드로 결과를 판단한다

- Jenkins에서는 `TARGET`(Android, StandaloneWindows)과 `VERSION`(기본값 `0.0.1`)을 고르고, 빌드 번호는 Jenkins `BUILD_NUMBER`를 쓴다. iOS는 `Jenkinsfile`의 선택지에 없고 `build.ps1`을 직접 실행할 때만 고를 수 있다.
- 에이전트에서 직접 돌릴 때는 `Tools/Build/build.ps1 -Target <Android|iOS|StandaloneWindows> -Version <버전> -BuildNumber <번호>`를 실행한다. 빌드 번호는 1~2100000000이다. Unity 경로가 기본값과 다르면 `-UnityPath`, 로그 위치를 바꾸려면 `-LogPath`를 준다.
- Unity를 `-quit`로 실행하지 않는다. `PreBuild`가 async라서 `-quit`를 주면 첫 await에서 에디터가 꺼진다. 종료는 `PreBuild`가 직접 한다.
- 같은 `-BUILD_VERSION`이 앱 버전(`bundleVersion`), 업로드 경로, 원격 카탈로그 이름(`catalog_{버전}`)에 함께 쓰인다. 빌드 번호는 Android `bundleVersionCode`와 iOS `buildNumber`가 된다.
- 로그는 기본으로 `Tools/Build/bin/build-<Target>.log`에 남는다. 플레이어는 Unity 프로젝트 폴더 `Client` 아래 `Builds/AOS/test.apk`, `Builds/EXE/ProjectJ.exe`(Development 빌드), `Builds/IOS`(Xcode 프로젝트)에 생긴다.
- 번들은 `gs://projectt-1179c.appspot.com`의 `Android/{버전}`, `IPhone/{버전}`, `Window/{버전}`에 올라간다. 업로드와 플레이어 빌드가 모두 성공해야 로컬 번들 폴더를 지운다.
- 결과는 종료 코드로 판단한다. 0이 아니면 로그의 `Debug.LogException` 기록에서 멈춘 단계를 찾는다. 업로드 전에 실패하면 원격에는 아무것도 올라가지 않고, 업로드 뒤 플레이어 빌드에서 실패하면 번들은 이미 올라간 상태다.
- workspace를 정리하지 않고 Unity Library를 재사용하므로 같은 Job은 동시에 빌드하지 않는다.
- 에디터 메뉴 `Build/AOS`, `Build/IOS`, `Build/EXE`는 플레이어만 빌드하고, `Build/OnlyAddressable`은 Addressables만 빌드한다. 메뉴 빌드는 업로드하지 않고 에디터를 종료하지 않는다.

단계별 세부와 피해야 할 변경은 [구조 문서의 빌드](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#빌드)를 따른다.

## 실패는 CLI 경계 한 곳에서 종료 코드로 바꾸고 단계마다 대체 경로를 두지 않는다

- **`PreBuild`가 종료 코드를 직접 남긴다.** `-executeMethod`는 async 함수의 완료를 기다리지 않는다. 그래서 `-quit` 없이 실행하고 `PreBuild`가 끝에서 `EditorApplication.Exit`를 호출한다. 실패 경로에서 `Exit(0)`을 호출하는 방식은 버렸다.
- **catch는 CLI 경계 한 곳에만 둔다.** 단계 안에서는 예외를 잡지 않고 `PreBuild`에서 `Debug.LogException`으로 한 번 기록한다. 배치 빌드에서는 런타임 `ErrorReporter`가 초기화되지 않으므로 `Global.LogException`을 쓰지 않는다. 업로드 예외를 로그만 남기고 삼키던 방식은 버렸다.
- **결과를 확인하지 않는 단계를 두지 않는다.** 플레이어 빌드는 `BuildReport`가 `Succeeded`가 아니면, Addressables 빌드는 결과에 `Error`가 있으면 `BuildFailedException`을 던진다. `build.ps1`도 Unity의 종료 코드로 끝나고, `Jenkinsfile`은 인자 바인딩 오류가 0으로 끝나지 않게 `$ErrorActionPreference = 'Stop'`을 앞에 둔다.
- **Firebase 설정이 없으면 대체하지 않고 실패한다.** 설정 에셋, `FireBaseBuild` 프로필, Firebase 빌더 중 하나라도 없거나 빌더가 `DataBuilders`에 없으면 `BuildFailedException`을 던진다. 이전 프로필이나 빌더로 대체하면 Firebase용이 아닌 번들을 올릴 수 있다.
- **원격 산출물은 빌드 전에 지우지 않는다.** 빌드가 실패하면 배포 위치가 비기 때문이다. 지우는 것은 성공한 뒤의 로컬 번들 폴더뿐이다.
- **Addressables는 명시적으로 빌드한다.** `m_BuildAddressablesWithPlayerBuild`가 0이다. 빌드 여부를 개인 Preferences에 맡기면 머신마다 결과가 달라진다.
- **타깃은 명령줄 인자 하나로 고른다.** 타깃과 환경 조합마다 진입점 메서드를 만드는 방식은 버렸다. `build.ps1`은 에디터를 요청한 타깃으로 띄운다. Addressables가 활성 타깃 기준으로 빌드되므로, 그렇지 않으면 다른 플랫폼 번들이 올라간다.
- **Firebase Storage는 별도 빌더로 다룬다.** Firebase 주소는 Unity가 지원하지 않는 `gs://` 형식이라, [RobinBird Studios의 Firebase Tools](https://gitlab.com/robinbird-studios/libraries/unity-plugins/firebase-tools) 방식을 적용한 `FireStorageBuildScript`로 원격 데이터를 Firebase Storage 로더로 받게 한다.
- **`Task`를 UniTask로 바꾸지 않았다.** 빌드 코드는 Editor와 Firebase SDK의 외부 API 경계라서 `Task`를 유지했다.

## BuildFlow와 UploadFlow가 단계 순서와 실패 때 멈추는 위치를 검사한다

콘솔 테스트 `RefactoringTests`의 `BuildFlow`(`run-build.ps1`로 실행)는 제품의 `BuildMgr`과 `AddressableBuild`를 그대로 컴파일하고, `AssetDatabase`, `AddressableAssetSettings`, `FirebaseUploader`, `BuildPipeline`, `EditorApplication.Exit`를 호출을 기록하는 대체물로 바꿔 실행한다. `UploadFlow`는 제품의 `FirebaseUploader`를 Firebase Storage 대체물과 함께 컴파일한다. 시나리오 이름은 테스트가 출력하는 TRACE 줄의 이름이다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `success` | `PreBuild/Success` | 프로필·빌더 활성화, Clean, 콘텐츠 빌드, 업로드, 플레이어 빌드, 삭제, `Exit(0)`이 순서대로 일어나고 단계마다 소요 시간을 기록한다 |
| `exit-once` | 모든 `PreBuild/*` | `Exit`가 마지막에 한 번만 호출되고, 실패는 한 번만 기록되며, 삭제는 모든 단계가 성공했을 때만 일어난다 |
| `version` | 모든 `PreBuild/*` | 앱 버전과 빌드 번호가 Addressables 빌드 전에 적용된다 |
| `args-reject` | `Arguments/Defaults`, `Arguments/UnsupportedTarget`, `Arguments/InvalidTarget` | 타깃이 없거나 지원하지 않거나 잘못되면 버전 적용과 외부 작업 없이 `Exit(1)`로 끝난다 |
| `args-missing` | `Arguments/MissingTarget`, `Arguments/MissingVersion`, `Arguments/MissingNumber` | 값 없이 끝난 인자가 `IndexOutOfRangeException`으로 기록되고 `Exit(1)`로 끝난다 |
| `args-number` | `Arguments/NoVersion`, `Arguments/NoNumber`, `Arguments/ZeroNumber`, `Arguments/InvalidNumber` | 빈 버전, 빠진 빌드 번호, 0, 숫자가 아닌 빌드 번호를 외부 작업 전에 거부한다 |
| `args-accept` | `Arguments/Repeated`, `Arguments/IOS` | 같은 인자를 여러 번 주면 마지막 값을 쓰고, iOS는 `Builds/IOS`로 플레이어를 빌드한다 |
| `settings` | `PreBuild/NoSettings`, `PreBuild/NoProfile`, `PreBuild/NoBuilder`, `PreBuild/UnregisteredBuilder` | Firebase 설정이 없으면 콘텐츠 빌드, 업로드, 플레이어 빌드 전에 멈추고 예외로만 보고한다 |
| `content` | `PreBuild/Addressables`, `PreBuild/ContentBuildError` | 콘텐츠 빌드 예외나 결과 `Error`가 업로드와 플레이어 빌드 전에 멈춘다 |
| `upload-wait` | `PreBuild/PendingUpload`, `Upload/Pending`, `Upload/Success` | 업로드가 남아 있으면 `UploadFiles`가 끝나지 않고 플레이어 빌드, 삭제, `Exit`가 기다린다 |
| `upload-fail` | `PreBuild/Upload`, `Upload/Failure` | 업로드 실패가 원래 예외로 전달되고 플레이어 빌드 전에 멈춘다 |
| `player-fail` | `PreBuild/BuildThrow`, `PreBuild/BuildFailedReport` | 플레이어 빌드 예외와 `Succeeded`가 아닌 결과가 `Exit(1)`로 끝나고 로컬 번들을 지우지 않는다 |
| 테스트 없음 | 없음 | Checkout, `build.ps1`의 인자 바인딩과 Unity 실행·종료 코드 전달, Jenkins 산출물 보관은 콘솔 테스트가 다루지 않는다 |

실제 Firebase Storage 업로드는 검증 범위 밖이다. 배포 저장소가 S3로 바뀔 수 있어 실환경 업로드는 확인하지 않는다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 진입, 업로드 이후 흐름, Unity 실행은 각각 한 함수와 스크립트에 있다

`BuildMgr.PreBuild()`는 인자 검증, 버전 적용, Addressables 빌드, 업로드 이후 흐름을 차례로 부르고 마지막에 종료 코드를 남긴다.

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
            // ... 시작 로그와 시간 측정
            await AddressableBuild.Build();
            // ... 소요 시간과 업로드 시작 로그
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

`BuildMgr.UploadAndBuildInternalAsync()`는 업로드를 끝까지 기다린 뒤 플레이어를 빌드하고, 둘 다 성공해야 로컬 번들 폴더를 지운다.

```csharp
private static async Task UploadAndBuildInternalAsync(BuildTarget buildTarget, string buildVersion)
{
    System.Diagnostics.Stopwatch timer = System.Diagnostics.Stopwatch.StartNew();

    //Addressabe FireBase 빌드 파일 업로드
    FirebaseUploader uploader = new FirebaseUploader(buildTarget, buildVersion);
    await uploader.UploadFiles();
    LogElapsedInternal("Upload", timer);

    Debug.Log("Start Build");
    await Build(buildTarget, buildVersion);
    LogElapsedInternal("Player Build", timer);
    await PostBuild();

    //빌드된 파일 제거
    uploader.DeleteFiles();
}
```

`Tools/Build/build.ps1`은 Unity를 요청한 타깃으로 띄우고, 종료를 기다려 Unity의 종료 코드로 끝난다.

```powershell
# Addressables are built for the active target, so the editor must start on the requested target.
$editorTarget = @{ Android = 'Android'; iOS = 'iOS'; StandaloneWindows = 'Win' }[$Target]
# No -quit: PreBuild is async and calls EditorApplication.Exit with the result.
$arguments = '-batchmode -projectPath "' + $project + '" -buildTarget ' + $editorTarget +
    ' -executeMethod ProjectT.Build.BuildMgr.PreBuild -BUILD_TARGET ' + $Target + ' -BUILD_VERSION "' + $Version + '" -BUILD_NUMBER ' + $BuildNumber + ' -logFile "' + $log + '"'
# ...
$process = Start-Process -FilePath $UnityPath -ArgumentList $arguments -NoNewWindow -PassThru
# ExitCode stays empty unless the handle is opened before the process exits.
$null = $process.Handle
# Start-Process -Wait would also wait for helper processes Unity leaves running.
$process.WaitForExit()
Write-Output "Unity exit code: $($process.ExitCode)"
exit $process.ExitCode
```
