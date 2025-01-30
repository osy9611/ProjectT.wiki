# SceneManager

<aside>

Project J의 씬 관리를 좀 더 확장성 있게 만들도록 만드는것을 목적으로 작업을 진행했다.

</aside>

### Project J에서의 SceneManager

- 씬 로딩,UI 관리, 플레이어 및 몬스터 로드 등 초기화가 많아 유지보수와 확정성이 떨어졌음
- 씬을 전환할 떄 이전 씬의 리소스가 해제되지 않아 메모리 증가.

### 개선점

- SceneBase
    - SceneBase 클래스를 상속받아서 씬 마다 리소스 로딩을 할 수 있도록 구현
    - 씬 전환이 시작될 때와 종료도리 떄 이벤트를 호출하여, 씬 변경 시 필요한 정리 및 초기화 로직을 자동으로 실행할 수 있도록 개선
    - 주요코드
    
    ```csharp
     public abstract class SceneBase : MonoBehaviour
     {
         private float currentProgress = 0.0f;
    
         public List<SceneBase> SubScenes = new List<SceneBase>();
    
         public string SceneFileName;
    
         #region Methods
         public virtual async UniTask OnEnter(float progress,params object[] data) { }
         public virtual void OnExit() { }
    
         public abstract void OnInitialize();
    
         public abstract void OnFinalize();
    
         public virtual void OnUpdate(float dt) { }
    
         public virtual async UniTask LoadAdditiveScene(System.Action callback) { }
         #endregion
     }
    ```
    
- OnTransitionTask
    - 씬 전환시 OnExit(), OnFilnalize()를 호출하여 기존 씬을 정리
    - 씬 전환시 리소스 해제를 할 수 있도록 구현
    - 새로운 씬을 로드한 후 OnEnter를 호출하여 초기화 작업을 수행
    - 주요 코드
        
        ```csharp
        private async UniTask OnTransitionTask<T>(string sceneName, float fadeOutDuration, System.Action<eSceneTransitionErrorCode> completed, params object[] data) where T : SceneBase
        {
            if (currentScene != null)
            {
                currentScene.OnExit();
                GameObject.Destroy(currentScene);
            }
        
            await Global.Resource.ReleaseAllAsync();
            await Resources.UnloadUnusedAssets();
            await UniTask.Yield();
        
            await Global.Resource.LoadSceneAsync(sceneName, LoadSceneMode.Single, progress =>
            {
                Debug.Log($"Loading Scene: {progress * 100}%");
            });
        
            currentScene = RootObject.GetOrAddComponent<T>();
            AddPage(currentScene);
            await currentScene.OnEnter(0.0f, data);
            completed?.Invoke(eSceneTransitionErrorCode.Success);
        }
        ```