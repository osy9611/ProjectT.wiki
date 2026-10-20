# TableGenerator

<aside>

엑셀 기획 데이터를 C# 테이블 클래스, protobuf 바이너리, 다국어 데이터로 변환하는 생성기다. Project J의 Unity Editor 의존 방식을 독립 CLI(DesignGenerator)로 옮기고, 생성 테이블의 키를 바이트 배열에서 타입 키 Dictionary로 바꿨다.

</aside>

### 개요

| 항목 | 내용 |
| --- | --- |
| 실행 | `DesignGenerator.exe` CLI. 명령 4개(`Enum` / `TableCreate` / `TableGenerate` / `Local`). GUI(DesignTool)는 exe를 자식 프로세스로 실행만 한다 |
| 코드 생성 | String Format 대신 CodeDom |
| 생성 테이블 | `{Table}Info`(행) + `{Table}Infos`(컨테이너). PK는 타입 그대로 또는 `ValueTuple`을 키로 쓰는 Dictionary |
| 결과 전달 | 종료 코드 `0 성공 / 1 실패 / 2 사용법 오류`, 진단은 텍스트 또는 `--format=json` |
| DLL 배치 | 생성 DLL을 그대로 복사. ILRepack 병합은 `--merge`일 때만(기본 끔) |

### 기존 문제

> Project J의 TableGenerator 방식은 다음과 같은 한계를 가지고 있었다.

- 테이블 데이터 변경 시 Unity Editor에 의존해 번거로웠다.
- String Format 방식으로 클래스를 생성해 가독성이 떨어졌다.
- 다국어 로컬라이징 기능이 없었다.

Project T 초기 버전에도 정리할 부분이 남아 있었다.

- 생성기 본체가 `Util.cs`(730줄), `TableGenerator.cs`(580줄) 같은 큰 단일 파일 위주였다.
- 생성 테이블이 PK를 `ArraySegment<byte>`로 직렬화해 키로 썼다. 키마다 바이트 배열을 만들고 별도 비교자(`DataComparer`)가 필요했다.
- `GenerateInfoData` 한 함수(약 248줄)가 Info 필드·생성자, Infos 저장소, Insert, Initialize, 조회, 참조 연결, 파일 출력을 모두 처리했다.

### 현재 구조

