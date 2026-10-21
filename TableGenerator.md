# TableGenerator

엑셀 기획 데이터를 C# 테이블 클래스, protobuf 바이너리, 다국어 데이터로 바꾸는 독립 CLI 생성기(`DesignGenerator`)다. GUI인 `DesignTool`은 이 CLI를 자식 프로세스로 실행하고 출력만 보여 준다.

## Project J에서 무엇이 문제였나

테이블 생성이 Unity Editor에 의존해서 데이터를 바꿀 때마다 번거로웠다. 클래스는 String Format으로 생성해 생성 코드를 읽기 어려웠고, 다국어 데이터는 지원하지 않았다. Project T 초기 버전도 생성기 본체가 큰 단일 파일 위주였고, 생성 테이블은 PK를 `ArraySegment<byte>`로 직렬화해 키로 쓰면서 별도 비교자가 필요했다.

## 구조

Project J의 생성 과정이다.

![Project J의 TableGenerator 과정](https://github.com/user-attachments/assets/bdb290de-8bc6-4485-a432-1e787ebf91bc)

Project T의 생성 과정이다.

![Project T의 TableGenerator 과정](https://github.com/user-attachments/assets/50e0c595-83bf-4ff5-b777-1fd514bc19df)

```text
Tools/DesignGenerator/
├─ DesignGenerator/          CLI
│  ├─ Program.cs             명령 분기, 플래그, 종료 코드, DLL 배치
│  ├─ Core/                  식별자 검사, 변경 시에만 쓰기, DiagnosticBag
│  ├─ Enum/                  enum.xlsx에서 DesignEnum.cs 생성
│  ├─ Table/                 TableCreator, TableGenerator, TableValidator
│  ├─ DataManager/           DataMgr, DataMessageSerializer 생성
│  ├─ Localize/              StringDef, LocalData 생성
│  └─ Util/                  Excel COM의 XML 변환, Roslyn DLL 컴파일, DLL 복사·병합
└─ DesignTool/               GUI. DesignGenerator.exe 실행과 출력 표시만 담당
```

| 명령 | 입력 | 출력 |
| --- | --- | --- |
| `Enum <dataPath> <outputPath>` | `Enum/enum.xlsx` | `Automation/Enum/DesignEnum.cs` |
| `TableCreate <dataPath> <tableName\|null>` | `table명세서.xlsx` | `Table/Tables` 아래 테이블 엑셀 |
| `TableGenerate <dataPath> <outputPath> <All\|One> [tableName]` | 테이블 XML | 테이블 C#, `DataMgr.dll`, `Automation/Table` 바이너리 |
| `Local <dataPath> <outputPath>` | 다국어 데이터 | `LocalData.dll`, 언어별 바이너리 |

옵션은 `--full`(기본은 변경된 엑셀만 처리), `--format=json`, `--warn-as-error`, `--merge`다.

## 핵심 계약

| 계약 | 내용 |
| --- | --- |
| 종료 코드 | 성공은 0, 실패는 1, 사용법 오류는 2다. 진단은 텍스트나 `--format=json`으로 출력한다 |
| `TableGenerate` 순서 | 검증, 진단 보고, DataMgr와 Serializer 생성, `DataMgr.dll` 컴파일, DLL 배치, 테이블 바이너리 내보내기 순서다. 검증이 실패하면 코드와 데이터를 만들지 않고 1을 반환한다 |
| 생성 파일 | 내용이 같으면 다시 쓰지 않아 수정 시각이 유지된다 |
| 키 형식 | PK가 0개면 `System.Byte`, 1개면 그 컬럼 타입, 2개 이상이면 `ValueTuple`이다. 7개를 넘는 PK는 `ValueTuple`을 중첩한다 |
| 삽입과 초기화 | `Insert`는 중복 PK면 false를 반환하고 아무것도 바꾸지 않는다. `Initialize`는 중복 PK면 예외를 던지고, 새 인덱스를 다 만든 뒤에만 교체하므로 실패해도 기존 인덱스가 남는다 |

이 생성기는 Docs 문서가 따로 없다. 콘솔 테스트 범위는 `Tools/RefactoringTests/README.md`에 있다.

## 설계 결정

**생성기를 Unity 밖의 CLI로 옮긴다.** 데이터 변경에 Unity Editor를 띄울 필요가 없고, 종료 코드와 JSON 진단으로 CI에서 결과를 판단할 수 있다. GUI는 CLI를 실행만 하므로 생성 로직이 한 곳에 있다.

**String Format 대신 CodeDom으로 코드를 생성한다.** 생성할 코드의 구조가 생성기 코드에 드러나 읽고 고치기 쉽다.

**PK를 바이트 배열이 아닌 타입 키로 쓴다.** 키마다 바이트 배열을 만들고 비교자로 비교하던 방식을 없앴다. 키 타입이 컬럼 타입 그대로 드러난다.

**ILRepack 병합은 기본으로 끈다.** 병합 산출물은 PE 리소스 섹션이 비어 Unity가 로드하지 못한다. Roslyn이 만든 DLL은 정상이라 그대로 복사하고, 병합은 `--merge` 옵션으로 남겨 산출물을 검사한다.

**`Insert`와 `Initialize`를 공통 삽입 함수로 합치지 않았다.** 같은 Dictionary 코드지만 실패 정책(false 반환과 예외 후 기존 인덱스 유지)과 교체 시점이 다르다. Info·Infos 생성 함수는 private 함수 6개로 나눴지만 새 클래스나 생성 프레임워크는 추가하지 않았다.

## 대표 코드

PK가 2개 이상일 때의 키 타입이다. 7개씩 끊어 나머지를 중첩한다. `Tools/DesignGenerator/DesignGenerator/Table/TableGenerator.cs`

```csharp
private static string BuildCompositeKeyType(List<TablePKData> pks, int startIndex)
{
    int count = Math.Min(7, pks.Count - startIndex);
    var types = new List<string>(count + 1);
    for (int i = 0; i < count; i++)
        types.Add(DefineType.ConverSystemTypeName(pks[startIndex + i].Type));

    if (startIndex + count < pks.Count)
        types.Add(BuildCompositeKeyType(pks, startIndex + count));

    return $"System.ValueTuple<{string.Join(", ", types)}>";
}
```

생성된 `Initialize`다. 새 인덱스를 지역 변수로 만든 뒤 마지막에 교체한다. `DesignTable/Data/Table/Client/monster_deploy.cs`

```csharp
public void Initialize()
{
    var newDatas = new Dictionary<System.ValueTuple<System.Int16, System.Int16>, monster_deployInfo>();
    var newListData = new Dictionary<System.Int16, List<monster_deployInfo>>();
    foreach (var data in dataInfo)
    {
        System.ValueTuple<System.Int16, System.Int16> key = new System.ValueTuple<System.Int16, System.Int16>(data.mon_fieldType, data.mon_id);
        if (newDatas.ContainsKey(key))
            throw new InvalidOperationException("Duplicate primary key in table 'monster_deploy': " + key);
        newDatas.Add(key, data);
        // ... listData 인덱스 구성
    }
    datas = newDatas;
    listData = newListData;
}
```

## 이력

- 2026-08-24 생성기를 Core, DataManager, Enum, Localize, Table, Util로 나누고 진단과 변경분 처리를 넣었다([`94f3a7b3`](https://github.com/osy9611/ProjectT/commit/94f3a7b354ced13b3b4f6608b7d6396f27fe1fc1)).
- 2026-08-30 단일 파일 생성기를 지우고 새 구조로 교체했다. `DesignTool`을 실행기와 설정으로 다시 썼다([`1bc5987e`](https://github.com/osy9611/ProjectT/commit/1bc5987eadb18b1f9d501a4cbad2bff0830eeb94)).
- 2026-09-26 `ArraySegment<byte>` 키를 타입 키 Dictionary로 바꾸고, `Initialize`를 새 인덱스를 만든 뒤 교체하는 방식으로 바꿨다([`3ac79e85`](https://github.com/osy9611/ProjectT/commit/3ac79e8561785cca09241667d3f85cd4f9b5d71e)).
- 2026-09-27 약 248줄이던 `GenerateInfoData`를 진입점과 private 함수 6개로 나누고, 두 명령에 반복되던 DLL 배치 분기를 `DeployDllsInternal`로 합쳤다([`156ecc82`](https://github.com/osy9611/ProjectT/commit/156ecc8287008e77f4b6ee363fa2e0bb34fd3d34)).

## 검증과 남은 과제

- 검증: `Tools/RefactoringTests/run-table-generator.ps1`이 다룬다. `Tools/run-tests.ps1`에 포함되지 않으므로 생성기를 바꿀 때 따로 실행한다. 실행법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)과 [testing.md](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md)에 있다.
- 남은 과제: 복합 PK 7개·9개 입력에서 생성 코드가 컴파일되지 않는 결함이 있고, enum 생성기의 레거시 모델과 큰 `ExcelIO.cs`가 남아 있다. 전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
