# Build System

<aside>

Project J에서는 Jenkins를 활용하여 Unity 빌드를 간단히 구현했었다.

이번 프로젝트에서는 Firebase를 활용하여 Addressable Build 기능을 추가하고, 기존 빌드 시스템을 보다 세분화하는 작업을 진행했다.

</aside>

### 전체적인 Build 과정

<p align=><img src="https://github.com/user-attachments/assets/2a578a1d-e41f-4e1f-a702-04669b5a919d" width="50%" height="50%"></p>


### Addressable Build

- Addressable Build
    - FireBaseBuildSetting()을 통해 Firerbase용 Addressable 프로파일 설정
    - Firebase 빌드를 위한 별도 Addressable 설정을 적용
        - Firebase 주소는 gs:// 형식으로 되어있어 Unity에서 지원하지 않는 URL 형식이다. Addressable 빌드로 나온 파일을 올리려면 별도의 우회 방법을 사용해야한다.
        - 우회 관련 툴은 아래 링크를 적용하였다.
        
        [RobinBird Studios / Libraries / Unity Plugins / Firebase Tools · GitLab](https://gitlab.com/robinbird-studios/libraries/unity-plugins/firebase-tools)
        
    - 주요 코드
        
        ```csharp
        public static async Task Build()
        {
            //Addressable Build를 하면 되는데 지금은 파이어 베이스 어드레서블 빌드만 하기 때문에 우선 구현함
            Debug.Log("Start FireBase Setting");
            AddressableAssetSettings settings = FireBaseBuildSetting();
            if (settings == null)
            {
                Debug.LogError("AddressableAssetSettings Fail");
                return;
            }
        
            while (EditorApplication.isCompiling)
            {
                Debug.Log("Compiling... Wait for a sec");
                await Task.Delay(5000);
            }
        
            Debug.Log("Clean Player Content");
            AddressableAssetSettings.CleanPlayerContent();
        
            Debug.Log("Build Player Content");
            AddressableAssetSettings.BuildPlayerContent();
        }
        
        //FireBase는 기본 빌드랑은 다르게 빌드를 해야한다.
        private static AddressableAssetSettings FireBaseBuildSetting()
        {
            string buildScript = "Assets/AddressableAssetsData/DataBuilders/BuildScriptFirebaseMode.asset";
            string settingAsset = "Assets/AddressableAssetsData/AddressableAssetSettings.asset";
        
            //Get Setting Object
            AddressableAssetSettings settings;
            settings = AssetDatabase.LoadAssetAtPath<ScriptableObject>(settingAsset) as AddressableAssetSettings;
        
            if (settings == null)
                Debug.LogError($"{settingAsset} Couldn't be found or isn't a setting object .");
        
            //Set Profile
            string profileName = "FireBaseBuild";
            string profileId = settings.profileSettings.GetProfileId(profileName);
            if (string.IsNullOrEmpty(profileId))
                Debug.LogWarning($"Couldn't find a profile named, {profileName}");
            else
                settings.activeProfileId = profileId;
        
            //Set Builder
            IDataBuilder builderScript = AssetDatabase.LoadAssetAtPath<ScriptableObject>(buildScript) as IDataBuilder;
            if (builderScript == null)
            {
                Debug.LogError($"{buildScript} couldn't be found isn't a build script");
                return null;
            }
        
            int index = settings.DataBuilders.IndexOf((ScriptableObject)builderScript);
            if (index > 0)
                settings.ActivePlayerDataBuilderIndex = index;
            else
                Debug.LogWarning($"{builderScript} must be added to ths DataBuilders list before it can be made active. Using last run builder instead.");
        
            return settings;
        }
        ```
        
- Firebase Upload
    - Addressable 빌드를 실행하고 완료되면 Firebase Storage에 업로드
    - Firebase 업로드 후 빌드 실행 및 정리 작업 수행
    - 주요 코드
        
        ```csharp
        public async System.Threading.Tasks.Task UploadFiles()
        {
            storage = FirebaseStorage.DefaultInstance;
            storageRef = storage.GetReferenceFromUrl(uploadData.URL);
        
            Debug.Log($"Upload File Count {uploadData.FilePaths.Length}");
        
            var uploadTasks = uploadData.FilePaths.Select(async filePath =>
            {
                string fileName = System.IO.Path.GetFileName(filePath);
                StorageReference targetRef = storageRef.Child($"{uploadData.ServerFolderPath}/{fileName}");
                var newMetaData = new MetadataChange();
        
                return targetRef.PutFileAsync(filePath, newMetaData, new StorageProgress<UploadState>
                    (state =>
                    {
                        Debug.Log($"{fileName} - Progress : {state.BytesTransferred} of {state.TotalByteCount} bytes transferred.");
                    }))
                    .ContinueWith(task =>
                    {
                        if (task.IsFaulted)
                        {
                            // 실패 처리 추가
                            Debug.LogError($"{fileName} upload failed: {task.Exception}");
                        }
                        else if (task.IsCanceled)
                        {
                            // 취소 처리 추가
                            Debug.LogWarning($"{fileName} upload canceled.");
                        }
                        else
                        {
                            // 성공 처리 추가
                            Debug.Log($"{fileName} upload completed successfully.");
                        }
                    });
            });
        
            await Task.WhenAll(uploadTasks);
        
            Debug.Log("All uploads completed successfully.");
        }
        ```
        

### Unity Build

- PreBuild
    - Jenkins에서 들어온 커멘드 라인에 기반해 빌드 플랫폼, 빌드할 버전을 설정
    - Addressable 빌드 및 FireBase에 Addressable 빌드 파일을 업로드
    - 주요 코드
        
        ```csharp
                public static async void PreBuild()
                {
                    //우선 커멘드 라인에 들어온 Args를 읽는다.
                    string[] commandLienArgs = Environment.GetCommandLineArgs();
                    BuildTarget buildTarget = BuildTarget.NoTarget;
                    string buildVersion = string.Empty;
        
                    for (int i = 0; i < commandLienArgs.Length; ++i)
                    {
                        switch (commandLienArgs[i])
                        {
                            case "-BUILD_TARGET":
                                if (!System.Enum.TryParse(commandLienArgs[i + 1], out buildTarget))
                                {
                                    Debug.Log($"Build Target Is Not Found : {commandLienArgs[i + 1]}");
                                    return;
                                }
                                break;
                            case "-BUILD_VERSION":
                                buildVersion = commandLienArgs[i + 1];
                                break;
                        }
                    }
        
                    Debug.Log("Start Addressable Build");
        
                    //Addressable FireBase 빌드
                    await AddressableBuild.Build();
        
                    Debug.Log("End Addressable Build");
        
                    Debug.Log("Start Upload Addressabe");
        
                    //Addressabe FireBase 빌드 파일 업로드
                    FirebaseUploader uploader = new FirebaseUploader(buildTarget, buildVersion);
                    var task = uploader.UploadFiles();
                    await task;
        
                    Debug.Log("Start Build");
                    await Build(buildTarget, buildVersion);
                    await PostBuild();
        
                    //빌드된 파일 제거
                    uploader.DeleteFiles();
        
                }
        ```
        
- Build
    - 각 빌드 플랫폼에 맞게 빌드를 진행
    - 주요 일부 코드
        
        ```csharp
         [MenuItem("Build/AOS")]
         public static void Build_AOS()
         {
             BuildPlayerOptions buildPlayerOptions = new BuildPlayerOptions();
             buildPlayerOptions.scenes = FindEnableEditorScenes();
             buildPlayerOptions.target = BuildTarget.Android;
             buildPlayerOptions.options = BuildOptions.None;
             buildPlayerOptions.locationPathName = "Builds/AOS/test.apk";
        
             StartBuild(buildPlayerOptions);
         }
        ```
        
- PostBuild
    - 빌드 후 필요없는 데이터 정리 및 업로드를 위한 로직을 처리
    - 현재는 아직 사용하고 있지는 않는다.