- Project J의 TableGenerator 과정

  ![image](https://github.com/user-attachments/assets/bdb290de-8bc6-4485-a432-1e787ebf91bc)

- Project T의 TableGenerator 과정

  ![image](https://github.com/user-attachments/assets/50e0c595-83bf-4ff5-b777-1fd514bc19df)

```text
Tools/DesignGenerator/
├─ DesignGenerator/          CLI
│  ├─ Program.cs             명령 분기, 플래그, 종료 코드, DLL 배치
│  ├─ Core/                  식별자 검사, 변경 시에만 쓰기, DiagnosticBag
│  ├─ Enum/                  enum.xlsx → DesignEnum.cs
│  ├─ Table/                 TableCreator, TableGenerator, TableValidator
│  ├─ DataManager/           DataMgr, DataMessageSerializer 생성
│  ├─ Localize/              StringDef + LocalData 생성
│  └─ Util/                  Excel COM → XML, Roslyn DLL 컴파일, DLL 복사/병합
└─ DesignTool/               GUI. DesignGenerator.exe 실행과 출력 표시만 담당
```

| 명령 | 입력 → 출력 |
| --- | --- |
| `Enum <dataPath> <outputPath>` | `Enum/enum.xlsx` → `Automation/Enum/DesignEnum.cs` |
| `TableCreate <dataPath> <tableName\|null>` | `table명세서.xlsx` → `Table/Tables` 테이블 엑셀 |
| `TableGenerate <dataPath> <outputPath> <All\|One> [tableName]` | 테이블 XML → 테이블 C#, DataMgr.dll, `Automation/Table` 바이너리 |
| `Local <dataPath> <outputPath>` | 다국어 데이터 → LocalData.dll, 언어별 바이너리 |

옵션은 `--full`(기본은 변경된 엑셀만), `--format=json`, `--warn-as-error`, `--merge`다.

### 핵심 계약·흐름

- **TableGenerate 순서**: 검증(Load/LoadAll) → 진단 보고 → DataMgr·Serializer 생성 → `DataMgr.dll` 컴파일 → DLL 배치 → 테이블 바이너리 내보내기. 검증에 실패하면 코드와 데이터를 만들지 않고 1을 반환한다.
- **생성 파일**: 내용이 같으면 다시 쓰지 않는다(수정 시각 유지).
- **Insert와 Initialize는 실패 정책이 다르다.**
  - `Insert`: 중복 PK면 false를 반환하고 행·인덱스를 바꾸지 않는다.
  - `Initialize`: 중복 PK나 null 문자열 키면 예외. 새 인덱스를 로컬에 만들고 성공해야 교체하므로 실패해도 기존 인덱스가 남는다.
- **키 형식**: PK 0개는 `System.Byte`, 1개는 해당 타입, 2개 이상은 `ValueTuple`(7개 초과분은 중첩).
- **ILRepack 기본 비활성**: 병합 산출물은 PE 리소스 섹션이 비어 Unity가 로드하지 못한다. Roslyn이 만든 `DataMgr.dll`/`LocalData.dll`은 정상이라 그대로 복사한다. `--merge` 산출물은 `ValidateForUnity`가 검사한다.
- **로컬라이징**: `StringDef` enum과 `LocalData`(`Dictionary<StringDef, string>`)를 생성한다. 런타임은 언어별 byte 파일을 `LoadData`로 읽는다.

### 주요 코드

**로컬라이징 LocalData 생성(CodeDom)** — `Tools/DesignGenerator/DesignGenerator/Localize/LocalizeGenerator.cs`

```csharp
var dicVar = new CodeMemberField("Dictionary<StringDef,string>", "localString")
{
    Attributes = MemberAttributes.Public,
    InitExpression = new CodeSnippetExpression("new Dictionary<StringDef,string>()"),
};
dicVar.CustomAttributes.Add(new CodeAttributeDeclaration(
    "ProtoMember", new CodeAttributeArgument(new CodePrimitiveExpression(1))));
classData.Members.Add(dicVar);

var loadFunc = new CodeMemberMethod
{
    Attributes = MemberAttributes.Public | MemberAttributes.Final,
    Name = "LoadData",
};
loadFunc.Parameters.Add(new CodeParameterDeclarationExpression(
    new CodeTypeReference(typeof(byte[])), "buffer"));
loadFunc.Statements.Add(new CodeSnippetStatement(Tab.TAB3 + "System.IO.MemoryStream stream = new System.IO.MemoryStream(buffer);"));
loadFunc.Statements.Add(new CodeSnippetStatement(Tab.TAB3 + "localString = ProtoBuf.Serializer.Deserialize<LocalData>(stream).localString;"));
classData.Members.Add(loadFunc);
// ... Insert(int type, string lang): 중복이면 false, Get(StringDef id): 없으면 string.Empty
```

**PK로 키 타입 결정** — `Tools/DesignGenerator/DesignGenerator/Table/TableGenerator.cs`

```csharp
private static string BuildKeyType(List<TablePKData> pks)
{
    if (pks.Count == 0)
        return "System.Byte";
    if (pks.Count == 1)
        return DefineType.ConverSystemTypeName(pks[0].Type);

    return BuildCompositeKeyType(pks, 0);
}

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

**생성 결과(복합 PK + 목록 인덱스)** — `DesignTable/Data/Table/Client/monster_deploy.cs`

```csharp
public Dictionary<System.ValueTuple<System.Int16, System.Int16>, monster_deployInfo> datas = new Dictionary<System.ValueTuple<System.Int16, System.Int16>, monster_deployInfo>();

public Dictionary<System.Int16, List<monster_deployInfo>> listData = new Dictionary<System.Int16, List<monster_deployInfo>>();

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

### 리팩토링 기록

| 커밋 | 내용 |
| --- | --- |
| [`94f3a7b3`](https://github.com/osy9611/ProjectT/commit/94f3a7b354ced13b3b4f6608b7d6396f27fe1fc1) · [`54ef46eb`](https://github.com/osy9611/ProjectT/commit/54ef46eb9c6ea5f31ad7f21dcc363c55ab406655) | Core/DataManager/Enum/Localize/Table/Util로 재구성, 진단(DiagnosticBag), 변경분만 처리 |
| [`1bc5987e`](https://github.com/osy9611/ProjectT/commit/1bc5987eadb18b1f9d501a4cbad2bff0830eeb94) | 기존 단일 파일 생성기 제거, 새 구조로 교체. DesignTool을 실행기(Runner)와 설정으로 재작성 |
| [`3ac79e85`](https://github.com/osy9611/ProjectT/commit/3ac79e8561785cca09241667d3f85cd4f9b5d71e) | `ArraySegment<byte>` 키 → 타입 키 Dictionary. Initialize를 로컬 구성 후 교체로 변경 |
| [`156ecc82`](https://github.com/osy9611/ProjectT/commit/156ecc8287008e77f4b6ee363fa2e0bb34fd3d34) | A3 Info/Infos 생성 분리, R6 DLL 배치 분기 통합 |

- **String Format → CodeDom**: 생성 코드의 구조를 코드로 표현해 가독성과 유지보수성을 높였다.
- **타입 키 Dictionary**: 키마다 바이트 배열을 만들고 비교자로 비교하던 방식을 없앴다. 키 타입이 컬럼 타입 그대로 드러난다.
- **ILRepack 기본 비활성**: 병합 DLL을 Unity가 로드하지 못해 기본값을 복사로 바꿨다. 병합은 옵션으로 남기고 산출물을 검사한다.
- **A3 Info/Infos 분리**: `GenerateInfoData`는 16줄 진입점만 남기고 Info 클래스, Infos 클래스, Insert, Initialize, 조회, 참조 연결 생성을 private 함수 6개로 나눴다. 새 클래스나 생성 프레임워크는 추가하지 않았다.
  - 기각: Insert와 Initialize를 공통 삽입 함수로 합치는 안. 같은 Dictionary 코드지만 실패 정책(false 반환 / 예외 후 기존 인덱스 유지)과 교체 시점이 다르다.
- **R6 DLL 배치 통합**: `RunTableGenerate`와 `RunLocal`에 반복되던 병합/복사 분기를 `DeployDllsInternal`로 합쳤다. 병합 기본값, `Design.dll` 이름, 호출 시점, 예외 전파는 그대로다.

### 검증

`Tools/RefactoringTests` (기록값). `RefactoringTests/run-table-generator.ps1`은 `Tools/run-tests.ps1`에 포함되지 않으므로 생성기를 바꿀 때 따로 실행한다. 실행 방법은 [Testing](https://github.com/osy9611/ProjectT/wiki/Testing)에 있다.

| 항목 | 결과 |
| --- | --- |
| A3 전후 산출물 | 생성 C# 21개, protobuf 데이터 19개, 기존 오류 진단 2개가 바이트 단위로 동일 |
| A3 생성 코드 실행 | 생성 C# 컴파일, protobuf 양방향 읽기 호환, 중복 키·null 키·참조 연결 assertion 통과 |
| R6 실제 실행 | TableGenerate/Local × 병합 유무 4조합, 전후 종료 코드와 파일 구성 동일 |

### 남은 과제

- 복합 PK 7·9개 생성 코드 컴파일 오류(기존 결함)
- 생성 DLL 비결정적 컴파일(deterministic 적용 여부 결정)
- `--merge` 병합 산출물의 Unity 로드 불가
- `Enum/EnumGenerator.cs`에 레거시 `EnumInfo` 모델과 `ToLegacy`, DOM 리더 `XmlDocumentEnumRecordSource`, 호출 없는 `Create`가 남아 있다. `SetEnumInfo`가 진단을 `Console.Write`로 바로 출력해 `--format=json`에 enum 오류가 빠진다
- `Util/ExcelIO.cs`가 889줄이고 죽은 함수가 있다. `DesignGenerator.csproj`가 ILRepack·Costura·Fody를 참조한다
- `DesignTable/Gen/`에 `DesignGenerator.exe.config`가 없어 `App.config`의 bindingRedirect가 실행 시 적용되지 않을 수 있다(추정)
- 미검증: Excel COM 변환 전체 경로, Unity에서 생성 DLL 로딩

전체 목록은 [Open Issues](https://github.com/osy9611/ProjectT/wiki/Open-Issues)에 있다.
