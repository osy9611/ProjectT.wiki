# Client Local Storage

<aside>

게임 데이터를 서버가 아닌 로컬에서 저장하고 관리하는 시스템

게임 설정, 레드닷 등을 클라이언트에서 저장 및 복원하는 기능을 수행한다.

</aside>

### 시스템 개요

- 게임 데이터를 파일(.dat)로 저장하여 불러오기 가능
- 게임 실행 시 저장된 데이터를 자동 로드
- 게임 종료 시 변경된 데이터를 자동 저장
- 특정 유형별(LocalStorageType)로 저장소를 구분하여 관리
- 비동기 데이터 저장/불러오기 지원(UniTask 활용)

### Client Local Storage의 전체 흐름

1️⃣ ClientLocalStorageManager::LoadAllData() 실행

→ 기존 저장된 데이터 로드

2️⃣ ClientLocalStorageManager::CreateData() 호출

→ 새로운 저장소 생성 및 추가

3️⃣ ClientLocalStorage::Save() 실행

→ BinaryFormatter로 `.dat` 파일로 저장

4️⃣ 게임 종료 시 SaveAllData() 호출

→ 모든 데이터를 자동 저장

### ClientLocalStorage

> 각종 데이터 저장 및 로드를 담당하는 기본 클래스
ClientLocalStorageManager에서 여러 유형의 저장소를 관리하며, 필요한 경우 하위 클래스로 확장
> 
- 주요 기능
    - `Save()` - 데이터를 바이너리 파일로 저장
    - `Load()` - 저장된 파일을 불러오기
    - `CompleteSave()` - 저장 완료 후 호출되는 이벤트
    - `CompleteLoad()` - 데이터 로드 후 호출되는 이벤트
- 주요 코드
    
    ```csharp
    Serializable]
    public abstract class ClientLocalStorage
    {
        private EClientLocalStorageType storageType;
        public EClientLocalStorageType StorageType { get => storageType; set => storageType = value; }
    
        public virtual void Init() { }
    
        public virtual void Save(string rootPath, FileMode streamType = FileMode.Create)
        {
            if (string.IsNullOrEmpty(rootPath))
            {
                Global.Instance.LogError($"[ClientLocalStorage] Save Fail RootPath Is Null");
                return;
            }
    
            BinaryFormatter formatter = new BinaryFormatter();
            FileStream stream = new FileStream($"{rootPath}/{StorageType.ToString()}.dat", streamType);
            formatter.Serialize(stream, this);
            stream.Close();
    
            CompleteSave();
        }
    
        public static ClientLocalStorage Load(string rootPath, EClientLocalStorageType Type)
        {
            BinaryFormatter formatter = new BinaryFormatter();
            FileStream stream = new FileStream($"{rootPath}/{Type.ToString()}.dat", FileMode.Open);
            ClientLocalStorage Result = (ClientLocalStorage)formatter.Deserialize(stream);
            stream.Close();
            return Result;
        }
    
        public abstract void CompleteSave();
        public abstract void CompleteLoad();
    }
    ```
    

### ClientLocalStorageManager

> 저장소를 관리하고, 게임 실행 및 종료 시 자동으로 데이터를 로드/저장하는 클래스
> 
- 주요 기능
    - `CreateData<T>()` - 특정 유형의 저장소 생성
    - `LoadData()` - 특정 데이터 불러오기
    - `SaveAllData()` - 모든 데이터 저장 (게임 종료 시 자동 실행)
    - `LoadAllDataAsync()` - 비동기 데이터 로드
- 주요 코드
    
    ```csharp
    public class ClientLocalStorageManager : ManagerBase
    {
        private string assetFolderPath;
        private string defaultFolder = "ClientLocalStorage";
        private Dictionary<EClientLocalStorageType, ClientLocalStorage> StorageDatas = new Dictionary<EClientLocalStorageType, ClientLocalStorage>();
    
        public override void OnEnter()
        {
            InitAssetFolderPath();
        }
    
        private void InitAssetFolderPath()
        {
            assetFolderPath = Application.platform switch
            {
                RuntimePlatform.WindowsEditor or RuntimePlatform.OSXEditor => Application.dataPath,
                RuntimePlatform.Android or RuntimePlatform.IPhonePlayer or RuntimePlatform.WindowsPlayer => Application.persistentDataPath,
                _ => assetFolderPath
            };
    
            if (!assetFolderPath.EndsWith("/"))
            {
                assetFolderPath += $"/{defaultFolder}/";
            }
        }
    
        public T CreateData<T>(EClientLocalStorageType Type) where T : ClientLocalStorage, new()
        {
            if (StorageDatas.TryGetValue(Type, out var StorageData))
            {
                return StorageData as T;
            }
    
            T NewStorage = new T();
            StorageDatas.Add(Type, NewStorage);
            return NewStorage;
        }
    
        public void SaveAllData()
        {
            foreach (var StorageData in StorageDatas.Values)
            {
                StorageData.Save(assetFolderPath);
            }
        }
    }
    ```