```mermaid
sequenceDiagram
    participant Title
    participant ModeSelect
    box Session
    participant StageSelect
    participant Stage1
    participant StageN
    participant SN2 as StageN+2
    end
    Note over Title, SN2 : ServiceLocater
    Note over Title, SN2 : SceneManager(mono)
    Note over Title, SN2 : UIManager(mono)
    Note over StageSelect, SN2 : GameManager(mono)
    Note over StageSelect, SN2 : RelicManager(mono)
    Note right of Stage1: MonsterManager(mono)
    Note right of Stage1: PlayerManager(mono)
    Note right of Stage1: SortManager(mono)
    Note right of StageN: MonsterManager(mono)
    Note right of StageN: PlayerManager(mono)
    Note right of StageN: SortManager(mono)

    Note over Title, StageN: SoundManager(mono)
    Note over Title, StageN: GoogleLoginManager(mono)
    Note over Title, StageN: GoogleAdsManager(mono)
    Note over Title, StageN: LocalizingManager(mono)
```

## DDOL
### DataManager
- 초기 시작시부터 데이터 로딩.
### SceneManager
- 씬 로딩
- 현재 씬에 대한 정보
- 세션Scene 관리
### UIManager
- UI에 접근할 서브 로케이터
### SoundManager
- 환경음, 효과음, UI Sound 관리
### GoogleAdsManager
### GoogleLoginManager
### LocalizingManager
## Session
### GameManager
- 스테이지 선택Scene
  - 스테이지 노드를 선택하면 해당 노드의 정보를 가짐.
  - 인게임으로 전환 시 해당 노드의 정보를 기반으로 인게임에 속한 매니저에 데이터 전달.
- 인게임
  - 게임 승패 처리
### RelicManager
- 영구히 획득한 보상 관리.
  - Ingame 시작 시 플레이어에게 버프 제공
  - Ingame 종료 시 획득한 보상 추가
## None (씬 전환시 소멸)
### MonsterManager
- 어떠한 몬스터를 가지고 있는지 주입
- 웨이브 관리
  - 옵저버 패턴을 이용한 웨이브 상태 표기
- 몬스터 풀 관리
### PlayerManager
- 4개의 플레이어블 캐릭터 접근
- 플레이어 경험치 및 레벨 관리
- 스폰 포인트와 부활위치 관리
### SortManager
- 3-sort에 관한 로직 관리.