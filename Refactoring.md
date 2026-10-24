# Refactoring

Project J에서 가져온 시스템을 기능은 그대로 두고 가독성, 중복, 책임 분리, 유지보수성 기준으로 다시 정리했다. 이 페이지는 시스템별 변화, 판정 기준, 진행 순서를 모은 이력 허브다. 시스템별 설계 이유는 각 페이지의 "설계 결정"에 있다.

## 시스템별로 무엇이 바뀌었나

| 영역 | 핵심 변화 | 페이지 |
| --- | --- | --- |
| 매니저 생명주기 | 매니저에 상태를 두고, 등록 순서대로 초기화하고 역순으로 종료한다. 모든 매니저가 수명 토큰 하나를 공유한다 | [Manager Lifecycle](https://github.com/osy9611/ProjectT/wiki/Manager-Lifecycle) |
| 리소스 | `dontDestroy` 플래그 대신 `ResourceScope`로 수명을 관리하고, 참조 카운트로 해제한다 | [ResourceManager](https://github.com/osy9611/ProjectT/wiki/ResourceManager) |
| 씬 | 씬마다 Scope를 두고 전환 단계를 고정했다. 전환이 실패하면 롤백한다 | [SceneManager](https://github.com/osy9611/ProjectT/wiki/SceneManager) |
| 풀 | Scope 단위로 풀을 관리한다. 반납 콜백이 성공한 뒤에만 비활성으로 옮긴다 | [Pool System](https://github.com/osy9611/ProjectT/wiki/Pool-System) |
| UI | 위젯을 Static, Dynamic, System 세 종류로 나누고 HUD는 별도 레이어로 뒀다. 같은 UI의 비동기 생성은 하나로 공유한다 | [UI System](https://github.com/osy9611/ProjectT/wiki/UI-System) |
| 입력 | Actor마다 있던 Controller를 `InputManager` 하나로 옮기고, UI 포커스에 따라 입력을 막는다 | [Input System](https://github.com/osy9611/ProjectT/wiki/Input-System) |
| 통지·사운드 | 리플렉션 호출을 `Subscribe`·`Publish` 두 API로 바꿨다. 공간 음원은 `PlayAt`이 재생 여부를 bool로 돌려준다 | [Notification](https://github.com/osy9611/ProjectT/wiki/Notification), [Sound](https://github.com/osy9611/ProjectT/wiki/Sound) |
| 오류 보고 | 진입점을 하나로 모으고, 지문으로 중복을 걸러 sink로 내보낸다 | [Error Reporter](https://github.com/osy9611/ProjectT/wiki/Error-Reporter) |
| Actor | `BaseActor`와 `ComBaseActor`를 하나로 합치고, 실패한 Actor는 격리 상태로 둔다 | [Actor](https://github.com/osy9611/ProjectT/wiki/Actor) |
| 스킬 | 스킬·버프를 GAS를 기준으로 한 스킬 시스템(`AbilitySystem`)으로 다시 구성했다 | [Skill System](https://github.com/osy9611/ProjectT/wiki/Skill-System) |
| 도구 | 테이블 생성기를 CLI로 다시 구성했다. 빌드 흐름을 합치고 결함을 고쳤다 | [TableGenerator](https://github.com/osy9611/ProjectT/wiki/TableGenerator), [Build System](https://github.com/osy9611/ProjectT/wiki/Build-System) |

로컬 저장은 버전이 있는 저장 형식과 원자적 파일 교체로 바꿨지만, 쓰는 곳이 없어 모듈째 삭제했다.

## 리팩토링 판정 기준

판정 기준의 상세 문서는 [REFACTORING_CRITERIA.md](https://github.com/osy9611/ProjectT/blob/main/REFACTORING_CRITERIA.md)다. 아래는 요약이다.

순수 리팩토링은 **외부에서 관찰되는 계약을 유지하면서 내부 구조만 바꾸는 작업**이다. 여기서 계약은 다음을 말한다.

- 반환값
- 콜백 순서
- 예외와 취소의 전달
- 리소스 소유권
- 저장·네트워크 형식
- 공개 API
- Unity 생명주기

결함 수정과 기능 추가는 별도 작업으로 나눴다.

| 기준 | 내용 |
| --- | --- |
| 기능 불변 | 정상 흐름뿐 아니라 오류, 취소, 종료 흐름도 비교한다. 컴파일 성공만으로 동작이 보존됐다고 판단하지 않는다 |
| 가독성 | 기존 스타일을 유지한다. 한 줄짜리 전달용 함수나 동작을 그대로 읽어 주는 주석은 만들지 않는다 |
| 중복 제거 | 입력, 출력, 예외, 취소, 소유권, 실행 시점이 모두 같을 때만 합친다 |
| 책임 분리 | 함수 하나에 변경 이유 하나를 둔다. 공개 진입점은 담당 매니저에 둔다 |
| 유지보수성 | 새 계층을 만들 때는 실제 문제, 기존 구조로 어려운 이유, 추가 비용을 근거로 남긴다 |

작업은 다음 순서로 진행한다.

1. 문제
2. 근거
3. 변경 범위
4. 동작 보존 방법
5. 검증 방법

## 공통 규칙

작업 규칙의 상세 문서는 [AGENTS.md](https://github.com/osy9611/ProjectT/blob/main/AGENTS.md)다. 리팩토링 전체에 영향을 준 규칙은 두 가지다.

- 매니저는 `Global`로만 조회한다. 인자로 넘기거나 필드에 캐싱하지 않고, `SceneBase` 같은 기반 클래스에 매니저 기능을 다시 노출하지 않는다. 수명 토큰이 취소되면 Ready 매니저를 조회할 수는 있어도 새 리소스 로드와 풀 대여는 시작하지 않는다.
- catch는 큰 흐름의 경계에만 둔다. 개별 객체와 호출 단위의 실패는 그대로 전파해 최종 경계에서 한 번 보고한다. catch를 둘 수 있는 위치는 [error-reporting.md](https://github.com/osy9611/ProjectT/blob/main/Docs/error-reporting.md)에 있다.

오류 처리 규칙은 세 단계로 자리 잡았다. Actor, UI, Pool의 try/catch를 지웠고([`1341c564`](https://github.com/osy9611/ProjectT/commit/1341c564)), 입력과 Actor 경로의 오류 집계를 지웠다([`9be754d1`](https://github.com/osy9611/ProjectT/commit/9be754d1)). 마지막으로 Actor와 스킬 시스템의 정리 경로에서 겹친 try/finally를 걷어 내고, 실패한 객체를 격리 상태로 두어 파괴로 정리하게 했다.

## 진행 순서

| 날짜 | 작업 | 대표 커밋 |
| --- | --- | --- |
| 2025-04-28 | Unity 6 Addressable 씬 로딩 대응 | [`d1167faa`](https://github.com/osy9611/ProjectT/commit/d1167faa) |
| 2026-08-24 | DesignGenerator와 TableGenerator 재구성 | [`94f3a7b3`](https://github.com/osy9611/ProjectT/commit/94f3a7b3) |
| 2026-09-09 | `ManagerBase`와 `Global` 생명주기 | [`8673dbc0`](https://github.com/osy9611/ProjectT/commit/8673dbc0) |
| 2026-09-12 | Resource, Scene, Pool | [`1006153e`](https://github.com/osy9611/ProjectT/commit/1006153e), [`f3f27ff1`](https://github.com/osy9611/ProjectT/commit/f3f27ff1) |
| 2026-09-21 | UI 시스템 | [`b12b7512`](https://github.com/osy9611/ProjectT/commit/b12b7512) |
| 2026-09-26 | Notification, Sound, TableManager, 로컬 저장 | [`943f4b74`](https://github.com/osy9611/ProjectT/commit/943f4b74) |
| 2026-09-27 | Controller를 `InputManager`로 이전 | [`56e18d35`](https://github.com/osy9611/ProjectT/commit/56e18d35), [`4bcdd06c`](https://github.com/osy9611/ProjectT/commit/4bcdd06c) |
| 2026-10-03 | 오류 보고와 catch 규칙 | [`1341c564`](https://github.com/osy9611/ProjectT/commit/1341c564), [`88d52596`](https://github.com/osy9611/ProjectT/commit/88d52596) |
| 2026-10-06 | Actor 통합 | [`61799bd4`](https://github.com/osy9611/ProjectT/commit/61799bd4) |
| 2026-10-10 | 스킬·버프를 스킬 시스템으로 재구성 | [`e6af0172`](https://github.com/osy9611/ProjectT/commit/e6af0172), [`ca39853d`](https://github.com/osy9611/ProjectT/commit/ca39853d) |
| 2026-10-11 | BuildMgr 정리와 빌드 결함 수정 | [`cb178d5b`](https://github.com/osy9611/ProjectT/commit/cb178d5b), [`399f82c3`](https://github.com/osy9611/ProjectT/commit/399f82c3) |
| 2026-10-18 | 쓰지 않는 모듈과 API 삭제. 소켓, Costume, 로컬 저장, UIEventHandler, 매니저 훅 3종, 예약 발행 API, Sound 3D 핸들 | [`73c61e11`](https://github.com/osy9611/ProjectT/commit/73c61e11), [`dfceb73a`](https://github.com/osy9611/ProjectT/commit/dfceb73a) |
| 2026-10-18 | Ready 계약 정리, `ActorState` 통합, 스킬 호출 중 반납 거부 | [`8b6dc913`](https://github.com/osy9611/ProjectT/commit/8b6dc913), [`54c14296`](https://github.com/osy9611/ProjectT/commit/54c14296) |
| 2026-10-20 | Unity 프로브를 `Client/Assets/Tests`의 Unity 테스트로 이전 | [`a818f617`](https://github.com/osy9611/ProjectT/commit/a818f617) |

## 작은 리팩토링

한 함수나 한 파일 안에서 끝난 리팩토링이다. 각각 변경 전후의 결과를 비교해 동작 보존을 확인했다.

| 대상 | 결과 |
| --- | --- |
| Notification 다음 프레임 발행 | 0초 예약 발행 경로로 합쳤다. 예약 발행 API는 뒤에 쓰는 곳이 없어 삭제했다 |
| `UISoundTool` | 프리팹 Load, Save, Unload 반복을 없앴다 |
| Sound 공간 음원 슬롯 | 정리 코드 중복을 없앴다 |
| Costume `PartAssetData` | 생성자를 합치고 `ChangeOrAttach`의 책임을 나눴다. Costume 모듈은 뒤에 쓰는 곳이 없어 삭제했다 |
| `BuildMgr` | CLI 파싱을 나누고 업로드 이후 흐름을 합쳤다. 전후 실행 기록이 같다 |
| DesignGenerator | DLL 병합과 복사 분기를 합쳤다. 실행 조합 네 가지를 비교했다 |
| Controller | `ContainsKey` 뒤에 인덱서로 다시 찾던 코드를 `TryGetValue`로 바꿨다 |
| Downloader | 진행 통지 경로를 합쳤다 |
| Notification 구독 해제 | 취소 등록 회수 코드를 합쳤다. 뒤에 구독 해제를 메인 스레드 정리로 바꿔 취소 등록 자체가 없어졌다 |
| TableGenerator | Info와 Infos 생성을 나눴다. 산출물 42개가 바이트 단위로 같다 |

## 작업 방식

리팩토링은 다음 세 규칙으로 진행했다. 규칙의 상세 문서는 [AGENTS.md](https://github.com/osy9611/ProjectT/blob/main/AGENTS.md)의 "작업 진행"이다.

- 백로그 항목은 항목마다 별도 세션에서 진행하고, 원래 세션에는 결과와 다음 작업만 보고한다.
- 커밋, 병합, push는 사용자 승인 뒤에 한다.
- 여러 단계로 나뉘는 작업은 단계마다 patch와 검증 결과를 보고하고, 커밋도 단계별로 나눈다.

## 검증 방식

Unity 의존 코드는 스텁으로 대체하고, 콘솔 테스트에서 실제 제품 소스를 그대로 컴파일해 검증했다. 새로 보장한 동작은 코드를 이전 순서로 되돌렸을 때 해당 테스트가 실패하는지 확인했다. 실행법은 [테스트 문서](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)에 있다.

## 남은 과제

미검증 항목, 결함, 후속 작업은 [남은 과제 문서](https://github.com/osy9611/ProjectT/blob/main/Docs/open-issues.md)에 있다.
