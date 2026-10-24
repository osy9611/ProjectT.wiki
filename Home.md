#  ProjectT Wiki

ProjectT는 여러 게임 프로젝트에서 함께 쓰는 공통 기능을 모듈로 제공하는 Unity 프로젝트다. Project J의 시스템에서 프로젝트 전용 로직을 분리해 새 프로젝트가 게임 기능부터 개발할 수 있는 기반을 만든다.

이 위키는 시스템별 현재 구조·사용 계약·연동 흐름과 설계 이유·변경 이력을 다룬다. 매니저 생명주기, Actor·AbilitySystem, 오류 보고의 상세 규칙과 테스트 방법은 저장소의 [Docs](https://github.com/osy9611/ProjectT/tree/main/Docs)를 기준으로 한다.

전체 리팩토링 과정과 판정 기준은 [Refactoring](https://github.com/osy9611/ProjectT/wiki/Refactoring)에서 확인한다. 프로젝트와 모듈 개요, 문서별 역할은 저장소의 README에서 확인한다.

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
| [ UI System](https://github.com/osy9611/ProjectT/wiki/UI-System) | Static / HUD / Dynamic / System UI 계층과 표시 순서 |
| [ Input System](https://github.com/osy9611/ProjectT/wiki/Input-System) | 단일 InputManager, UI 포커스 기반 입력 게이팅, 콘솔 패드 대응 |
| [ Notification](https://github.com/osy9611/ProjectT/wiki/Notification) | 우선순위·소유자 토큰 기반 이벤트 구독 |
| [ Sound](https://github.com/osy9611/ProjectT/wiki/Sound) | 채널·공간 음원과 핸들 기반 제어 |
| [ Actor](https://github.com/osy9611/ProjectT/wiki/Actor) | 단일 ComBaseActor 생명주기와 풀 연동 |
| [ Skill System](https://github.com/osy9611/ProjectT/wiki/Skill-System) | GAS형 AbilitySystem (Skill, Effect, Tag, Status) |

### 도구
| 기능  | 설명 |
|------|------|
| [ TableGenerator](https://github.com/osy9611/ProjectT/wiki/TableGenerator) | 테이블 데이터 자동화 과정 개선 및 다국어 자원 추가 |
| [ BuildSystem](https://github.com/osy9611/ProjectT/wiki/Build-System) | Firebase를 이용한 Addressable Build 및 빌드 시스템 세분화 |

### 저장소 문서

| 문서 | 설명 |
|------|------|
| [테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md) | 콘솔 테스트와 Unity 테스트의 종류와 실행법 |
| [남은 과제](https://github.com/osy9611/ProjectT/blob/main/Docs/open-issues.md) | 남은 지적과 보류한 결정 |

### 제거된 기능의 이력

| 기능 | 상태 |
|------|------|
| [Client Local Storage](https://github.com/osy9611/ProjectT/wiki/Client-Local-Storage) | 저장 엔진과 매니저 등록이 제거되어 현재 런타임에서 사용할 수 없음. 페이지는 이전 구현의 이력 |

## 프로젝트 목표

1. 여러 프로젝트에서 반복되는 기능을 재사용 가능한 모듈로 제공한다.
2. 프로젝트 전용 로직과 공통 기능을 분리해 새 프로젝트가 게임 로직부터 개발할 수 있게 한다.
3. 코드 작성 규칙과 리팩토링 결과를 기록해 사람과 AI가 일관된 구조로 작업하는 방법을 검토한다.
