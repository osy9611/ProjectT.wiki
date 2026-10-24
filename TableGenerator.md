# TableGenerator

`DesignGenerator`는 `DesignTable/Data`의 엑셀 원본을 검사한 뒤 테이블 클래스, `DataMgr.dll`, 테이블 bytes와 다국어 bytes를 만든다. 검사에서 오류가 하나라도 나오면 코드와 데이터를 쓰지 않고 종료 코드 1로 끝난다. 실행 중에는 `DataManager`가 bytes를 모두 읽고 인덱스와 참조 연결까지 성공한 뒤에만 데이터를 한 번에 교체한다.

이 페이지는 테이블 생성기와 테이블 로드의 설계 이유와 호출자가 알아야 할 계약을 요약한다. 생성 멤버의 계약은 [구조 문서의 테이블 생성](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#테이블-생성)이, `DataManager`의 공개 진입점과 로드 계약은 [구조 문서의 Data](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#data)가 상세 문서다. 생성기 검사의 실행 방법은 [RefactoringTests 문서의 TableGenerator 검사](https://github.com/osy9611/ProjectT/blob/main/Tools/RefactoringTests/README.md#tablegenerator-검사)에 있다.

## 이전 구조는 생성이 Unity Editor에 묶이고 PK 중복을 조용히 넘겼다

Project J의 생성 과정은 다음과 같았다.

![Project J의 TableGenerator 과정](https://github.com/user-attachments/assets/bdb290de-8bc6-4485-a432-1e787ebf91bc)

- 테이블 데이터를 바꿀 때마다 Unity Editor를 거쳐야 했다.
- 클래스를 String Format으로 생성해 생성기 코드에서 생성될 코드의 구조가 보이지 않았다.
- 다국어 문자열을 생성하지 않았다.

Project T 초기 판에도 다음 문제가 남아 있었다.

- 생성기 본체가 `Util.cs`, `TableGenerator.cs` 같은 큰 단일 파일 위주였고, `GenerateInfoData` 함수 하나가 행 클래스, 컨테이너, `Insert`, `Initialize`, 조회, 참조 연결, 파일 출력을 모두 만들었다.
- 생성 테이블이 PK를 `ArraySegment<byte>`로 직렬화해 키로 썼다. 키마다 바이트 배열을 만들고 별도 비교자 `DataComparer`가 필요했다.
- 생성된 `Initialize`는 같은 PK가 다시 나오면 그 행을 건너뛰었다. 중복 데이터가 오류 없이 한 행으로 줄었다.
- `DataManager`는 이미 쓰고 있던 `DataMgr`와 `LocalData`에 바로 읽어 넣고 결과를 콜백으로 알렸다. 중간에 실패하면 일부만 읽힌 데이터가 남았다.

## 생성기 CLI가 원본에서 코드와 bytes를 만들고 DataManager가 그 bytes를 읽는다

Project T의 생성 과정은 다음과 같다.

![Project T의 TableGenerator 과정](https://github.com/user-attachments/assets/50e0c595-83bf-4ff5-b777-1fd514bc19df)

| 구성 요소 | 책임 |
| --- | --- |
| `DesignTable/Data` | 원본이다. `Table/Tables`의 테이블 엑셀, `Enum/enum.xlsx`, `Local/Local.xlsx`, 테이블 명세 `table명세서.xlsx`가 있고, 엑셀에서 바꾼 XML과 생성 결과(`Table/Xml`, `Table/Client`, `Dll`)도 이 아래에 둔다 |
| `DesignGenerator` (`Tools/DesignGenerator/DesignGenerator`) | CLI 생성기다. `Program`이 명령, 옵션, 종료 코드, DLL 배치를 맡고, `TableGenerator`·`TableValidator`가 테이블을, `LocalizeGenerator`가 다국어를, `DataMgrGenerator`·`DataMgrSerializerGenerator`가 테이블 관리자를 만든다. 진단은 `DiagnosticBag`에 모은다 |
| `DesignTool` (`Tools/DesignGenerator/DesignTool`) | GUI다. `settings.ini`의 경로와 옵션으로 `DesignGenerator.exe`를 자식 프로세스로 실행하고 출력을 보여 준다 |
| `DesignTable/Gen` | 빌드한 `DesignGenerator.exe`, `DesignTool.exe`와 `TableGenerate ... All`을 실행하는 `Gen.bat`이 있다 |
| 생성 테이블 클래스 (`DesignTable/Data/Table/Client`) | 테이블마다 행 클래스 `{테이블}Info`와 컨테이너 `{테이블}Infos`를 만든다. 컨테이너는 protobuf로 직렬화하는 행 목록 `dataInfo`와 PK 인덱스 `datas`, 목록 규칙이 있으면 목록 인덱스 `listData`를 갖는다 |
| `DataMgr`, `DataMessageSerializer` | 생성된 테이블 관리자다. `TableId` enum, 테이블별 로드 핸들러, 참조 연결 `SetUpRef`를 갖고, 생성 클래스 전체와 함께 `DataMgr.dll`로 컴파일된다 |
| `DataManager` (`Client/Assets/Script/Managers/DataManager.cs`) | `Client/Assets/Automation`의 bytes를 읽어 `DataMgr`와 `LocalData`를 만든다. `Global.Table`과 `GetLocalString`으로 읽게 한다 |

명령은 네 개다. 출력 경로는 `Gen.bat`과 `DesignTool`의 기본값대로 `Client/Assets`를 준다.

| 명령 | 입력 | 출력 |
| --- | --- | --- |
| `Enum <dataPath> <outputPath>` | `Enum/enum.xlsx` | `Automation/Enum/DesignEnum.cs` |
| `TableCreate <dataPath> <tableName\|null>` | `table명세서.xlsx` | `Table/Tables` 아래 테이블 엑셀 |
| `TableGenerate <dataPath> <outputPath> <All\|One> [tableName]` | `Table/Tables`의 엑셀 | `Table/Client`의 C#, `Dll/DataMgr.dll`, `Automation/Dll`, `Automation/Table/{테이블}.bytes` |
| `Local <dataPath> <outputPath>` | `Local`의 엑셀 | `Dll/LocalData.dll`, `Automation/Dll`, `Automation/Local/{Ko\|En\|Jp}.bytes` |

옵션은 `--full`, `--format=json`, `--warn-as-error`, `--merge`다. 종료 코드는 성공 0, 실패 1, 사용법 오류 2다.

## 생성은 검사를 모두 통과해야 쓰고 로드는 끝까지 성공해야 교체한다

아래 세 그림은 `Program`, `TableGenerator`, `LocalizeGenerator`, `DataManager` 코드의 실행 순서대로 그렸다. 첫 그림은 `TableGenerate`, 둘째 그림은 `Local`, 셋째 그림은 실행 중 `DataManager`의 로드다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다. 각 상자 아래 줄의 꼬리표는 검증 절 표의 꼬리표 열과 같고, 그 단계나 분기를 검사하는 시나리오를 가리킨다.

![생성은 검사를 모두 통과해야 쓰고 로드는 끝까지 성공해야 교체한다 1](images/tablegenerator-1.svg)

![생성은 검사를 모두 통과해야 쓰고 로드는 끝까지 성공해야 교체한다 2](images/tablegenerator-2.svg)

![생성은 검사를 모두 통과해야 쓰고 로드는 끝까지 성공해야 교체한다 3](images/tablegenerator-3.svg)

그림에 담지 않은 조건은 다음과 같다.

- 엑셀을 XML로 바꾸는 단계는 Excel COM을 쓰므로 Excel이 설치된 Windows에서만 돈다. 기본은 XML보다 새로운 엑셀만 바꾸고, `--full`이면 모두 바꾼다. 검사와 생성은 옵션과 관계없이 모든 XML을 대상으로 한다.
- `enum.xml`이 없으면 진단 오류가 되어 검사 단계에서 실패한다. `Enum` 명령을 먼저 실행한다.
- `--warn-as-error`를 주면 경고도 검사 실패로 처리해 종료 코드 1이 된다.
- `One`은 참조 해석을 위해 모든 XML을 읽지만 PK 중복은 대상 테이블만 검사하고, 그 테이블의 클래스와 bytes만 다시 만든다. `DataMgr`와 `DataMessageSerializer`는 모든 테이블로 다시 만든다.
- 다국어 엑셀에서 번역이 빈 칸이면 오류 없이 빈 문자열로 bytes에 들어간다. `USE`가 `Y`인 행만 `StringDef`와 bytes에 들어간다.
- 다국어와 테이블 bytes는 파일마다 임시 Scope로 읽고 바로 해제한다. 테이블 bytes를 읽다 실패해도 다국어 로드 실패와 같은 결과다.
- 같은 `GetTableDatas`를 여러 호출자가 동시에 부르면 로드는 한 번만 일어난다. 호출자의 토큰은 그 호출자의 대기만 끝내고 진행 중인 로드는 취소하지 않는다. 로드는 매니저 수명 토큰으로만 취소된다.

## 원본을 고친 뒤 생성기를 돌리고 GetTableDatas가 끝난 뒤 테이블을 읽는다

- 테이블을 고치면 `TableGenerate`를, 다국어를 고치면 `Local`을 실행한다. enum을 고쳤으면 `Enum`을 먼저 실행한다. 생성 결과는 생성기로만 바꾸고 생성된 C#과 bytes를 손으로 고치지 않는다.
- 결과는 종료 코드로 판단한다. CI에서는 `--format=json`으로 진단을 받는다. 진단에는 `TG` 코드, 파일, 행, 컬럼이 들어간다.
- 모든 테이블에는 PK가 있어야 하고, PK에 부동소수점 타입을 쓸 수 없다. 참조 컬럼은 PK가 하나인 테이블만 가리킬 수 있고, 값이 -1이면 참조가 없다는 뜻이다.
- PK가 하나면 그 컬럼 타입을, 둘 이상이면 `System.ValueTuple`을 키로 쓴다. PK가 7개 이상인 테이블은 생성 코드가 컴파일되지 않는 알려진 결함이 있다([남은 지적의 도구와 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/open-issues.md#도구와-테스트)).
- 생성된 `Get`은 없는 키에 null을, `GetListById`는 없는 목록 키에 null을 반환한다. 문자열 PK에 null을 넘기면 `ArgumentNullException`을 던진다. 다른 멤버의 계약은 [구조 문서의 테이블 생성](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#테이블-생성)을 따른다.
- `LOCALNAME`은 `StringDef`의 멤버 이름이 되므로 C# 식별자여야 한다. ID는 이름의 해시라서 다른 문자열을 추가하거나 지워도 바뀌지 않는다.
- `DataManager`는 `Global`의 `LoadData`가 true이면 매니저 초기화 중에 로드한다. 아니면 `TitleScene.OnEnter`처럼 사용하는 쪽이 `Global.Data.GetTableDatas(token)`을 기다린다.
- 로드가 끝나기 전에 `Global.Table`이나 `GetLocalString`을 읽으면 `InvalidOperationException`을 던진다. `GetLocalString`은 bytes에 없는 `StringDef`에 대해 `KeyNotFoundException`을 던지므로 `LocalData.dll`과 다국어 bytes는 같은 `Local` 실행에서 나온 것을 함께 둔다.
- 다국어 bytes는 시스템 언어가 한국어면 `Ko`, 일본어면 `Jp`, 그 밖에는 `En`을 읽는다.

## 생성 코드는 CodeDom으로 만들고 실패는 쓰기 전과 교체 전에 멈춘다

- **생성기를 Unity 밖의 CLI로 옮겼다.** 데이터를 바꿀 때 Unity Editor를 띄우지 않아도 되고, 종료 코드와 JSON 진단으로 CI에서 결과를 판단할 수 있다. `DesignTool`은 CLI를 실행만 하므로 생성 로직은 한곳에 있다.
- **String Format 대신 CodeDom으로 코드를 만든다.** 생성할 코드의 구조가 생성기 코드에 드러나 읽고 고치기 쉽다.
- **PK를 바이트 배열이 아닌 컬럼 타입 그대로 키로 쓴다.** 키마다 바이트 배열을 만들고 비교자로 비교하던 비용과 코드가 없어지고, 키 타입이 생성 코드에 그대로 드러난다.
- **검사 오류를 모두 모은 뒤 한 번에 실패한다.** 첫 오류에서 멈추지 않고 `DiagnosticBag`에 모아 보고하므로 한 번 실행으로 원본의 오류를 모두 볼 수 있다. 오류가 있으면 코드와 데이터를 쓰지 않아 일부만 갱신된 생성 결과가 남지 않는다. 엑셀에서 바꾼 XML은 검사 전에 이미 써진다.
- **`Initialize`는 새 인덱스를 다 만든 뒤 교체하고 PK 중복을 예외로 알린다.** 중복 행을 건너뛰던 방식은 잘못된 데이터를 숨겼다. 실패해도 기존 인덱스는 그대로 남는다.
- **`Insert`와 `Initialize`를 공통 삽입 함수로 합치지 않았다.** 같은 Dictionary 코드지만 `Insert`는 중복이면 false를 반환하고, `Initialize`는 예외를 던지고 기존 인덱스를 남긴다. 실패 정책과 교체 시점이 다르다. 생성 함수는 진입점과 private 함수 여섯 개로 나눴지만 새 클래스나 생성 프레임워크는 추가하지 않았다.
- **`DataManager`는 새 `DataMgr`와 `LocalData`에 모두 읽은 뒤 교체한다.** 이미 쓰던 객체에 바로 읽던 방식은 실패하면 일부만 읽힌 데이터를 남겼다. 동시에 부른 호출자는 진행 중인 로드 하나를 함께 기다린다.
- **ILRepack 병합은 기본으로 끈다.** 병합 산출물은 PE 리소스 섹션이 비어 Unity가 로드하지 못한다. Roslyn이 만든 `DataMgr.dll`과 `LocalData.dll`은 정상이라 그대로 복사하고, 병합은 `--merge`로 남겨 산출물을 `ValidateForUnity`로 검사한다.
- **`StringDef` ID는 이름의 해시로 정한다.** 등장 순번으로 정하면 문자열 하나를 넣거나 지울 때 뒤의 ID가 모두 바뀐다. 해시 충돌은 생성 단계에서 오류로 막는다.

## TableGeneratorTests가 생성 코드의 삽입, 인덱스 교체, 참조 연결을 검사한다

콘솔 테스트 `Tools/RefactoringTests/run-table-generator.ps1`은 `TableGeneratorTests.cs`를 생성기 exe에 참조로 걸어 컴파일하고 실행한다. 테스트는 저장소 `DesignTable/Data`의 XML을 엑셀 변환 없이 읽고 합성 테이블을 더해 테이블 클래스를 생성한 뒤, `DataMgr.dll`로 컴파일하고 bytes를 내보내 생성 코드를 실행한다. 시나리오 이름은 테스트의 `Check` 메시지다.

| 꼬리표 | 시나리오 | 확인하는 것 |
| --- | --- | --- |
| `read` | 이름 없음 (`Check(!generator.Diagnostics.HasError, ...)`) | 저장소의 XML이 진단 오류 없이 읽힌다 |
| `unchanged` | `unchanged generation must not rewrite files` | 같은 입력으로 다시 생성하면 파일 수정 시각이 바뀌지 않는다 |
| `compile` | `PASS` 줄의 `generated code compiled` | 저장소 테이블과 합성 테이블의 생성 코드가 컴파일된다 |
| `wide-key` | `known nested generic compilation failure` | PK가 7개와 9개인 테이블의 생성 코드가 CS1003·CS0305로 실패하는 알려진 결함이 그대로다 |
| `insert` | `single PK insert`, `duplicate Insert must return false without mutation`, `missing PK returns null` | `Insert`는 중복이면 false를 반환하고 행과 인덱스를 바꾸지 않으며, 없는 키의 `Get`은 null이다 |
| `initialize` | `duplicate Initialize`, `failed Initialize preserves index`, `successful Initialize rebuilds index with same objects` | `Initialize`는 PK 중복에 예외를 던지고 기존 인덱스를 남기며, 성공하면 같은 행 객체로 인덱스를 새로 만든다 |
| `null-key` | `null string Insert`, `null string Get`, `null string Initialize`, `null Initialize preserves index` | 문자열 PK가 null이면 `Insert`·`Get`은 `ArgumentNullException`을, `Initialize`는 `InvalidOperationException`을 던지고 기존 인덱스를 남긴다 |
| `list` | `composite PK/list key and insertion order`, `missing list returns null`, `null list key`, `duplicate Insert preserves list`, `list duplicate Initialize`, `failed Initialize preserves both indexes`, `Initialize rebuilds list in row order`, `list rule without selected keys emits no index` | 목록 인덱스가 행 순서를 지키고, 실패한 `Initialize`가 두 인덱스를 모두 남기며, 목록 키를 고르지 않으면 목록 인덱스를 만들지 않는다 |
| `ref` | `reference link and -1 sentinel`, `reference fields are not serialized`, `missing reference` | 참조가 연결되고 -1은 참조 없음이며, 참조 필드는 직렬화되지 않고, 대상이 없으면 예외를 던진다 |
| `layout` | `explicit non-positional ProtoMember tags`, `Infos ProtoMember tag`, `full constructor parameter order` | protobuf 태그가 `FieldNo`대로 붙고 생성자 인자가 컬럼 순서를 따른다 |
| `zero-key` | `zero PK Insert keeps existing append behavior`, `zero PK duplicate default key` | PK가 없는 테이블의 생성 코드는 `Insert`가 계속 행을 붙이고 `Initialize`가 예외를 던진다. 검사 단계는 이런 테이블을 거부한다 |
| `round-trip` | `user_character protobuf round trip`, `user_character lookup after deserialize` 등 테이블마다 `{테이블} protobuf round trip`, `{테이블} lookup after deserialize` | 내보낸 bytes를 역직렬화하고 `Initialize`한 결과가 행 수와 바이트가 같고, 모든 행을 PK로 다시 찾을 수 있다 |
| 테스트 없음 | 없음 | 명령 해석과 종료 코드, 엑셀 변환, `TableValidator`의 스키마·PK 중복 검사, DLL 배치, `Local` 명령 전체, `DataManager`의 로드는 콘솔 테스트가 다루지 않는다 |

`run-table-generator.ps1`은 `Tools/run-tests.ps1`에 포함되지 않으므로 생성기를 바꿀 때 따로 실행한다. `-PeerBytesPath`를 주면 다른 생성기의 산출물과 바이트 단위로 비교한다. 실행 방법과 시스템별 테스트 목록은 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 생성 순서, 인덱스 교체, 로드 교체는 각각 한 함수에 있다

`Program.RunTableGenerate()`는 검사 결과를 보고한 뒤에만 관리자 코드 생성, 컴파일, DLL 배치, bytes 내보내기를 차례로 부른다.

```csharp
int code = Report(tableGen.Diagnostics, ok);
if (code != 0)
{
    Console.Error.WriteLine("검증에 실패해 코드/데이터를 생성하지 않았습니다.");
    return code;
}

dataMgrGen.Create();
dataMgrGen.Save(clientDir);
serializerGen.Create();
serializerGen.Save(clientDir);

DllExporter.ExportCSToDll(clientDir, Path.Combine(dllDir, "DataMgr.dll"));

DeployDllsInternal(dllDir, automationDll);

string tableOut = Path.Combine(outputPath, "Automation", "Table");
if (genType == "One") tableGen.ExportDataByteFile(automationDll, tableOut, tableName);
else tableGen.ExportAllDataByteFile(automationDll, tableOut);
```

생성된 `monster_deployInfos.Initialize()`는 PK 인덱스와 목록 인덱스를 지역 변수로 만든 뒤 마지막에 교체한다(`DesignTable/Data/Table/Client/monster_deploy.cs`).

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

`DataManager.LoadDataInternalAsync()`는 새 객체에 다국어와 테이블을 읽고 참조를 연결한 뒤에만 필드를 교체한다.

```csharp
var loadedLocalData = new DesignLocal.LocalData();
var loadedTableData = new DataMgr();
loadedTableData.Init();

await LoadLocalDataInternalAsync(loadedLocalData, LifetimeToken);
Global.Log("Local Data Load Result :  Success");

await LoadTableDataInternalAsync(loadedTableData, LifetimeToken);
loadedTableData.SetUpRef();

LifetimeToken.ThrowIfCancellationRequested();
Global.Log("Table Data Load Result :  Success");

localData = loadedLocalData;
tableData = loadedTableData;
isDone = true;
```
