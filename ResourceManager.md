# ResourceManager

<aside>

Project J의 Resource 로드 방식을 개선한 내용을 정리했다.

</aside>

### Project J의 ResourceManager

- Project J에서는 비동기 리소스 로딩을 사용할때 코루틴을 사용했다.
- 코루틴은 메인 스레드에서 실행되기 때문에 많은 작업을 동시에 처리할 경우 렉이 발생하는 경우가 있음

### 개선된 주요 기능

- UniTask를 이용해 비동기 로드가 가능하도록 구현
    - Addressable의 LoadAssetAsync를 UniTask로 감싸 비동기 로드를 구현.
    DontDestory옵션으로 특정 리소스의 지속여부를 관리
    - 주요코드
        
        ```csharp
        public async UniTask<T> LoadAndGetAsync<T>(string path, bool dontDestroy = false)
        {
        		// 이미 로드된 리소스가 있는 경우 바로 반환
        		if (datas.ContainsKey(path))
        		return (T)datas[path].ResourceData;
        		
        		// Addressables를 사용해 리소스 비동기 로드
        		var handle = Addressables.LoadAssetAsync<T>(path);
        		await UniTask.WaitUntil(() => handle.IsDone); // UniTask를 사용해 비동기 대기
        		
        		if (handle.Status != AsyncOperationStatus.Succeeded)
        		return default; // 로드 실패 시 기본값 반환
        		
        		// 로드된 리소스를 IResource로 감싸 관리
        		var resource = new IResource(path, handle.Result) { DontDestroy = dontDestroy };
        		datas.Add(path, resource);
        		
        		return handle.Result;
        }
        ```
        
    - Scene 로드 중 진행률을 콜백으로 제공, UniTask를 통해 비동기 로딩이 가능할 수 있도록 작업 진행
        
        ```csharp
        public async UniTask<AsyncOperationHandle<SceneInstance>> LoadSceneAsync(
            string sceneName,
            UnityEngine.SceneManagement.LoadSceneMode sceneMode,
            System.Action<float> onLoadingProgressAction)
        {
            var handle = Addressables.LoadSceneAsync(sceneName, sceneMode);
        
            onLoadingProgressAction?.Invoke(0);
        
            while (!handle.IsDone)
            {
                await UniTask.Yield(PlayerLoopTiming.LastPostLateUpdate);
                onLoadingProgressAction?.Invoke(handle.PercentComplete);
            }
        
            onLoadingProgressAction?.Invoke(1.0f);
            return handle;
        }
        ```