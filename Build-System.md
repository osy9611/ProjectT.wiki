# Build System

Jenkins 빌드 한 번은 Unity를 요청한 타깃으로 띄워 Addressables 빌드, Firebase 업로드, 플레이어 빌드를 차례로 실행한다. 어느 단계든 실패하면 그 뒤 단계를 실행하지 않고 종료 코드 1이 `build.ps1`과 Jenkins까지 그대로 전달된다.

세부 규칙은 [구조 문서의 빌드](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#빌드)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 업로드와 빌드의 실패가 CI에 전달되지 않았다

- 업로드 람다가 `Task<Task>`가 되어 `WhenAll`이 업로드를 기다리지 않았다.
- 업로드와 `BuildReport` 실패는 로그만 남았다.
- `async void` 진입점이 `EditorApplication.Exit`를 호출하지 않아 종료 코드가 없었다.

## Jenkinsfile, build.ps1, BuildMgr.PreBuild가 차례로 빌드를 넘겨받는다

| 구성 요소 | 책임 |
| --- | --- |
| `Jenkinsfile` | checkout 뒤 `build.ps1`을 실행하고 로그와 산출물을 보관한다 |
| `Tools/Build/build.ps1` | 인자를 검사하고 Unity를 요청한 타깃으로 띄운 뒤 그 종료 코드로 끝난다 |
| `BuildMgr` | CI 진입점 `PreBuild`, 인자 검증, 버전 적용, 플레이어 빌드, 에디터 메뉴 빌드 |
| `AddressableBuild` | Firebase 프로필과 빌더를 활성화하고 Addressables를 빌드한다 |
| `FirebaseUploader` | 원격 카탈로그 빌드 폴더의 파일을 올리고, 성공한 뒤 그 폴더를 지운다 |

## Jenkins 빌드는 인자 검사, 버전 적용, Addressables 빌드, 업로드, 플레이어 빌드 순서로 진행한다

왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다. 첫 그림은 버전 적용까지, 둘째 그림은 Addressables 빌드부터 종료까지다.

![빌드 준비 흐름](images/build-system-1.svg)

![Addressables 빌드와 업로드 흐름](images/build-system-2.svg)

## 빌드는 Jenkinsfile이나 build.ps1로 돌리고 종료 코드로 결과를 판단한다

- iOS는 Jenkins에서 고를 수 없고 `build.ps1`을 직접 실행할 때만 고를 수 있다.
- Unity를 `-quit`로 실행하지 않고 `PreBuild`가 직접 종료한다.
- 같은 `-BUILD_VERSION`이 앱 버전, 업로드 경로, 원격 카탈로그 이름에 함께 쓰인다.
- 결과는 종료 코드로 판단하고, 0이 아니면 로그의 `Debug.LogException` 기록에서 멈춘 단계를 찾는다.
- 에디터 메뉴 빌드는 업로드하지 않고 에디터를 종료하지 않는다.

## 실패는 CLI 경계 한 곳에서 종료 코드로 바꾸고 대체 경로를 두지 않는다

- **catch는 `PreBuild` 한 곳에만 둔다.** 단계마다 잡으면 실패가 로그로만 남고 종료 코드에 전달되지 않는다.
- **Firebase 설정이 없으면 대체하지 않고 실패한다.** 다른 프로필이나 빌더로 대체하면 Firebase용이 아닌 번들을 올릴 수 있다.
- **원격 산출물은 빌드 전에 지우지 않는다.** 빌드가 실패하면 배포 위치가 비기 때문이다.
- **타깃은 명령줄 인자 하나로 고르고 에디터를 그 타깃으로 띄운다.** Addressables가 활성 타깃 기준으로 빌드되기 때문이다.
- **Firebase Storage는 별도 빌더로 다룬다.** Unity가 `gs://` 주소를 지원하지 않는다.

## 진입과 종료 코드는 PreBuild 한 함수에 있다

`BuildMgr.PreBuild()`는 각 단계를 차례로 부르고 마지막에 종료 코드를 남긴다.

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
