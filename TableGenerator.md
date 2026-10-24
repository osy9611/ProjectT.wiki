# TableGenerator

`DesignGenerator`는 검사 오류가 하나라도 있으면 코드와 bytes를 쓰지 않고 종료 코드 1로 끝난다. 실행 중에는 `DataManager`가 bytes를 모두 읽고 참조 연결까지 성공한 뒤에만 데이터를 한 번에 교체한다.

세부 규칙은 [구조 문서의 테이블 생성](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#테이블-생성)과 [Data](https://github.com/osy9611/ProjectT/blob/main/Docs/architecture.md#data)에, 테스트는 [테스트 문서의 시스템별 테스트](https://github.com/osy9611/ProjectT/blob/main/Docs/testing.md#시스템별-테스트)에 있다.

## 이전 구조는 생성이 Unity Editor에 묶이고 PK 중복을 조용히 넘겼다

![Project J 생성 과정](https://github.com/user-attachments/assets/bdb290de-8bc6-4485-a432-1e787ebf91bc)

- Project J는 테이블을 바꿀 때마다 Unity Editor를 거쳤다.
- Project T 초기 판의 `Initialize`는 중복 PK 행을 건너뛰어 잘못된 데이터가 오류 없이 줄었다.
- `DataManager`는 쓰고 있던 객체에 바로 읽어 넣어, 중간에 실패하면 일부만 읽힌 데이터가 남았다.

## 생성기 CLI가 원본에서 코드와 bytes를 만들고 DataManager가 그 bytes를 읽는다

![Project T 생성 과정](https://github.com/user-attachments/assets/50e0c595-83bf-4ff5-b777-1fd514bc19df)

| 구성 요소 | 책임 |
| --- | --- |
| `DesignGenerator` | `Enum`, `TableCreate`, `TableGenerate`, `Local` 네 명령을 가진 CLI 생성기 |
| `DesignTool` | `DesignGenerator.exe`를 실행하는 GUI |
| 생성 테이블 클래스 | 테이블마다 행 `{테이블}Info`와 컨테이너 `{테이블}Infos` |
| `DataMgr` | 테이블 목록과 참조 연결을 갖는 생성 관리자. `DataMgr.dll`로 컴파일된다 |
| `DataManager` | bytes로 `DataMgr`와 `LocalData`를 만들고 `Global.Table`과 `GetLocalString`으로 읽게 한다 |

## 생성은 검사를 모두 통과해야 쓰고 로드는 끝까지 성공해야 교체한다

세 그림은 차례로 `TableGenerate`, `Local`, 실행 중 `DataManager`의 로드다. 왼쪽 줄이 정상 흐름이고, 오른쪽 상자는 그 단계에서 실패했을 때의 결과다.

![TableGenerate 흐름](images/tablegenerator-1.svg)

![Local 흐름](images/tablegenerator-2.svg)

![DataManager 로드 흐름](images/tablegenerator-3.svg)

## 원본을 고친 뒤 생성기를 돌리고 GetTableDatas가 끝난 뒤 테이블을 읽는다

- 생성 결과는 손으로 고치지 않고, 원본을 고친 뒤 `TableGenerate`, `Local`, `Enum`으로 다시 만든다.
- 결과는 종료 코드로 판단하고, CI는 `--format=json`으로 진단을 받는다.
- 모든 테이블에는 PK가 있어야 하고, 참조 컬럼의 -1은 참조 없음이다.
- `LoadData`가 false면 사용하는 쪽이 `Global.Data.GetTableDatas(token)`을 기다린 뒤 테이블을 읽는다.
- `LocalData.dll`과 다국어 bytes는 같은 `Local` 실행의 결과를 함께 둔다.

## 생성 코드는 CodeDom으로 만들고 실패는 쓰기 전과 교체 전에 멈춘다

- **생성기를 Unity 밖의 CLI로 옮겼다.** Editor 없이 생성하고 CI가 종료 코드로 결과를 판단한다.
- **String Format 대신 CodeDom으로 코드를 만든다.** 생성할 코드의 구조가 생성기 코드에 드러난다.
- **검사 오류를 모두 모은 뒤 한 번에 실패한다.** 한 번 실행으로 원본의 오류를 모두 볼 수 있다.
- **`Initialize`는 PK 중복을 건너뛰지 않고 예외로 알린다.** 중복 행을 건너뛰면 잘못된 데이터가 숨는다.
- **`StringDef` ID는 이름의 해시로 정한다.** 등장 순번으로 정하면 문자열 하나를 넣거나 지울 때 뒤의 ID가 모두 바뀐다.

## 생성된 Initialize는 새 인덱스를 다 만든 뒤 교체한다

`DesignTable/Data/Table/Client/monster_deploy.cs`의 `monster_deployInfos.Initialize()`는 지역 변수에 인덱스를 만든 뒤 마지막에 교체한다.

```csharp
public void Initialize()
{
    var newDatas = new Dictionary<System.ValueTuple<System.Int16, System.Int16>, monster_deployInfo>();
    foreach (var data in dataInfo)
    {
        System.ValueTuple<System.Int16, System.Int16> key = new System.ValueTuple<System.Int16, System.Int16>(data.mon_fieldType, data.mon_id);
        if (newDatas.ContainsKey(key))
            throw new InvalidOperationException("Duplicate primary key in table 'monster_deploy': " + key);
        newDatas.Add(key, data);
        // ... listData 인덱스 구성
    }
    datas = newDatas;
    // ... listData 교체
}
```
