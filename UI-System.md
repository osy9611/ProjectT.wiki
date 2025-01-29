# UI System

<aside>

기존의 Project J UI System에서 사용했던 방식을 사용하다 보니 개편이 필요할거 같아 작업을 진행했다.

</aside>

### Project J 에서의 UI System

- Scene, Popup, Element UI로 나누어짐으로 의해 관리해야하는 코드가 복잡해지고 유지 보수가 어렵다는 문제가 있었음
- 기존 UI 시스템은 Scene 단위로 구성되어 있었으며, 각 UI가 서로 종속적으로 연결되어 있어 유동적인 UI 생성을 하기 어려운 문제가 있었다. 
<br/>이로 인해 특정 UI를 독립적으로 활성화하거나 재사용하는 것이 어렵고, UI 관리의 복잡성이 증가하는 문제가 발생했다.

### 개선점

- 기존의 Scene, Popup, Element 형식을 하나의 UIBase로 통합을 시켰다.
- UI는 다음과 같이 관리를 진행하려고 한다.
    
    ```csharp
        public enum eUIContainerType
        {
            System,  // 게임 시스템 UI 관련
            Dynamic, // 동적 UI 관련
            Static,   // 정적 UI 관련
            HUD //Hp, 데미지 폰트 관련
        }
    ```
    

- Static UI 같은 경우에는 Stack을 이용해 UI 추적이 가능하도록 만들었다.
    - Static Type 의 UI는 게임 진행 중 유지되어야 하고, 닫았다가 다시 열었을 때 이전 상태를 유지해야하는 UI이기 때문
    - 주요 코드
        
        ```csharp
        public void RegisterStackUI(UIBase uiBase)
        {
            if (uiBase == null)
            {
                Global.Instance.Log($"[UIManager] RegisterStackUI() UIBase is Null", "A45FF8");
                return;
            }
        
            if (UIStack.Count == 0 || UIStack.Last() != uiBase)
            {
                if (uiBase.Type != eUIContainerType.Static)
                {
                    Global.Instance.Log($"[UIManager] This UIBase Is Not Static UI : {uiBase.name}", "A45FF8");
                    return;
                }
        
                Global.Instance.Log($"[UIManager] RegisterStackUI() Success Register UI : {uiBase.name}", "A45FF8");
        
                UIStack.RemoveAll(x => x == uiBase);
                UIStack.Add(uiBase);
        
                string testDebugStr = $"After Register Remain StackUI \n ";
        
                foreach (var ui in UIStack)
                {
                    testDebugStr += ui.name;
                    if (ui != UIStack.Last())
                        testDebugStr += "\n ";
                }
        
                Global.Instance.Log(testDebugStr, "A45FF8");
            }
        }
        ```
        
- HUD는 지속적으로 생성/제거되는 상황이 높이 최적화를 위해 오브젝트 풀링을 적용헀다.
    - 주요코드
    
    ```csharp
    public async UniTask<T> GetHudAsync<T>(HudDefine.eHudType type, PivotInfo pivotInfo) where T : ComHudAgent
    {
        string path = HudDefine.GetPath(type);
        if (string.IsNullOrEmpty(path))
            return default(T);
    
        T hud = await Global.Resource.LoadAndGetAsync<T>(path);
        GameObject poolObj = await Global.Pool.GetAsync(hud.gameObject);
        hud = poolObj.gameObject.GetComponent<T>();
        hud.RegisterInfo(pivotInfo);
        return hud;
    }
    ```