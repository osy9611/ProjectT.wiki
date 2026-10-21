# Open Issues

아직 처리하지 않은 지적과 의도적으로 남긴 결정의 요약이다. 정본은 [open-issues.md](https://github.com/osy9611/ProjectT/blob/main/Docs/open-issues.md)이고 자주 바뀐다. 항목별 위치, 근거, 다시 볼 조건은 정본에서 확인한다.

## 남은 지적

각 지적은 결함, 정리, 구조 중 하나로 분류한다. 영역별 대표 항목은 다음과 같다.

| 영역 | 대표 항목 |
| --- | --- |
| 씬과 코어 | `FirebaseDB.GetBuildVersion`이 `ContinueWith`로 실패를 삼키고 빈 문자열을 돌려준다(결함). 콜백형 `Transition<T>`과 `TransitionAsync`로 씬 전환 공개 진입점이 둘이다 |
| 리소스, 풀, 빌드 | 프로덕션 호출이 없는 공개 멤버가 테스트 때문에 남아 있다. `Build_AOS`, `Build_IOS`, `Build_EXE`가 복사본 세 벌이다 |
| Actor와 스킬 시스템 | `[RequireComponent(typeof(ComPivotAgent))]`가 모든 Actor에 런타임에서 읽지 않는 컴포넌트를 강제한다. 발동 순서가 `BaseSkillAction`과 `SkillActionController`에 나뉘어 있다 |
| UI와 Sound | `SoundManager` 한 클래스에 2D 채널 믹서와 3D 음원 풀이 함께 있다. 씬에 직접 배치한 버튼은 패드로 조작할 수 없다. 운영 sink가 `FileErrorSink` 하나뿐이다 |
| 도구와 테스트 | 7개, 9개 복합 PK 입력에서 `TableGenerator`가 잘못된 타입을 생성해 컴파일에 실패한다(결함). Sound, UI, Skill 콘솔 테스트가 가짜 `Global`을 쓴다 |

## 보류한 결정과 알려진 위험

다음은 검토한 뒤 지금 상태로 두기로 한 결정이다. 각 결정을 다시 볼 조건은 정본에 있다.

- Firebase 실환경 접속, 원격 번들, DownloadOnly는 검증하지 않았다. 배포 저장소가 S3로 바뀔 수 있어 범위에서 뺐다.
- 공개 API로 관찰할 수 없는 내부 상태를 보는 리플렉션 몇 곳이 테스트에 남아 있다.
- 입력 컨텍스트 누수 검사는 Actor가 등록한 컨텍스트만 센다. Actor 밖에서 생긴 누수는 잡지 못한다.
- 스킬·효과 호출과 Status 이벤트 중에는 Actor를 반납할 수 없다. 그래서 효과 틱 안에서 HP가 0이 되어도 바로 반납할 수 없다.
- 효과의 `OnRemove`가 실패하면 효과는 목록에서 빠지지만 `OnEffectRemoved` 이벤트는 나가지 않는다.
- 틱과 `OnUpdate`의 실패는 Actor를 격리하지 않고 `Active`로 둔다.
- 초기화가 `OperationCanceledException` 하나로 실패하면 메시지는 남지만 원래 스택은 UniTask 특성상 복구할 수 없다.
- `UIManager`의 위젯 API 전달과 `AttachWidget`의 롤백 catch는 검토한 뒤 유지했다.
- HUD는 씬 전환이 아니라 Actor가 `ComHudAgent.Release()`로만 반납한다. Actor 반납이 pivot 파괴보다 먼저라는 순서는 계약으로만 있다.
- `PoolManager`는 닫힌 Scope의 대여를 거부하지만 `ResourceManager`는 같은 Scope의 로드를 허용한다.
- 로컬 저장 엔진을 지웠으므로 기존 저장 파일은 읽지 않는다.
- `ManagerHost`의 `Update`와 `Pause` 순회 루프는 합치지 않았다. 합치면 매 프레임 할당이나 분기가 생긴다.
- `ManagerHost` 종료는 여러 오류를 `AggregateException`으로 던지고, `Global`의 보고 경계가 둘이다.
- 테스트 프로젝트마다 있는 `Check` 함수는 합치지 않았다. 합치면 프로젝트 사이에 결합이 생긴다.
- 스킬 시스템(`AbilitySystem`)에는 asmdef가 없어 Assembly-CSharp에 컴파일된다. 코어가 Unity와 테이블에 의존하지 않는 것은 리뷰로 지킨다.

## 작업 방식

항목을 고르고 진행하는 규칙은 [AGENTS.md](https://github.com/osy9611/ProjectT/blob/main/AGENTS.md)를 따른다. 공개 API, 직렬화 데이터, 생명주기 순서가 바뀌는 항목은 착수 전에 확인을 받는다. 테스트 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.
