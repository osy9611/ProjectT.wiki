# Testing

<aside>

테스트는 두 종류다. `Tools/` 아래 .NET 콘솔 테스트는 Unity 없이 제품 소스를 스텁과 함께 컴파일해 실행한다. `Client/Assets/Tests/`의 Unity Test Runner 테스트는 실제 에디터에서 Play Mode 경로를 실행한다. 원문은 [architecture.md의 테스트 절](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#테스트)이다.

</aside>

### 실행

저장소 루트에서 콘솔 테스트 전체를 실행한다. Unity Test Runner 테스트는 Unity 에디터의 **Window > General > Test Runner**에서 **EditMode** 탭을 열고 실행한다.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File Tools/run-tests.ps1
```

작업 전후에 `run-tests.ps1`을 실행해 기준선과 비교한다. 씬, 풀, UI, 입력에 닿는 변경은 Unity Test Runner 테스트도 전후로 실행한다. 기준선(`ALL PASSED: 10 test runs`, Unity Test Runner 테스트별 기대값), 프로젝트 구성, `Tests.Build.props`, `compile-unity.ps1`, 도메인 리로드 규칙은 [architecture.md의 테스트 절](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#테스트)에 있다.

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

각 시스템 페이지와 [Refactoring](https://github.com/osy9611/ProjectT/wiki/Refactoring)의 기록 표에 남은 수치는 2026-10-11 전후의 당시값이다. 이후 다음 변경으로 테스트 구성이 바뀌었다.

- 소켓 계층과 `SocketTests` 삭제([`73c61e11`](https://github.com/osy9611/ProjectT/commit/73c61e11))
- UIEventHandler와 `UITests/InputTests.cs` 삭제. P0 프로브 기준이 107에서 103이 됐다([`06141ddb`](https://github.com/osy9611/ProjectT/commit/06141ddb))
- 샘플 복사본을 검사하던 `TurnGameTests` 삭제([`669872eb`](https://github.com/osy9611/ProjectT/commit/669872eb))
- 복사 하네스로 실행하던 Unity 프로브를 `Client/Assets/Tests`의 Test Runner 테스트로 이전([`a818f617`](https://github.com/osy9611/ProjectT/commit/a818f617), [`f5bb6170`](https://github.com/osy9611/ProjectT/commit/f5bb6170))

### 남은 과제

테스트 쪽 남은 지적(가짜 `Global`을 쓰는 프로젝트, 프로브 전용 계측 등)은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues) 페이지에 있다.
