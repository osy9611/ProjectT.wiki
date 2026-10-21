# ProjectT 위키

ProjectT는 Project J의 기존 시스템을 개선하고 확장하는 Unity 프로젝트다. 여러 프로젝트에서 겪은 비효율을 고치고, 유지보수하기 쉬운 구조로 다시 짜는 것이 목표다. 이 위키는 시스템마다 무엇이 문제였고 왜 지금 구조를 골랐는지 설명한다. 세부 계약은 저장소의 `Docs/` 문서가 정본이다.

## 어디서부터 읽을까

리팩토링 이력과 판정 기준은 [Refactoring](https://github.com/osy9611/ProjectT/wiki/Refactoring)에 있다. 각 시스템 페이지의 "설계 결정"이 고른 구조와 버린 대안을 정리한다. 테스트 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing), 남은 과제는 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.

## 시스템 지도

### 기반 시스템

| 페이지 | 설명 |
| --- | --- |
| [Manager Lifecycle](https://github.com/osy9611/ProjectT/wiki/Manager-Lifecycle) | `Global` 진입점, 매니저 상태, 순차 초기화와 역순 종료 |
| [ResourceManager](https://github.com/osy9611/ProjectT/wiki/ResourceManager) | UniTask 비동기 로딩, `ResourceScope` 단위 수명 관리 |
| [SceneManager](https://github.com/osy9611/ProjectT/wiki/SceneManager) | 씬 Scope, 고정된 전환 단계와 실패 롤백 |
| [Pool System](https://github.com/osy9611/ProjectT/wiki/Pool-System) | Scope 단위 오브젝트 풀과 대여·반납 계약 |
| [Error Reporter](https://github.com/osy9611/ProjectT/wiki/Error-Reporter) | 오류 보고 진입점 하나, 지문 단위 중복 제거 |

### 게임 시스템

| 페이지 | 설명 |
| --- | --- |
| [UI System](https://github.com/osy9611/ProjectT/wiki/UI-System) | Static, Dynamic, System 세 종류의 위젯과 HUD 레이어 |
| [Input System](https://github.com/osy9611/ProjectT/wiki/Input-System) | `InputManager` 하나, UI 포커스에 따른 입력 차단, 콘솔 패드 대응 |
| [Notification](https://github.com/osy9611/ProjectT/wiki/Notification) | `Subscribe`·`Publish` 두 API, 소유자 토큰으로 구독 수명 관리 |
| [Sound](https://github.com/osy9611/ProjectT/wiki/Sound) | 2D 채널과 공간 음원 풀. 빈 음원이 없으면 `PlayAt`이 false를 돌려준다 |
| [Actor](https://github.com/osy9611/ProjectT/wiki/Actor) | `ComBaseActor` 하나의 생명주기와 풀 연동 |
| [Skill System](https://github.com/osy9611/ProjectT/wiki/Skill-System) | GAS를 기준으로 한 스킬 시스템(`AbilitySystem`). 스킬, 효과, 태그, Status |

### 도구

| 페이지 | 설명 |
| --- | --- |
| [TableGenerator](https://github.com/osy9611/ProjectT/wiki/TableGenerator) | 테이블 데이터 자동화 개선과 다국어 자원 추가 |
| [Build System](https://github.com/osy9611/ProjectT/wiki/Build-System) | Firebase를 쓰는 Addressable 빌드와 빌드 단계 분리 |

### 검증과 과제

| 페이지 | 설명 |
| --- | --- |
| [Testing](https://github.com/osy9611/ProjectT/wiki/Testing) | 콘솔 테스트와 Unity 테스트의 종류와 실행법 |
| [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues) | 남은 지적과 보류한 결정 요약 |

## 설계 문서

위키는 요약이다. 지금 코드 기준의 정본은 저장소의 다음 문서다.

| 문서 | 내용 |
| --- | --- |
| [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md) | 진입점, 매니저 9개의 초기화·종료 순서, 매니저별 공개 진입점, 어셈블리, 빌드 |
| [actor-lifecycle.md](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md) | `ComBaseActor`의 상태와 전이, 스폰 종료, 격리 상태 |
| [ability-system.md](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md) | 스킬 시스템의 스킬·효과·태그·Status 규칙과 테이블 어댑터 |
| [error-reporting.md](https://github.com/osy9611/ProjectT/blob/main/Docs/error-reporting.md) | `ErrorReporter` 구조, 보고 경로, catch 위치 |
| [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md) | 테스트 실행법, 기준선, 시스템별 테스트 |
| [open-issues.md](https://github.com/osy9611/ProjectT/blob/main/Docs/open-issues.md) | 남은 지적과 보류한 결정의 전체 목록 |
| [AGENTS.md](https://github.com/osy9611/ProjectT/blob/main/AGENTS.md) | 작업 규칙. 변경 범위, 매니저 접근, 비동기, 오류 처리, 검증과 보고 |
| [REFACTORING_CRITERIA.md](https://github.com/osy9611/ProjectT/blob/main/REFACTORING_CRITERIA.md) | 리팩토링 판정 기준. 착수 근거와 다섯 가지 필수 기준 |

## 프로젝트 목표

1. Project J 시스템 개선. 기존 기능을 최적화하고 확장해 더 효율적인 구조를 만든다.
2. 기술 향상. 여러 프로젝트 경험을 바탕으로 새 기술을 적용하고 익힌다.
3. 코드 품질 향상. 유지보수와 확장이 쉬운 모듈 단위 코드를 쓴다.
