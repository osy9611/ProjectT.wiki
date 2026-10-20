# Testing

<aside>

테스트는 두 종류다. `Tools/` 아래 .NET 콘솔 테스트는 Unity 없이 제품 소스를 스텁과 함께 컴파일해 실행한다. `Client/Assets/Tests/`의 Unity Test Runner 테스트는 실제 에디터에서 Play Mode 경로를 실행한다. 원문은 [architecture.md의 테스트 절](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#테스트)이다.

</aside>

### 현재 기준선

| 실행 | 기준선 |
| --- | --- |
| `Tools/run-tests.ps1` | `ALL PASSED: 10 test runs` |
| Unity Test Runner `ProjectTSamplePlayModeTests.P0FeatureSample` | `pass=103 fail=0` |
| Unity Test Runner `ProjectTSamplePlayModeTests.TurnBattleSample` | `pass=61 fail=0` |
| Unity Test Runner `ProjectTUIPlayModeTests.UIContainerStackAndNativeActivation` | `ProjectTUIPlayProbe.Verify()` 완료 |
| Unity Test Runner `RefactoringProbeTests.UISoundToolPrefabEdits` | 검사 14개 |

작업 전후에 `run-tests.ps1`을 실행해 기준선과 비교한다. 씬, 풀, UI, 입력에 닿는 변경은 Unity Test Runner 테스트 4개도 전후로 실행한다.

### 콘솔 테스트 실행

저장소 루트에서 다음 명령을 실행한다.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File Tools/run-tests.ps1
```

`run-tests.ps1`은 아래 9개 프로젝트를 `dotnet run`으로 실행하고, 이어서 `RefactoringTests/run-build.ps1`을 실행한다. 모두 통과하면 `ALL PASSED: 10 test runs`를 출력한다. 하나라도 실패하면 `FAILED:` 뒤에 실패 목록을 출력하고 exit 1로 끝난다.

| 프로젝트 | `UseUniTask` | `UseUnityStubs` | `UseRealGlobal` |
| --- | --- | --- | --- |
| `LifecycleTests/LifecycleTests.csproj` | O | O | O |
| `NotificationTests/NotificationTests.csproj` | O | O | O |
| `SkillTests/SkillTests.csproj` | | | |
| `SoundTests/SoundTests.csproj` | O | O | |
| `UITests/UITests.csproj` | O | O | |
| `RefactoringTests/Downloader/Downloader.csproj` | O | | |
| `RefactoringTests/FirebaseCache/FirebaseCache.csproj` | O | O | |
| `RefactoringTests/UISoundTool/UISoundTool.csproj` | | O | |
| `RefactoringTests/UploadFlow/UploadFlow.csproj` | | | |

`run-build.ps1`은 `RefactoringTests/BuildFlow/BuildFlow.csproj`를 빌드한 뒤 BuildMgr 흐름 특성 검사와 명령줄 인자 경우 12개를 실행한다. `Tools/Tests.slnx`는 이 10개 csproj를 IDE에서 여는 솔루션이다.

프로젝트 하나만 실행하려면 그 csproj를 지정한다.

```powershell
dotnet run --project Tools/LifecycleTests/LifecycleTests.csproj
powershell -NoProfile -ExecutionPolicy Bypass -File Tools/RefactoringTests/run-build.ps1
```

UniTask 소스는 `Client/Library/PackageCache`에서 가져온다. Unity 프로젝트를 한 번도 열지 않았다면 "Open the Unity project once to restore the UniTask package." 오류로 빌드가 멈춘다.

### Tests.Build.props

모든 테스트 csproj는 `Tools/Tests.Build.props`를 명시적으로 Import한다. `Directory.Build.props`로 두면 `Tools/DesignGenerator`의 프로젝트까지 이 설정을 가져가 깨지기 때문이다. props는 net9.0 Exe와 `ProductScript`(`Client/Assets/Script/`) 경로를 정하고, 프로젝트가 세 묶음을 골라 켠다.

| 묶음 | 컴파일하는 것 |
| --- | --- |
| `UseUniTask` | `Client/Library/PackageCache/com.cysharp.unitask@*/Runtime`의 소스. PlayerLoop·UnityEngine에 의존하는 파일은 제외한다 |
| `UseUnityStubs` | `Tools/Shared/UnityStubs/*.cs`의 공용 UnityEngine 스텁 |
| `UseRealGlobal` | 실제 `Global.cs`, `ErrorCollector.cs`, `ManagerHost.cs`, `ManagerBase.cs`, `ErrorReport/*.cs`와 `Tools/Shared/GlobalTestSupport.cs`, `UtilFuncStub.cs` |

`UseRealGlobal`을 켠 프로젝트는 `Global.Managers.cs`를 컴파일하지 않는다. 대신 `GlobalTestSupport.cs`가 `RegisterManagers`와 테스트용 진입점(`BindForTests`, `InitForTests`, `UpdateForTests`, `InitializeForTests`, `ResetStaticsForTests`)을 같은 partial 클래스로 제공한다. 각 프로젝트는 자기가 쓰는 접근자만 담은 partial을 둔다(예: `LifecycleTests/GlobalAccessors.cs`). private 멤버를 리플렉션 없이 호출하므로 제품 쪽 이름이 바뀌면 런타임이 아니라 빌드에서 깨진다. `SoundTests`, `UITests`, `SkillTests`는 아직 각 `Stubs.cs`의 가짜 `Global`을 쓴다.

### Unity 참조 컴파일

`Tools/SoundTests/compile-unity.ps1`은 Unity 에디터를 띄우지 않고 실제 Unity 참조로 `Assembly-CSharp`와 `Assembly-CSharp-Editor`를 컴파일한다. `Client/Library/Bee/artifacts`의 최신 컴파일러 응답 파일(`.rsp`)을 복사해 출력 경로를 `Tools/SoundTests/bin/unity-compile`로 바꾸고, Unity에 포함된 Roslyn으로 컴파일한다. 응답 파일이 마지막 Unity 실행 이후의 변경을 반영하지 못하는 경우는 다음처럼 보정한다.

- asmdef 시절의 `ProjectT.AbilitySystem` dll 참조를 지운다.
- `Input`, `Managers`, `SkillAdapter`, `AbilitySystem` 폴더의 새 소스를 추가한다.
- 삭제된 소스를 목록에서 뺀다.

Unity 프로젝트를 한 번 열어 Bee 응답 파일이 있어야 실행된다. 기본 Unity 경로(`6000.3.14f1`)는 `-UnityData`로 바꾼다.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File Tools/SoundTests/compile-unity.ps1
```

### Unity Test Runner

`Client/Assets/Tests/Editor`에 EditMode 테스트 4개가 있다. Unity 에디터에서 **Window > General > Test Runner**를 열고 **EditMode** 탭에서 실행한다. 테스트는 씬을 바꾸므로 열린 씬을 먼저 저장한다.

| 테스트 | 하는 일 | 기대값 |
| --- | --- | --- |
| `ProjectTSamplePlayModeTests.P0FeatureSample` | FeatureSample 씬에서 Play Mode에 들어가 `Global.IsReady`를 기다린 뒤 `ProjectTP0PlayProbe.Run()`을 실행한다 | `pass=103 fail=0` |
| `ProjectTSamplePlayModeTests.TurnBattleSample` | TurnBattleSample 씬에서 `ProjectTTurnBattleProbe.Run()`을 실행한다 | `pass=61 fail=0` |
| `ProjectTUIPlayModeTests.UIContainerStackAndNativeActivation` | 빈 씬에 `Global`(`UseRemoteResource`, `LoadData` 끔)을 만들고 `ProjectTUIPlayProbe.Verify()`를 실행한다 | 끝까지 실행됨 |
| `RefactoringProbeTests.UISoundToolPrefabEdits` | 프리팹 픽스처를 만들어 `RefactoringProbe.PrefabSoundEdits()`를 실행한다 | 검사 14개 |

P0 테스트는 의도한 예외 2건(`Scene transition is unavailable.`, `[Sample] SampleSceneB OnEnter failure test`)을 `LogAssert.Expect`로 처리한다. 그 밖의 Error·Exception 로그는 실패로 본다.

#### asmdef 없는 Editor 폴더

`Client/Assets` 아래에는 asmdef가 없다. 그래서 `Tests/Editor`의 테스트는 `Assembly-CSharp-Editor`로 컴파일된다. 프로브(`Tests/Probes/*.cs`)는 Editor 폴더 밖에 있어 `Assembly-CSharp`로 컴파일된다. 프로브 파일은 전체가 `#if UNITY_EDITOR`로 감싸여 플레이어 빌드에서 빠진다.

#### 도메인 리로드 규칙

EditMode 테스트 안의 `EnterPlayMode`·`ExitPlayMode`는 도메인을 다시 로드한다. Unity Test Framework는 리로드 뒤 열거자의 위치와 `JsonUtility`로 저장한 테스트 객체의 필드만 복원한다. 리로드를 넘는 상태는 다음 규칙을 따른다.

- `EnterPlayMode`·`ExitPlayMode`는 테스트 메서드 최상위에만 둔다. Play Mode 안에서는 리로드가 없으므로 중첩 열거자와 지역 변수를 써도 된다.
- 리로드를 넘는 값은 `[SerializeField]` 필드로만 넘긴다.
- `JsonUtility`가 null 문자열을 `""`로 되돌리므로 null에 의미를 두지 않는다. 필드는 `string.Empty`로 초기화하고 비었는지로 판단한다.
- yield를 넘어 지역 변수를 캡처하는 람다를 쓰지 않는다. 첫 yield 전에 만든 클로저 객체는 리로드 뒤 null이 된다.

### 페이지별 테스트

각 테스트 프로젝트가 컴파일하는 제품 소스(csproj의 `Compile Include`)와 프로브의 검사 그룹을 기준으로 정리했다.

| 페이지 | 콘솔 테스트 | Unity Test Runner |
| --- | --- | --- |
| [Manager Lifecycle](https://github.com/osy9611/ProjectT/wiki/Manager-Lifecycle) | `LifecycleTests`, `NotificationTests` (실제 `Global`·`ManagerHost`·`ManagerBase`) | P0 `setup` |
| [ResourceManager](https://github.com/osy9611/ProjectT/wiki/ResourceManager) | `LifecycleTests` `ResourceTests` (`ResourceManager`, `Resource`, `ResourceBase`, `ResourceScope`, `SpriteAtlasResource`) | |
| [SceneManager](https://github.com/osy9611/ProjectT/wiki/SceneManager) | `LifecycleTests` `SceneTests`, `SceneContractTests` (`SceneManager`, `SceneBase`) | P0 `scene` |
| [Pool System](https://github.com/osy9611/ProjectT/wiki/Pool-System) | `LifecycleTests` `PoolTests`, `SoundTests` (`PoolManager`, `GameObjectPool`, `Pool`, `PooledObject`) | P0 `actor` |
| [Error Reporter](https://github.com/osy9611/ProjectT/wiki/Error-Reporter) | `LifecycleTests` `ErrorReporterTests` (`ErrorReport/*.cs`) | |
| [UI System](https://github.com/osy9611/ProjectT/wiki/UI-System) | `UITests` (`UIManager`, `UIContainer`, `UIBase`, `UIDefine`) | P0 `ui`, `UIContainerStackAndNativeActivation` |
| [Input System](https://github.com/osy9611/ProjectT/wiki/Input-System) | `LifecycleTests` `Controller*Tests`, `ActorInputTests` (`InputManager`, `Controller`, `InputContext`) | P0 `input` |
| [Notification](https://github.com/osy9611/ProjectT/wiki/Notification) | `NotificationTests` (`NotificationManager`) | |
| [Sound](https://github.com/osy9611/ProjectT/wiki/Sound) | `SoundTests` (`SoundManager`, `UIClickSound`), `RefactoringTests/UISoundTool` (`UISoundTool`) | `UISoundToolPrefabEdits` |
| [Actor](https://github.com/osy9611/ProjectT/wiki/Actor) | `LifecycleTests` `ActorTests`, `ActorSpawnTests`, `ActorReturnTests`, `ActorInputTests`, `ActorSkillTests` (`ComBaseActor`) | P0 `actor` |
| [Skill System](https://github.com/osy9611/ProjectT/wiki/Skill-System) | `SkillTests` (`AbilitySystem/**`, `SkillAdapter`), `LifecycleTests` `ActorSkillTests` | P0 `skill`, `TurnBattleSample` |
| [Build System](https://github.com/osy9611/ProjectT/wiki/Build-System) | `run-build.ps1` (`BuildMgr`, `AddressableBuild`), `RefactoringTests/UploadFlow` (`FirebaseUploader`) | |
| 원격 번들(Patch) | `RefactoringTests/Downloader` (`Addressable/Downloader.cs`), `RefactoringTests/FirebaseCache` (`Addressable/FireBase/*.cs`) | |
| [TableGenerator](https://github.com/osy9611/ProjectT/wiki/TableGenerator) | `RefactoringTests/run-table-generator.ps1` (`TableGeneratorTests.cs`). `run-tests.ps1`에 포함되지 않으며 생성기 경로(`-GeneratorPath`)와 출력 경로(`-OutputPath`)를 받는다 | |

### 이전 기록과의 관계

각 시스템 페이지와 [Refactoring](https://github.com/osy9611/ProjectT/wiki/Refactoring)에 적힌 프로젝트별 수치(LifecycleTests 246, PlayModeTests 107 등)는 2026-10-11 전후의 당시값이다. 이후 다음 변경으로 테스트 구성이 바뀌었다.

- 소켓 계층과 `SocketTests` 삭제([`73c61e11`](https://github.com/osy9611/ProjectT/commit/73c61e11))
- UIEventHandler와 `UITests/InputTests.cs` 삭제. P0 프로브 기준이 107에서 103이 됐다([`06141ddb`](https://github.com/osy9611/ProjectT/commit/06141ddb))
- 샘플 복사본을 검사하던 `TurnGameTests` 삭제([`669872eb`](https://github.com/osy9611/ProjectT/commit/669872eb))
- 복사 하네스로 실행하던 Unity 프로브를 `Client/Assets/Tests`의 Test Runner 테스트로 이전([`a818f617`](https://github.com/osy9611/ProjectT/commit/a818f617), [`f5bb6170`](https://github.com/osy9611/ProjectT/commit/f5bb6170))

### 남은 과제

테스트 쪽 남은 지적(가짜 `Global`을 쓰는 프로젝트, 프로브 전용 계측 등)은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues) 페이지에 있다.
