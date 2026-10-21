# Open Issues

<aside>

아직 처리하지 않은 지적(A)과 의도적으로 남긴 결정(B)의 요약이다. 원문은 [open-issues.md](https://github.com/osy9611/ProjectT/blob/main/Docs/open-issues.md)이고 자주 바뀐다. 항목별 위치, 근거, 다시 볼 조건은 원문에서 확인한다.

</aside>

### 개요

- 코드 품질 백로그 1~28번은 모두 끝났다. 남은 지적과 보류 결정의 현재 목록은 [open-issues.md](https://github.com/osy9611/ProjectT/blob/main/Docs/open-issues.md)에 있다.
- 지적의 성격은 결함, 정리, 구조 중 하나다.
- 공개 API, 직렬화 데이터, 생명주기 순서가 바뀌는 항목은 [AGENTS.md](https://github.com/osy9611/ProjectT/blob/main/AGENTS.md)에 따라 착수 전에 확인을 받는다.

### A. 남은 지적

| 영역 | 항목 수 | 대표 항목 |
| --- | --- | --- |
| 씬과 코어 | 9 | `FirebaseDB.GetBuildVersion`이 `ContinueWith`로 실패를 삼키고 빈 문자열을 돌려준다(결함). 콜백형 `Transition<T>`과 `TransitionAsync`로 공개 진입점이 둘이다 |
| 리소스, 풀, 빌드 | 6 | 프로덕션 호출이 없는 공개 멤버가 테스트 때문에 남아 있다. `Build_AOS`·`Build_IOS`·`Build_EXE`가 복사본 세 벌이다 |
| Actor와 AbilitySystem | 6 | `[RequireComponent(typeof(ComPivotAgent))]`가 모든 Actor에 런타임에서 읽지 않는 컴포넌트를 강제한다. 발동 순서가 `BaseSkillAction`과 `SkillActionController`에 나뉘어 있다 |
| UI와 Sound | 6 | `SoundManager` 한 클래스에 2D 채널 믹서와 3D 음원 풀이 함께 있다. 씬에 직접 배치한 버튼은 패드로 조작할 수 없다. 운영 sink가 `FileErrorSink` 하나뿐이다 |
| 도구와 테스트 | 11 | 7개·9개 복합 PK 입력에서 `TableGenerator`가 잘못된 타입을 생성해 컴파일에 실패한다(결함). Sound·UI·Skill 테스트가 가짜 `Global`을 쓴다 |

### B. 보류 결정과 알려진 위험

- Firebase 실환경
- 25에서 유지한 리플렉션
- 28 컨텍스트 누수 검사 축소
- 20 콜백 중 반납 거부
- 25a OnRemove 실패 시 이벤트 없음
- 25b 틱 실패 비격리
- 22e 초기화 OCE 스택
- UI F5·F7a 유지
- 15 HUD 소유권
- 02 F4 닫힌 Scope로의 리소스 로드
- 13 LocalStorage 삭제
- 8 디스패치 루프 2개
- 21 StopAllSpatialSounds 집계
- 22b 종료 오류
- 24 Build Profile
- Check 하네스 미통합
- AbilitySystem asmdef 없음

### 작업 방식

- 항목 하나를 별도 세션에서 진행하고, 착수 전에 선택지를 정리해 확인을 받는다.
- 시작 전과 끝난 뒤 `Tools/run-tests.ps1`을 실행해 기준선과 비교한다. 씬, 풀, UI, 입력에 닿으면 Unity Test Runner 테스트 4개도 전후로 실행한다. 실행법과 기준선은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing) 페이지에 있다.
