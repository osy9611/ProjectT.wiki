# TableGenerator

<aside>

Project J에서 작업했던 TableGenrator를 좀 더 편하게 개선하기 위해서 작업을 진행했다. 

</aside>

### Project J의 TableGenerator 방식

> 기존 Project J의 Table Generator 방식은 다음과 같은 한계를 가지고 있다.
> 
- 테이블 데이터 변경 시 Unity Editor 의존으로 인해 번거로움이 존재
- String Format 방식으로 클래스 생성 시 가독성이 떨어짐
- 다국어 로컬라이징 기능 부재.

### 개선된 주요 기능

> Project T 에서 이를 개선하여 더욱 효율적인 데이터 관리와 자동화 프로세스를 구현했다.
> 
- 클래스 자동 생성 및 데이터 직렬화 통합
    - Project J의 TableGenerator 과정
        
        ![image](https://github.com/user-attachments/assets/bdb290de-8bc6-4485-a432-1e787ebf91bc)
        
    - Project T의 TableGenrator 과정
        
        ![image](https://github.com/user-attachments/assets/50e0c595-83bf-4ff5-b777-1fd514bc19df)
        
- String Format → CodeDom 전환
    - 기존의 String Format 방식 대신 CodeDom을 도입하여 클래스 생성 코드의 가독성과 유지 보수성을 개선
    - 주요 코드
        
        ```csharp
        CodeNamespace nameSpace = new CodeNamespace("DesignTable");
        nameSpace.Imports.Add(new CodeNamespaceImport("System"));
        // ... 추가적인 네임스페이스 및 클래스 정의
        ```
        
- 로컬라이징 기능 추가
    - 언어별 데이터(byte 파일)를 로드하는 로직 구현
    - TableGenerator 툴에서는 다음 형식을 이용해 자동화를 진행
        
        ```csharp
        [ProtoMember(1)]
        public Dictionary<StringDef, string> localString = new Dictionary<StringDef, string>();
        
        public void LoadData(byte[] buffer)
        {
            MemoryStream source = new MemoryStream(buffer);
            localString = Serializer.Deserialize<LocalData>(source).localString;
        }
        
        public bool Insert(int type, string lang)
        {
            if (!localString.ContainsKey((StringDef)type))
            {
                localString.Add((StringDef)type, lang);
                return true;
            }
        
            return false;
        }
        ```