# Testing

ProjectT의 테스트는 콘솔 테스트와 Unity 테스트 두 종류다. 작업 전후에 같은 테스트를 실행해 결과를 비교하는 것이 기본 검증 절차다. 실행법, 기준선 수치, 시스템별 테스트 대응표의 정본은 [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)다.

## 두 종류의 테스트

콘솔 테스트는 `Tools/` 아래 dotnet 프로젝트다. Unity 없이 실제 제품 소스를 UnityEngine 스텁과 함께 컴파일해 실행한다. 매니저 생명주기를 다루는 프로젝트는 가짜 대신 실제 `Global.cs`, `ManagerHost.cs`, `ManagerBase.cs`를 컴파일한다.

Unity 테스트는 `Client/Assets/Tests/Editor`의 EditMode 테스트다. 실제 에디터에서 Play Mode에 들어가 `Client/Assets/Tests/Probes`의 프로브를 실행하고, 프로브 결과를 단언한다. 프리팹 편집 도구처럼 Play Mode가 필요 없는 경로는 에디터에서 바로 검사한다.

## 실행

저장소 루트에서 콘솔 테스트 전체를 실행한다.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File Tools/run-tests.ps1
```

Unity 테스트는 Unity 에디터의 **Window > General > Test Runner**에서 **EditMode** 탭을 열고 실행한다. 테스트가 씬을 바꾸므로 열린 씬을 먼저 저장한다.

## 언제 무엇을 실행하나

모든 변경은 작업 전후에 `run-tests.ps1`을 실행해 기준선과 비교한다. 씬, 풀, UI, 입력에 닿는 변경은 Unity 테스트도 전후로 실행한다. 시스템별로 어떤 테스트가 어떤 제품 소스를 컴파일하는지는 [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)의 시스템별 테스트 표에 있다.

새로 보장한 동작은 코드를 이전 순서로 되돌렸을 때 해당 테스트가 실패하는지도 확인한다. 테스트가 동작을 실제로 붙잡고 있는지 보기 위해서다.

## 남은 과제

Sound, UI, Skill 콘솔 테스트는 아직 실제 `Global` 대신 가짜 `Global`을 쓴다. 이 항목과 프로브 전용 계측 같은 테스트 쪽 지적은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
