## InGame 프로젝트 설계
InGame에 필요한 스크립트와 해당 스크립트들의 상호작용을 정리한 문서입니다.

### InGame
- InGame : 게임 시작 후 ~ 게임 종료 까지

### Model
- 각 블록에 대한 정의와 동작에 관한 스크립트 입니다.
- 블록을 통제하기 위해 해당 BlockTpye의 instance에 접근하여 함수를 호출합니다.
- 하나의 블록은 아래와 같이 구성되어 있습니다.
    - BlockModel (데이터)
        - BlockController (데이터 제어)
            - BlockTypes (각 블록마다 함수 정의)


### Container
- 블록을 생성하는 역할을 담당합니다.
- 각 블록을 List 등의 구조로 관리하여 새로운 블록 타입이 추가된 경우 해당 List에 추가합니다.

### Manager
- GameManager, BoardManager, InGameUIManager 등이 있습니다.
- 각각 게임진행/보드현황/인터페이스 를 관리합니다.

![image](https://user-images.githubusercontent.com/77562357/161221150-5da4c2b6-3526-4bef-87ef-10e85fbd59ee.png)

![image](https://user-images.githubusercontent.com/77562357/161221432-c2cd7120-c3a2-4648-b336-2120ec1f6e2c.png)
