#  ProjectT Wiki

Project T는 Project J의 기존 시스템을 개선하고 확장하기 위해 진행된 프로젝트입니다.

다양한 프로젝트 경험을 바탕으로 비효율적인 기능을 개선하고 유지보수성을 높이는 것을 목표로 하고있습니다.

전체 리팩토링 과정과 판정 기준은 [Refactoring](https://github.com/osy9611/ProjectT/wiki/Refactoring) 페이지에 정리했습니다.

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
| [ UISystem](https://github.com/osy9611/ProjectT/wiki/UI-System) | Static / Dynamic / System / HUD UI 계층 구조 |
| [ Input System](https://github.com/osy9611/ProjectT/wiki/Input-System) | 단일 InputManager, UI 포커스 기반 입력 게이팅, 콘솔 패드 대응 |
| [ Notification](https://github.com/osy9611/ProjectT/wiki/Notification) | 우선순위·소유자 토큰 기반 이벤트 구독 |
| [ Sound](https://github.com/osy9611/ProjectT/wiki/Sound) | 채널·공간 음원과 핸들 기반 제어 |
| [ Actor](https://github.com/osy9611/ProjectT/wiki/Actor) | 단일 ComBaseActor 생명주기와 풀 연동 |
| [ Skill System](https://github.com/osy9611/ProjectT/wiki/Skill-System) | GAS형 AbilitySystem (Skill, Effect, Tag, Status) |
| [ Client Local Storage](https://github.com/osy9611/ProjectT/wiki/Client-Local-Storage) | 버전 있는 로컬 저장소와 원자적 저장 |

### 도구
| 기능  | 설명 |
|------|------|
| [ TableGenerator](https://github.com/osy9611/ProjectT/wiki/TableGenerator) | 테이블 데이터 자동화 과정 개선 및 다국어 자원 추가 |
| [ BuildSystem](https://github.com/osy9611/ProjectT/wiki/Build-System) | Firebase를 이용한 Addressable Build 및 빌드 시스템 세분화 |

##  프로젝트 목표
1. Proejct J 시스템 개선
  - Project J의 기존 기능을 최적화 및 확장하여 더 효율적인 시스템 구축
2. 기술 향상
  - 다양한 프로젝트 경험을 바탕으로 새로운 기술들을 적용하고 학습합니다. 
3. 코드 품질 향상
  - 유지보수와 확장성이 뛰어난 모듈화된 코드 작성
