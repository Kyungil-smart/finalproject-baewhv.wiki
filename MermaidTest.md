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