#  ProjectT Wiki

Project T는 Project J의 기존 시스템을 개선하고 확장하기 위해 진행된 프로젝트입니다.

다양한 프로젝트 경험을 바탕으로 비효율적인 기능을 개선하고 유지보수성을 높이는 것을 목표로 하고있습니다.

전체 리팩토링 과정과 판정 기준은 [Refactoring](https://github.com/osy9611/ProjectT/wiki/Refactoring), 테스트 실행법과 현재 기준선은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing), 남은 과제는 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues) 페이지에 정리했습니다.

##  주요 기술 정리

### 기반 시스템
| 기능  | 설명 |
|------|------|
| [ Manager Lifecycle](https://github.com/osy9611/ProjectT/wiki/Manager-Lifecycle) | Global 진입점, 매니저 상태·순차 초기화·역순 종료 |
| [ ResourceManager](https://github.com/osy9611/ProjectT/wiki/ResourceManager) | UniTask 비동기 로딩, ResourceScope 기반 수명 관리 |
| [ SceneManager](https://github.com/osy9611/ProjectT/wiki/SceneManager) | 씬별 Scope, 고정된 전환 단계와 실패 롤백 |
| [ Pool System](https://github.com/osy9611/ProjectT/wiki/Pool-System) | Scope 단위 오브젝트 풀과 대여·반납 계약 |
| [ Error Reporter](https://github.com/osy9611/ProjectT/wiki/Error-Reporter) | 오류 보고 단일 진입점, 지문 기반 중복 제거 |

### 게임 시스템
| 기능  | 설명 |
|------|------|
| [ UISystem](https://github.com/osy9611/ProjectT/wiki/UI-System) | Static / Dynamic / System 3종 위젯과 HUD 레이어 |
| [ Input System](https://github.com/osy9611/ProjectT/wiki/Input-System) | 단일 InputManager, UI 포커스 기반 입력 게이팅, 콘솔 패드 대응 |
| [ Notification](https://github.com/osy9611/ProjectT/wiki/Notification) | `Subscribe`·`Publish` 두 API, 소유자 토큰으로 구독 수명 관리 |
| [ Sound](https://github.com/osy9611/ProjectT/wiki/Sound) | 2D 채널과 `PlayAt` 공간 음원 풀(빈 음원이 없으면 false 반환) |
| [ Actor](https://github.com/osy9611/ProjectT/wiki/Actor) | 단일 ComBaseActor 생명주기와 풀 연동 |
| [ Skill System](https://github.com/osy9611/ProjectT/wiki/Skill-System) | GAS형 AbilitySystem (Skill, Effect, Tag, Status) |

### 도구
| 기능  | 설명 |
|------|------|
| [ TableGenerator](https://github.com/osy9611/ProjectT/wiki/TableGenerator) | 테이블 데이터 자동화 과정 개선 및 다국어 자원 추가 |
| [ BuildSystem](https://github.com/osy9611/ProjectT/wiki/Build-System) | Firebase를 이용한 Addressable Build 및 빌드 시스템 세분화 |
| [ Testing](https://github.com/osy9611/ProjectT/wiki/Testing) | .NET 콘솔 테스트와 Unity Test Runner 실행법, 현재 기준선 |
| [ Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues) | 남은 지적과 보류한 결정 요약 |

##  설계 문서

위키는 요약이고, 현재 코드 기준의 원문은 저장소의 다음 문서다.

| 문서 | 내용 |
|------|------|
| [architecture.md](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md) | 진입점과 매니저 9개의 초기화·종료 순서, 매니저별 공개 진입점, 어셈블리, 테스트, 빌드 |
| [actor-lifecycle.md](https://github.com/osy9611/ProjectT/blob/main/Docs/actor-lifecycle.md) | `ComBaseActor` 상태 전이와 실패 처리 |
| [ability-system.md](https://github.com/osy9611/ProjectT/blob/main/Docs/ability-system.md) | Skill·Stat 코어와 테이블 어댑터의 구조와 계약 |
| [error-reporting.md](https://github.com/osy9611/ProjectT/blob/main/Docs/error-reporting.md) | ErrorReporter 구성과 오류 보고 경로 |
| [open-issues.md](https://github.com/osy9611/ProjectT/blob/main/Docs/open-issues.md) | 남은 지적과 보류한 결정의 전체 목록 |
| [AGENTS.md](https://github.com/osy9611/ProjectT/blob/main/AGENTS.md) | 작업 규칙: 변경 범위, 매니저 접근, 비동기, 오류 처리, 검증과 보고 |
| [REFACTORING_CRITERIA.md](https://github.com/osy9611/ProjectT/blob/main/REFACTORING_CRITERIA.md) | 리팩토링 판정 기준: 착수 근거와 다섯 가지 필수 기준 |

##  프로젝트 목표
1. Project J 시스템 개선
  - Project J의 기존 기능을 최적화 및 확장하여 더 효율적인 시스템 구축
2. 기술 향상
  - 다양한 프로젝트 경험을 바탕으로 새로운 기술들을 적용하고 학습합니다. 
3. 코드 품질 향상
  - 유지보수와 확장성이 뛰어난 모듈화된 코드 작성
