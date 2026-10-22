# Client Local Storage

> **상태: 제거됨.** 저장 엔진과 매니저 등록이 삭제되어 현재 런타임에서 사용할 수 없다. 이 페이지는 이전 구현의 설계와 변경 이력을 보존한다. 현재 상태는 저장소의 [남은 과제](https://github.com/osy9611/ProjectT/blob/main/Docs/open-issues.md)에서 확인한다.

<aside>

게임 설정처럼 서버가 아닌 클라이언트에 저장하는 데이터를 관리한다. 리팩토링에서 `BinaryFormatter`와 enum 키를 버리고, 타입 기반 `StorageDefinition`, 버전이 있는 JSON 형식(`{Version, Data}`), tmp 파일을 통한 원자적 교체로 바꿨다. **저장 형식이 바뀐 변경이다.**

</aside>

### 개요

- 저장소는 `ClientLocalStorage`를 상속한 `[Serializable]` 클래스이고, 키는 enum이 아니라 **타입**이다.
- 저장소마다 `StorageDefinition`(타입, 파일 이름, 버전, 생성 함수)을 한 곳에 등록한다.
- 파일은 `{Version, Data}` JSON이다. `Data`는 저장소를 `JsonUtility`로 직렬화한 문자열이다.
- 저장은 `.tmp`에 쓴 뒤 `File.Replace`로 교체하고, 이전 파일은 `.bak`로 남긴다.
- 읽을 수 없는 파일은 격리하고 백업에서 복구한다. 알 수 없는 버전은 예외로 멈춰 새 버전 데이터를 덮어쓰지 않는다.

| 항목 | 이전 | 현재 |
| --- | --- | --- |
| 직렬화 | `BinaryFormatter` | `JsonUtility` + `{Version, Data}` 래퍼 |
| 파일 | `{EClientLocalStorageType}.dat` | `StorageDefinition.FileName` (예: `Option.json`) |
| 키 | `EClientLocalStorageType` enum | 저장소 타입 (`GetOrCreateData<OptionStorage>()`) |
| 경로 | 에디터는 `Application.dataPath`(Assets 폴더), 그 외 `persistentDataPath` | 항상 `persistentDataPath/ClientLocalStorage` (테스트용 경로 재정의 가능) |
| 쓰기 | `FileMode.Create`로 덮어쓰기 | `.tmp` 기록·flush → `File.Replace` (원본은 `.bak`) |

### 기존 문제

- **BinaryFormatter**: .NET에서 보안 문제로 사용 중단이 권고된 직렬화기다. 파일 형식에 버전 정보도 없었다.
- **덮어쓰기 저장**: 원본 파일을 `FileMode.Create`로 바로 열어 썼다. 쓰는 도중 종료되면 기존 데이터까지 잃었다.
- **enum 키 이중 관리**: enum 값과 `CreateData<T>(type)`의 제네릭 타입을 호출자가 맞춰야 했고, 같은 저장소에 `StorageType` 필드를 직렬화했다.
- **에디터 저장 경로**: 에디터에서는 `Application.dataPath` 아래(Assets)에 저장해 프로젝트 폴더에 실행 데이터가 생겼다.
- **실패 처리**: 경로가 없으면 로그만 남기고 반환했다. 손상된 파일을 읽을 때의 복구 경로가 없었다.
- **덮어쓰기 위험**: `CreateData`는 파일을 읽지 않고 새 객체를 만들었다. `loadData = false`이면 종료 저장이 기존 파일을 기본값으로 덮어썼다.

### 현재 구조

| 구성 요소 | 책임 |
| --- | --- |
| `ClientLocalStorageManager` | 공개 진입점(`Global.LocalStorage`). 정의 조회, 읽기·검증·복구·격리, 원자적 저장, 종료 시 일괄 저장 |
| `StorageDefinition` (private) | 타입 ↔ 파일 이름·버전·생성 함수 |
| `StorageFile` (private) | 파일 형식 `{ int Version; string Data; }` |
| `ClientLocalStorage` | 저장소 기반 클래스(멤버 없음) |
| `OptionStorage` | 현재 등록된 저장소 (`Option.json`, 버전 1) |

```text
persistentDataPath/ClientLocalStorage/
 ├─ Option.json                 ← 현재 파일 {"Version":1,"Data":"..."}
 ├─ Option.json.bak             ← 직전 저장본 (File.Replace가 남김)
 ├─ Option.json.tmp             ← 저장 중에만 존재
 └─ Option.json.corrupt.<GUID>  ← 읽을 수 없어 격리한 파일
```

### 핵심 계약·흐름

| 단계 | 계약 |
| --- | --- |
| 초기화 | 저장 폴더를 만든다. `loadData`가 true면 등록된 모든 저장소를 읽는다 |
| 조회 | `GetOrCreateData<T>()`는 메모리에 없으면 **파일을 먼저 읽고**, 없을 때만 기본값을 만든다. 등록되지 않은 타입은 예외 |
| 읽기 | 원본 → 실패 시 원본 격리 → `.bak` 읽기 → 성공하면 원본 위치로 복사. 둘 다 실패하면 기본값을 쓰고 `Global.LogException`으로 보고한다 |
| 버전 | 버전이 다르면 `NotSupportedException`으로 멈춘다. 손상으로 보고 격리하면 종료 저장이 새 버전 파일을 덮어쓸 수 있기 때문이다 |
| 저장 | `SaveData<T>()`는 로드된 저장소만 저장한다. `.tmp`에 쓰고 `Flush(true)` 후 교체한다. `File.Replace`를 지원하지 않는 환경에서는 이동 두 번으로 교체하고, 실패하면 원본을 되돌린다 |
| 종료 | 초기화 실패로 인한 종료가 아니면 로드된 저장소를 모두 저장한다. 파일 I/O 경계라서 저장소별 실패를 모아 마지막에 전달한다 |
| 작업 허용 | Ready가 아니거나 종료 토큰이 취소되면 공개 API를 거절한다 |

**저장 형식 변경**
- 파일 이름(`Option.dat` → `Option.json`)과 직렬화 형식이 모두 바뀌었다.
- 이전 `.dat` 파일을 읽는 마이그레이션 코드는 없다. 변경 이전에 저장된 데이터는 이어지지 않는다.
- 이후 형식이 바뀌면 `StorageDefinition`의 버전을 올리고 변환 경로를 추가해야 한다.

### 주요 코드

저장소 정의와 파일 형식 (`Client/Assets/Script/Managers/ClientLocalStorageManager.cs`)

```csharp
[Serializable]
private sealed class StorageFile
{
    public int Version;
    public string Data;
}

private sealed class StorageDefinition
{
    public readonly Type Type;
    public readonly string FileName;
    public readonly int Version;
    public readonly Func<ClientLocalStorage> Create;
    // ... 생성자
}

private static readonly StorageDefinition[] StorageDefinitions =
{
    new StorageDefinition(typeof(OptionStorage), "Option.json", 1, () => new OptionStorage())
};
```

원자적 저장 (`Client/Assets/Script/Managers/ClientLocalStorageManager.cs`)

```csharp
private void SaveStorageInternal(StorageDefinition definition, ClientLocalStorage storage)
{
    var file = new StorageFile
    {
        Version = definition.Version,
        Data = JsonUtility.ToJson(storage)
    };

    string json = JsonUtility.ToJson(file);
    string path = Path.Combine(assetFolderPath, definition.FileName);
    string temporaryPath = path + ".tmp";
    string backupPath = path + ".bak";

    using (var stream = new FileStream(temporaryPath, FileMode.Create, FileAccess.Write, FileShare.None))
    using (var writer = new StreamWriter(stream, new UTF8Encoding(false)))
    {
        writer.Write(json);
        writer.Flush();
        stream.Flush(true);
    }

    if (File.Exists(path))
    {
        // ... File.Replace(temporaryPath, path, backupPath), 미지원 환경은 이동으로 교체
    }
    else
    {
        File.Move(temporaryPath, path);
    }
}
```

손상 파일 격리와 백업 복구 (`Client/Assets/Script/Managers/ClientLocalStorageManager.cs`)

```csharp
private ClientLocalStorage LoadStorageInternal(StorageDefinition definition)
{
    string path = Path.Combine(assetFolderPath, definition.FileName);
    string backupPath = path + ".bak";
    InvalidDataException invalidFile = null;

    if (File.Exists(path))
    {
        try
        {
            return ReadStorageInternal(path, definition);
        }
        catch (InvalidDataException error)
        {
            invalidFile = error;
            QuarantineInternal(path);
        }
    }

    if (File.Exists(backupPath))
    {
        // ... 백업을 읽고 성공하면 원본 위치로 복사, 실패하면 백업도 격리
    }

    if (invalidFile != null)
        Global.LogException(invalidFile);

    return null;
}
```

### 리팩토링 기록

| 커밋 | 내용 |
| --- | --- |
| [`3ac79e85`](https://github.com/osy9611/ProjectT/commit/3ac79e8561785cca09241667d3f85cd4f9b5d71e) | enum 키·`ClientLocalStorageDefine`을 제거하고 타입 기반 `StorageDefinition`으로 바꿨다. `BinaryFormatter`를 `{Version, Data}` JSON으로 바꾸고, tmp 기록 후 `File.Replace` 교체, 손상 파일 격리와 백업 복구를 넣었다. `ClientLocalStorage`의 `Save/Load/CompleteSave/CompleteLoad`와 `StorageType` 필드를 제거해 저장소는 데이터만 갖는다 |

**결정과 이유**
- **저장 형식 변경을 감수했다.** BinaryFormatter는 유지할 수 없는 직렬화기이고, 버전 없는 형식에서는 이후 변경을 안전하게 처리할 수 없다. 공개 API(`CreateData/GetData/LoadData/SaveDataAsync/LoadAllDataAsync`)도 함께 정리했다.
- **잘못된 데이터(`InvalidDataException`)와 알 수 없는 버전(`NotSupportedException`)을 구분한다.** 앞은 격리 후 복구하고, 뒤는 데이터를 건드리지 않고 멈춘다.
- **I/O는 외부 경계라서 catch를 둔다.** 손상 파일 복구와 종료 일괄 저장은 AGENTS.md가 허용하는 "외부 I/O의 실제 복구" 범위다.
- **보류: 새 저장소 프레임워크.** 두 번째 저장 타입이나 계정별 분리 요구가 생기기 전에는 추가하지 않는다. 읽기·검증·저장·교체·격리 함수는 이미 나뉘어 있다.

### 검증

- 이 매니저를 직접 검사하는 자동 테스트는 없다. `Tools/LifecycleTests`는 매니저 등록과 생명주기만 스텁으로 확인한다.
- 원자적 교체, 손상 파일 격리·백업 복구, 버전 불일치 처리는 **미검증**이다.

### 남은 과제

- 저장 형식 회귀 테스트(정상 저장·손상 복구·버전 불일치·교체 실패 롤백)
- 형식 버전을 올릴 때의 변환 경로(현재는 버전이 다르면 멈춘다)
