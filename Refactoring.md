# Refactoring

<aside>

Project J에서 가져온 시스템을 기능은 그대로 두고 가독성, 중복, 책임 분리, 유지보수성 기준으로 다시 정리한 기록이다. 시스템별 세부 내용은 각 페이지에 있다.

</aside>

### 개요

| 영역 | 핵심 변화 | 페이지 |
| --- | --- | --- |
| 매니저 생명주기 | 상태(Ready/Stopping…)를 도입했다. 매니저는 순차로 초기화하고 역순으로 종료하며, 종료 토큰을 공유한다 | [Manager Lifecycle](https://github.com/osy9611/ProjectT/wiki/Manager-Lifecycle) |
| 리소스 | `dontDestroy` 플래그 대신 `ResourceScope`로 수명을 관리하고, 참조 카운트로 해제한다 | [ResourceManager](https://github.com/osy9611/ProjectT/wiki/ResourceManager) |
| 씬 | 씬마다 Scope를 두고, 전환 단계를 고정했다. 실패하면 롤백한다 | [SceneManager](https://github.com/osy9611/ProjectT/wiki/SceneManager) |
| 풀 | Scope 단위로 풀을 관리한다. 반납 콜백이 성공한 뒤에만 비활성으로 옮긴다 | [Pool System](https://github.com/osy9611/ProjectT/wiki/Pool-System) |
| UI | 위젯을 Static/Dynamic/System 3종으로 나누고, HUD는 위젯 종류가 아닌 별도 레이어로 뒀다. 같은 UI의 비동기 생성은 하나로 공유한다 | [UI System](https://github.com/osy9611/ProjectT/wiki/UI-System) |
| 입력 | Actor마다 있던 Controller를 단일 InputManager로 옮기고, UI 포커스로 입력을 게이팅한다 | [Input System](https://github.com/osy9611/ProjectT/wiki/Input-System) |
| 알림·사운드 | 리플렉션 호출을 타입 기반 구독으로 바꿨다. 공간 음원은 핸들로 다뤘다(이후 삭제, [`629557a9`](https://github.com/osy9611/ProjectT/commit/629557a9)). 지금은 `PlayAt`이 재생 여부를 bool로 반환한다 | [Notification](https://github.com/osy9611/ProjectT/wiki/Notification), [Sound](https://github.com/osy9611/ProjectT/wiki/Sound) |
| 로컬 저장 | 버전이 있는 저장 형식으로 바꾸고, 파일을 원자적으로 교체했다. 소비자가 없어 이후 삭제했다([`dfceb73a`](https://github.com/osy9611/ProjectT/commit/dfceb73a)) | - |
| 오류 보고 | 진입점을 하나로 모으고, 지문으로 중복을 제거한 뒤 sink로 전달한다 | [Error Reporter](https://github.com/osy9611/ProjectT/wiki/Error-Reporter) |
| Actor | BaseActor와 ComBaseActor를 하나로 합치고, 실패한 Actor는 faulted로 격리한다 | [Actor](https://github.com/osy9611/ProjectT/wiki/Actor) |
| 스킬 | Skill·Buff를 GAS형 AbilitySystem으로 재구성했다 | [Skill System](https://github.com/osy9611/ProjectT/wiki/Skill-System) |
| 도구 | 테이블 생성기를 CLI로 재구성했다. 빌드 흐름을 통합하고 결함을 수정했다 | [TableGenerator](https://github.com/osy9611/ProjectT/wiki/TableGenerator), [Build System](https://github.com/osy9611/ProjectT/wiki/Build-System) |

### 리팩토링 판정 기준

판정 기준의 원문은 [REFACTORING_CRITERIA.md](https://github.com/osy9611/ProjectT/blob/main/REFACTORING_CRITERIA.md)다. 아래는 요약이다.

순수 리팩토링은 **외부에서 관찰되는 계약을 유지하면서 내부 구조만 바꾸는 작업**으로 정의했다. 여기서 계약은 다음을 말한다.
- 반환값
- 콜백 순서
- 예외·취소의 전달
- 리소스 소유권
- 저장·네트워크 형식
- 공개 API
- Unity 생명주기

결함 수정과 기능 추가는 별도 작업으로 분리했다.

| 기준 | 내용 |
| --- | --- |
| 기능 불변 | 정상 흐름뿐 아니라 오류·취소·종료 흐름도 비교한다. 컴파일 성공만으로는 동작이 보존됐다고 판단하지 않는다 |
| 가독성 | 기존 스타일을 유지한다. 한 줄짜리 전달용 함수나 동작을 그대로 읽어 주는 주석은 만들지 않는다 |
| 중복 제거 | 입력, 출력, 예외, 취소, 소유권, 실행 시점이 모두 같을 때만 통합한다 |
| 책임 분리 | 함수 하나에 변경 이유 하나를 둔다. 공개 진입점은 담당 매니저에 둔다 |
| 유지보수성 | 새 계층을 만들 때는 실제 문제, 기존 구조로 어려운 이유, 추가 비용을 근거로 남긴다 |

작업 순서는 **문제 → 근거 → 변경 범위 → 동작 보존 방법 → 검증 방법**으로 고정했다.

### 공통 규칙

작업 규칙의 원문은 [AGENTS.md](https://github.com/osy9611/ProjectT/blob/main/AGENTS.md)다. 아래는 매니저 접근과 오류 처리 규칙의 요약이다.

**매니저 접근**
- 매니저는 `Global`을 통해서만 조회한다. 인자로 넘기거나 필드에 캐싱하지 않는다.
- `SceneBase` 같은 기반 클래스에 매니저 기능을 다시 노출하는 전달용 API를 만들지 않는다.
- 조회 허용과 새 작업 허용은 따로 판단한다. 종료 토큰이 취소되면 리소스 로드와 풀 대여를 시작하지 않는다.

**오류 처리**

| 구분 | 규칙 |
| --- | --- |
| catch를 두는 곳 | 앱·매니저 초기화와 종료, 씬 전환, Forget·공유 비동기 결과의 실패 전달, 외부 I/O 복구, 확인된 정상 취소 |
| catch를 두지 않는 곳 | Actor 생명주기, 풀 Get/Return, 스킬·버프 등록, UI 표시. 롤백이나 집계 없이 그대로 전파한다 |
| 부분 상태 방지 | 상태 변경을 모두 먼저 끝내고 사용자 콜백은 마지막에 실행한다. 첫 예외는 원래 스택 그대로 전파한다 |
| 실패한 객체 | try/finally 체인으로 이어서 정리하지 않는다. `faulted`로 격리하고 파괴할 때 정리한다 |
| 보고 | `Global.LogException` 또는 프레임워크 실행 경계에서 한 번만 보고한다 |

오류 처리 규칙은 다음 순서로 바뀌었다.
- Actor·UI·Pool의 try/catch 제거([`1341c564`](https://github.com/osy9611/ProjectT/commit/1341c564))
- 입력·Actor 경로의 오류 집계 제거([`9be754d1`](https://github.com/osy9611/ProjectT/commit/9be754d1))
- 정리 경로의 try/finally를 faulted 격리로 전환(Skill System 리팩토링)

### 진행 순서

| 시기 | 작업 | 커밋 |
| --- | --- | --- |
| 2025-04 | Unity 6 Addressable 씬 로딩 대응 | [`d1167faa`](https://github.com/osy9611/ProjectT/commit/d1167faa) |
| 2026-08 | DesignGenerator·TableGenerator 재구성 | [`94f3a7b3`](https://github.com/osy9611/ProjectT/commit/94f3a7b3), [`54ef46eb`](https://github.com/osy9611/ProjectT/commit/54ef46eb), [`1bc5987e`](https://github.com/osy9611/ProjectT/commit/1bc5987e) |
| 2026-09 | ManagerBase·Global 생명주기 | [`8673dbc0`](https://github.com/osy9611/ProjectT/commit/8673dbc0), [`35a9613d`](https://github.com/osy9611/ProjectT/commit/35a9613d) |
| 2026-09 | Resource·Scene·Pool | [`1006153e`](https://github.com/osy9611/ProjectT/commit/1006153e), [`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1) |
| 2026-09 | UI 시스템 | [`b12b7512`](https://github.com/osy9611/ProjectT/commit/b12b7512), [`94b1dea3`](https://github.com/osy9611/ProjectT/commit/94b1dea3) |
| 2026-09 | Notification, Sound, TableManager, ClientLocalStorage(이후 삭제) | [`943f4b74`](https://github.com/osy9611/ProjectT/commit/943f4b74), [`3ac79e85`](https://github.com/osy9611/ProjectT/commit/3ac79e85), [`156ecc82`](https://github.com/osy9611/ProjectT/commit/156ecc82) |
| 2026-09~10 | Controller·InputManager (1~4단계) | [`56e18d35`](https://github.com/osy9611/ProjectT/commit/56e18d35), [`4ccef66e`](https://github.com/osy9611/ProjectT/commit/4ccef66e), [`e891bba5`](https://github.com/osy9611/ProjectT/commit/e891bba5), [`020a21ec`](https://github.com/osy9611/ProjectT/commit/020a21ec), [`4bcdd06c`](https://github.com/osy9611/ProjectT/commit/4bcdd06c) |
| 2026-10 | 오류 보고·catch 규칙 정리 | [`1341c564`](https://github.com/osy9611/ProjectT/commit/1341c564), [`88d52596`](https://github.com/osy9611/ProjectT/commit/88d52596), [`9be754d1`](https://github.com/osy9611/ProjectT/commit/9be754d1) |
| 2026-10 | Actor 통합 | [`61799bd4`](https://github.com/osy9611/ProjectT/commit/61799bd4), [`c56035db`](https://github.com/osy9611/ProjectT/commit/c56035db), [`41c1f6c4`](https://github.com/osy9611/ProjectT/commit/41c1f6c4) |
| 2026-10 | Skill & Buff → AbilitySystem | [`e6af0172`](https://github.com/osy9611/ProjectT/commit/e6af0172), [`381e279b`](https://github.com/osy9611/ProjectT/commit/381e279b), [`ca39853d`](https://github.com/osy9611/ProjectT/commit/ca39853d), [`f9decf64`](https://github.com/osy9611/ProjectT/commit/f9decf64) |
| 2026-10 | Costume(R4, 이후 삭제), BuildMgr(R5), 빌드 결함 수정 | [`f00dfb82`](https://github.com/osy9611/ProjectT/commit/f00dfb82), [`cb178d5b`](https://github.com/osy9611/ProjectT/commit/cb178d5b), [`399f82c3`](https://github.com/osy9611/ProjectT/commit/399f82c3) |
| 2026-10-17~21 | 코드 품질 정리. 쓰지 않는 모듈과 API 삭제(소켓, Costume, LocalStorage, UIEventHandler, 매니저 훅 3종, 알림 예약 발행 API, Sound 3D 핸들) | [`73c61e11`](https://github.com/osy9611/ProjectT/commit/73c61e11), [`c6d3e487`](https://github.com/osy9611/ProjectT/commit/c6d3e487), [`dfceb73a`](https://github.com/osy9611/ProjectT/commit/dfceb73a), [`06141ddb`](https://github.com/osy9611/ProjectT/commit/06141ddb), [`a671c180`](https://github.com/osy9611/ProjectT/commit/a671c180), [`179a40eb`](https://github.com/osy9611/ProjectT/commit/179a40eb), [`629557a9`](https://github.com/osy9611/ProjectT/commit/629557a9) |
| 2026-10-17~21 | 코드 품질 정리. Ready 계약 변경(`TryGetReady` 삭제, `WhenReady`는 성공·취소로만 끝남), `ActorState` enum 통합, 능력 호출 중 반납 거부 | [`8b8103a6`](https://github.com/osy9611/ProjectT/commit/8b8103a6), [`8b6dc913`](https://github.com/osy9611/ProjectT/commit/8b6dc913), [`54c14296`](https://github.com/osy9611/ProjectT/commit/54c14296), [`69bb58e5`](https://github.com/osy9611/ProjectT/commit/69bb58e5), [`bb13a090`](https://github.com/osy9611/ProjectT/commit/bb13a090) |
| 2026-10-17~21 | 코드 품질 정리. Unity 프로브를 `Client/Assets/Tests`의 Test Runner 테스트로 이전, 설계 문서를 `Docs/`로 정리 | [`a818f617`](https://github.com/osy9611/ProjectT/commit/a818f617), [`f5bb6170`](https://github.com/osy9611/ProjectT/commit/f5bb6170), [`35f95b74`](https://github.com/osy9611/ProjectT/commit/35f95b74), [`e6847f1d`](https://github.com/osy9611/ProjectT/commit/e6847f1d) |

### 소규모 리팩토링 항목

| ID | 대상 | 결과 |
| --- | --- | --- |
| R1 | Notification 다음 프레임 발행 | 0초 예약 발행 경로로 통합. 예약 발행 API는 이후 삭제했다([`179a40eb`](https://github.com/osy9611/ProjectT/commit/179a40eb)) |
| R2 | UISoundTool | 프리팹 Load/Save/Unload 반복 제거 |
| R3 | Sound 공간 음원 슬롯 | 정리 코드 중복 제거 |
| R4 | Costume `PartAssetData` | 생성자 통합, `ChangeOrAttach` 책임 분리. 전후 특성 검사 53/53 일치. Costume 모듈은 이후 삭제했다([`c6d3e487`](https://github.com/osy9611/ProjectT/commit/c6d3e487)) |
| R5 | BuildMgr | CLI 파싱 분리, 업로드 이후 흐름 통합. 전후 TRACE 일치 |
| R6 | DesignGenerator | DLL 병합/복사 분기 통합. 실행 4가지 조합 비교 |
| R7 | Controller | `ContainsKey` 뒤 인덱서로 다시 조회하던 코드를 `TryGetValue`로 변경 |
| A1 | Downloader | 진행 통지 경로 통합 |
| A2 | Notification | 취소 등록 회수 코드 통합. 이후 구독 해제를 취소 콜백 대신 메인 스레드 정리로 바꿔 취소 등록 자체가 없어졌다([`9dc053f4`](https://github.com/osy9611/ProjectT/commit/9dc053f4)) |
| A3 | TableGenerator | Info/Infos 생성 분리. 산출물 42개 바이트 동일 |

### 검증

Unity 의존 코드는 스텁으로 대체해 .NET 테스트 프로젝트에서 실제 소스를 그대로 컴파일하고 검증했다. 새로 보장한 동작은 코드를 이전 순서로 되돌렸을 때 해당 테스트가 실패하는지 확인했다(뮤테이션 검증).

현재 기준선은 다음과 같다. 실행법과 프로젝트별 검사 대상은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing) 페이지에 있다.

| 실행 | 기준선 |
| --- | --- |
| `Tools/run-tests.ps1` (.NET 콘솔 테스트 9개 + `run-build.ps1`) | `ALL PASSED: 10 test runs` |
| Unity Test Runner `ProjectTSamplePlayModeTests.P0FeatureSample` | `pass=103 fail=0` |
| Unity Test Runner `ProjectTSamplePlayModeTests.TurnBattleSample` | `pass=61 fail=0` |

2026-10-11에 기록한 프로젝트별 수치(LifecycleTests 246, PlayModeTests 107 등)는 당시값이다. 이후 소켓·Costume·UIEventHandler 삭제로 일부 테스트가 함께 지워졌고, TurnGameTests와 SocketTests 프로젝트는 삭제됐다.

### 남은 과제

미검증 항목, 결함 수정 대상, 후속 작업은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues) 페이지에 있다.
