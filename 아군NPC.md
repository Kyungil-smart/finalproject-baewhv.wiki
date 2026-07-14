# 아군 캐릭터 시스템 기술문서

> **프로젝트**: Atra's Order: Sort Heroes (6조)  
> **담당 파트**: 플레이어 캐릭터 시스템  
> **작성자**: 최원탁  
> **엔진**: Unity 6 / C#  
> **플랫폼**: Android (1080×2400)

---

## 1. 시스템 개요

본 프로젝트의 전투 시스템에서 플레이어 측은 4명의 아군 캐릭터(전사, 궁수, 마법사, 힐러)가 화면 하단에 배치되어, 상단에서 내려오는 몬스터를 자동으로 전투하는 구조입니다.

기획 의도상 플레이어는 전투에 직접 개입하지 않고, 전투 전 3-Sort 단계에서 버프를 부여하거나 액티브 스킬 발동 타이밍을 선택하는 것이 핵심 조작입니다. 따라서 캐릭터 AI는 상태 머신 기반으로 스폰 → 탐색 → 추적 → 공격 → 사망/부활을 자율적으로 수행하도록 설계했습니다.

직업별 차이는 서브클래스가 아닌 데이터 테이블과 Inspector 설정값으로 결정됩니다. 하나의 BaseCharacter 클래스가 전사·궁수·마법사·힐러 모두를 처리하며, 탐색 방식(EFindType), 액티브 스킬 실행 방식(EActiveSkillBehavior), 스킬 데이터(SKILL_TABLE) 등의 조합으로 역할이 분기됩니다.

---

## 2. 클래스 구조

### 2-1. 상속 관계

플레이어 캐릭터의 클래스 구조는 크게 두 갈래로 나뉩니다. 캐릭터 본체를 담당하는 BaseController 계열과, 캐릭터의 생성·관리를 담당하는 PlayerManager입니다.

```
BaseController (abstract)  ← ITargetable 구현, 팀 공용 부모 클래스
  └─ BaseCharacter         ← 플레이어 전용 로직

BaseManager<T> (시스템 설계 담당 작성)  ← Service Locator 패턴
  └─ PlayerManager (partial class)
       ├─ PlayerManager.cs              ← 스폰, 버프, 부활, 유물
       └─ PlayerManagerForEXP.cs        ← EXP/레벨업 (팀장 작성)
```

BaseController는 플레이어와 몬스터가 공통으로 사용하는 추상 클래스이며, 이 뼈대 위에 플레이어 전용 기능을 BaseCharacter에서 구현했습니다.

PlayerManager는 partial class로 분리하여, 스폰·버프·부활·유물 로직은 PlayerManager.cs에, EXP·레벨업 로직은 PlayerManagerForEXP.cs에 배치했습니다. PlayerManager는 시스템 설계 담당이 구축한 Service Locator 패턴을 통해 다른 시스템에서 `Service.Get<PlayerManager>()`로 접근할 수 있습니다.

### 2-2. 컴포넌트 구성

하나의 플레이어 프리팹에는 다음 컴포넌트가 부착되어 있습니다.

| 컴포넌트 | 담당 | 역할 |
|---------|------|------|
| BaseCharacter | 플레이어 담당 | 상태머신, 스킬, 스탯, 부활 등 캐릭터 핵심 로직 |
| BaseSkill | 몬스터 담당 기반 / 일부 플레이어 담당 | 스킬 실행 허브, Effect 분기, 범위 탐지 |
| CharacterMovement | 몬스터 담당 | NavMeshAgent 래핑, 이동·정지·애니메이션 |
| PlayerRelics | 플레이어 담당 | 유물 효과 발동 (마법 활, 보호막) |
| NavMeshAgent | Unity 내장 | 2D 경로 탐색 (NavMeshPlus) |

### 2-3. 직업 분기 방식

전사·궁수·마법사·힐러를 서브클래스로 나누지 않고, 하나의 BaseCharacter로 4직업 모두를 처리합니다. 직업별 차이는 데이터 테이블과 Inspector 설정값의 조합으로 결정됩니다.

| 분기 요소 | 결정하는 것 | 설정 위치 |
|----------|-----------|----------|
| EFindType | 타겟 탐색 방식 (Nearest / Farthest / LowestHp) | PlayerStats (Inspector) |
| EActiveSkillBehavior | 액티브 스킬 실행 방식 (Instant / DotField) | PlayerStats (Inspector) |
| SKILL_TABLE | 기본공격·액티브 스킬 데이터 | JSON 데이터 테이블 |
| CHARACTER_TABLE | 기본 스탯, 스킬 ID | JSON 데이터 테이블 |

이 구조를 선택한 이유는, 4직업의 전투 흐름(스폰 → 탐색 → 추적 → 공격 → 사망)이 동일하고 차이가 나는 부분이 스킬 데이터와 탐색 방식뿐이기 때문입니다. 서브클래스로 나누면 공통 로직의 수정 시 4곳을 모두 변경해야 하는 부담이 생기므로, 데이터 기반 분기 방식을 채택했습니다.

### 2-4. 아키텍처 — MVP 패턴 적용

플레이어 시스템은 MVP(Model-View-Presenter) 패턴을 기반으로 설계했습니다. 스탯 데이터(Model)가 변경되면 Observer 패턴을 통해 UI(View)에 자동으로 반영되며, View는 Model을 직접 참조하지 않습니다.

| 계층 | 역할 | 해당 요소 |
|------|------|----------|
| Model | 데이터 관리 | CharacterStats(스탯 struct), Skill(스킬 데이터), JSON 데이터 테이블 |
| View | 화면 표시 | HPBarUI(머리 위 HP바), CharacterSlotUI(슬롯 UI), IngameBottomUIController |
| Presenter | Model과 View 중재 | BaseCharacter, PlayerManager |

Presenter인 BaseCharacter는 `BindHpUI()`, `BindSkillUI()`, `BindDeathUI()` 세 가지 바인딩 메서드를 통해 View를 Model에 구독시킵니다. 이후 Model 측의 데이터가 변경되면 View가 자동으로 갱신됩니다.

이 연결은 팀장님이 구축한 `ObserveValue<T>`와 `RatioIntValue` 옵저버 유틸리티를 활용합니다. 예를 들어 HP가 변경되면 `RatioIntValue`의 리스너가 발동하여 HP바의 비율과 슬롯 UI의 수치가 동시에 갱신되며, 사망 여부가 변경되면 `ObserveValue<bool>`의 리스너가 발동하여 슬롯의 사망 표시가 전환됩니다.

이 구조를 선택한 이유는, 스탯을 변경하는 경로가 Sort 버프, 레벨업, 유물, 피격, 회복 등 여러 곳에 분산되어 있기 때문입니다. 각 경로에서 UI 갱신 코드를 직접 호출하면 누락이 발생하기 쉬우므로, 데이터 변경 시 자동으로 UI가 반응하는 옵저버 기반 구조가 적합했습니다.

---

## 3. 초기화 흐름

캐릭터가 게임에 등장하기까지의 흐름은 Addressables 비동기 로드에서 시작됩니다. PlayerManager가 Awake 시점에 프리팹 로드를 요청하고, 로드 완료 콜백에서 캐릭터 스폰이 이루어집니다.

튜토리얼 모드 여부에 따라 분기하는 이유는, 튜토리얼에서는 연출 흐름에 맞춰 캐릭터를 한 명씩 등장시켜야 하기 때문입니다. 일반 모드에서는 4명을 한꺼번에 스폰합니다.

### 3-1. 일반 모드 (SpawnAllCharacters)

<details>
<summary>초기화 흐름도 (펼치기)</summary>

```mermaid
flowchart TD
    A[PlayerManager.Awake] --> B[LoadCharcterPrefab]
    B --> C[Addressables.LoadAssetAsync 완료]
    C --> D{TutorialManager?}
    D -->|없음| E[SpawnAllCharacters]
    E --> F[배열 초기화 + LoadStaticValues]
    F --> G[for문: 4캐릭터 스폰 + Init + UI 슬롯 생성]
    G --> H[ApplyRelicStats]
    H --> I[for문: UI 바인딩 3종]
    I --> J[SortManager 슬롯 동기화]
    J --> K[GameManager 상태 변화 구독]
```

</details>

유물 적용(ApplyRelicStats) 이후에 UI 바인딩을 수행하는 이유는, 유물로 증가된 최대 HP가 HP바의 최대치에 반영되어야 하기 때문입니다. 순서가 바뀌면 HP바가 유물 적용 전의 수치로 표시되는 문제가 발생합니다.

### 3-2. 튜토리얼 모드

<details>
<summary>튜토리얼 스폰 흐름도 (펼치기)</summary>

```mermaid
flowchart TD
    A[Addressables 완료 콜백] --> B{TutorialManager?}
    B -->|존재| C[SpawnSingleCharacter 0 - 전사]
    C --> D[SpawnSingleCharacter 2 - 마법사]
    D --> E[ApplyRelicStats]
    E --> F[SortManager.AutoSetupUISlots]
    F --> G[GameManager 상태 변화 구독]
```

</details>

튜토리얼에서는 전체 4명이 아닌 일부 캐릭터만 스폰되므로, _characters 배열에 null 인덱스가 존재하게 됩니다. SpawnSingleCharacter 내부에서 배열이 아직 생성되지 않은 경우 첫 호출 시 1회 초기화하며, 개별 캐릭터마다 UI 바인딩까지 완료합니다.

이 구조에서 주의할 점은, 이후 Sort 버프 적용이나 전투 상태 전환 등 캐릭터 배열을 순회하는 모든 로직에서 null 체크가 필요하다는 것입니다. 이 방어 코드가 누락되어 **튜토리얼 Sort 후 스탯 적용 에러**가 발생했으며, 이를 수정하여 해결했습니다.

### 3-3. BaseCharacter.Init()

<details>
<summary>Init 흐름도 (펼치기)</summary>

```mermaid
flowchart TD
    A["Init(CharacterRawData, PlayerStats)"] --> B[애니메이터 오버라이드 로드]
    B --> C[공격 효과음 매핑]
    C --> D[스킬 컷신 주소 저장]
    D --> E["_baseStats 생성 (데이터 테이블 원본)"]
    E --> F["_currentStats = _baseStats"]
    F --> G["skills 구성: [0] 기본공격 / [1] 액티브"]
    G --> H[탐색 타입 / 전투 설정 초기화]
    H --> I[CurrentHp / 이동속도 동기화]
    I --> J[StateMachine → SpawnPlayerState]
```

</details>

skills[0]에 기본공격이 먼저 들어가야 하는 이유는, AttackPlayerState에서 UseSkill 호출 시 참조하는 SkillTargetIndex의 기본값이 0이기 때문입니다. 초기 개발 과정에서 스킬 리스트의 인덱스 순서가 보장되지 않아 기본공격이 발동되지 않는 문제가 발생했고, Init 내부에서 기본공격을 [0], 액티브 스킬을 [1]로 인덱스 순서를 명시적으로 지정하여 해결했습니다.

---

## 4. 이중 스탯 구조

### 4-1. 설계 배경

플레이어의 스탯은 BaseController에서 `_currentStats`와 `_baseStats` 두 개의 CharacterStats struct로 분리하여 관리합니다. 처음부터 이 구조였던 것은 아니며, 개발 과정에서 문제를 해결하면서 현재 형태로 발전했습니다.

데모 단계에서는 ScriptableObject(`CharacterBaseData`)를 사용하여 직업별 SO 에셋 4개로 스탯을 관리했습니다. 이때 BaseController에 `_stats`가, BaseCharacter에 별도의 `_currentStats`가 공존하고 있었고, `Stats`를 읽는 곳은 인스펙터 값을, `stat`을 읽는 곳은 SO 값을 참조하는 이중 참조 문제가 있었습니다. 이 문제는 PlayerManager 작업 과정에서 발견되었고, CBT 단계로 넘어가면서 데이터 소스를 SO에서 JSON 데이터 테이블(`CharacterTable`)로 전환하는 과정에서 중복 변수를 제거하고 스탯을 단일 경로로 통합하여 해결했습니다. SO 클래스는 Inspector 전용 설정값(`PlayerStats` struct)으로 역할을 분리했습니다.

이후 Sort 버프 리셋 과정에서 두 번째 문제가 발생했습니다. 매 웨이브가 끝나면 Sort에서 올라간 임시 버프를 제거해야 하는데, 스탯이 하나뿐이면 "원래 값이 얼마였는지"를 알 수 없어 레벨업이나 유물로 올라간 영구 수치까지 함께 롤백되는 현상이 있었습니다.

세 번째로, 몬스터 보스 스킬 중 플레이어에게 디버프를 거는 기믹에서 추가적인 문제가 확인되었습니다. 디버프 해제 시 스탯을 통째로 복원하는 방식을 사용하고 있었는데, 디버프가 걸려있는 동안 레벨업이나 Sort 버프로 변경된 수치가 해제 시점에 함께 사라지는 버그가 발생했습니다.

이 문제들을 해결하기 위해, 원본 복원 방식 대신 영구 기준선(`_baseStats`)을 유지하면서 변화량을 기록하여 차감하는 델타 기반 구조로 재설계했습니다.

### 4-2. UpdateStats — 단일 진입점

모든 스탯 변경은 BaseCharacter의 `UpdateStats` 메서드를 거칩니다. 이 메서드는 `_currentStats`와 `_baseStats`를 동시에 갱신하면서 HP 최대치와 현재 HP를 동기화합니다.

이 메서드를 도입하게 된 계기는 **HP바 오버플로우 버그**였습니다.

캐릭터의 "최대 HP"를 저장하는 곳이 두 곳 있었습니다. 하나는 스탯 구조체 안의 `_maxHp` 필드이고, 다른 하나는 HP바 UI의 분모로 사용되는 `CurrentHp.MaxValue`입니다. HP바는 `CurrentHp.Value / CurrentHp.MaxValue` 비율로 표시되기 때문에, 이 두 값이 항상 동기화되어야 합니다.

기존에는 `PlayerManager`에서 스탯 변경 시 구조체를 통째로 교체하는 방식을 사용하고 있었습니다. 이 방식은 구조체 안의 `_maxHp`는 갱신하지만, 별도 변수인 `CurrentHp.MaxValue`는 건드리지 않았습니다. `CurrentHp.MaxValue`는 최초 `Init()` 시점에 설정된 값 그대로 남아있기 때문에, Sort 버프나 레벨업으로 `_maxHp`만 올라가면 분모는 그대로인데 분자만 커져서 HP바가 100%를 초과하는 현상이 발생했습니다.

실제로 전사 120%, 궁수 129%, 마법사 135%, 힐러 308%까지 수치가 넘어가는 것을 확인했습니다. 힐러가 특히 심했던 이유는 기본 체력이 가장 낮은 상태에서 자기 자신도 힐 대상에 포함되기 때문에, 분모는 초기값에 머물러 있는데 분자만 계속 올라갔기 때문입니다.

이를 해결하기 위해 BaseCharacter에 `UpdateStats` 메서드를 만들어, 스탯 구조체 교체와 `CurrentHp.MaxValue` 갱신을 하나의 진입점에서 처리하도록 했습니다. `PlayerManager`의 `ApplyBuff`, `ApplySingleStat`, `ApplyRelicStats`, `ResetSortBuffs` 등 모든 스탯 변경 경로에서 직접 대입 대신 이 메서드를 호출하도록 교체하여, 어디서 스탯이 바뀌든 HP바가 정확하게 표시되도록 했습니다.

이후 최대 HP가 증가할 때 현재 HP도 증가분만큼 자동 회복되어야 한다는 요구가 추가되었고, 증가분을 계산하여 사망 상태가 아닌 경우에만 현재 HP에 반영하는 방식으로 구현했습니다. 사망 캐릭터의 스탯은 갱신하되 HP 회복은 부활 시점에서 처리하도록 분리했습니다.

### 4-3. 스탯 적용 계층

스탯은 아래 순서로 누적되며, 각 계층은 독립적으로 적용/해제가 가능합니다.

```mermaid
flowchart TD
    A["데이터 테이블 원본 (CHARACTER_TABLE)"] --> B["유물 효과 (ApplyRelicStats)"]
    B --> C["레벨업 보상 (ApplySingleStat)"]
    C --> D["3-Sort 버프 (ApplyBuff)"]
    D --> E[최종 전투 스탯]

    B -.-|"퍼센트 합산 후 1회 곱셈"| B
    C -.-|"고정값 가산"| C
    D -.-|"고정값 가산 + _sortBuffStats 델타 기록"| D
```

유물의 퍼센트 보너스를 합산 후 1회 적용하는 이유는 두 가지입니다. 첫째, 순차적으로 곱하면 복리로 계산되어 기획 의도보다 높은 수치가 나오기 때문입니다. 예를 들어 기본 공격력 100에 10% 보너스가 두 번 적용되는 경우, 합연산 방식은 퍼센트를 먼저 더해서(10% + 10% = 20%) 기본값에 1회 적용하므로 100 + 20 = 120이 됩니다. 반면 곱연산 방식은 각 보너스를 백분율로 변환하여(10% → 1.1) 순차적으로 곱하므로 100 × 1.1 × 1.1 = 121이 됩니다. 둘째, 퍼센트와 고정값이 섞여있을 때 적용 순서에 따라 결과가 달라지는 문제가 있습니다. 퍼센트를 먼저 합산하여 기본값에 적용한 뒤 고정값을 별도로 가산하는 방식으로, 적용 순서에 따른 편차를 없앴습니다.

---

## 5. 상태 머신

### 5-1. 구조

플레이어 캐릭터의 AI는 상태 머신 패턴으로 구현했습니다. `PlayerStateMachine`이 현재 상태를 관리하며, `ChangeState()` 호출 시 현재 상태의 `Exit()` → 새 상태의 `Enter()` 순서로 전이가 이루어집니다.

상태 클래스는 `PlayerBaseState`를 상속받으며, 생성자에서 `_owner`(BaseCharacter)를 주입받아 캐릭터의 데이터와 기능에 접근합니다. `BaseCharacter`의 `Update()`와 `FixedUpdate()`는 상태머신에 위임하여, 각 상태가 자신의 로직만 관리하도록 했습니다.

### 5-2. 상태 전이도

```mermaid
stateDiagram-v2
    [*] --> Spawn
    Spawn --> Idle : 홈 도착
    Idle --> Chase : 타겟 발견 (사거리 밖)
    Idle --> Attack : 타겟 발견 (사거리 내 / 힐러)
    Chase --> Attack : 사거리 도달
    Chase --> Idle : 타겟 소실 / 추적범위 이탈
    Attack --> Idle : 타겟 소실 / 사망
    Attack --> Chase : 사거리 이탈
    Idle --> Die : HP ≤ 0
    Chase --> Die : HP ≤ 0
    Attack --> Die : HP ≤ 0
    Die --> Spawn : 부활 완료
```

### 5-3. 각 상태별 동작

<details>
<summary>상태별 상세 설명 (펼치기)</summary>

**SpawnPlayerState**

Spawn 상태는 캐릭터가 스폰 지점에서 배치 위치(homePosition)까지 걸어가는 상태입니다. Enter 시 장애물 회피를 비활성화하고 homePosition으로 이동 명령을 내리며, 도착하면 Idle로 전이합니다. Exit에서는 장애물 회피를 복원하고, 위치를 homePosition으로 보정한 뒤, 전원 스폰 완료 여부를 PlayerManager에 알립니다.

**IdlePlayerState**

Idle 상태는 대기 및 타겟 탐색을 담당합니다. 타겟이 없으면 homePosition으로 복귀하고, FixedUpdate에서 `FindTarget()`으로 범위 내 타겟을 탐색합니다. 타겟이 발견되면 사거리 판단에 따라 Attack 또는 Chase로 분기합니다.

**ChasePlayerState**

Chase 상태는 타겟을 향해 이동하는 상태입니다. 매 프레임 타겟과의 거리를 계산하여, 타겟이 소실되거나 추적 범위를 벗어나면 Idle로 복귀하고, 사거리에 도달하면 Attack으로 전이합니다.

**AttackPlayerState**

Attack 상태는 기본공격을 실행하는 상태입니다. 쿨타임(`SkillCoolTime`)이 충족되면 공격 애니메이션 트리거 + `UseSkill()` + SFX 재생이 한 세트로 발동됩니다. 타겟이 소실되거나 사망하면 Idle로, 사거리를 벗어나면 Chase로 전이합니다.

힐러(`EFindType.LowestHp`)의 경우, 매 공격 후 `FindTarget()`을 다시 호출하여 가장 HP가 낮은 아군으로 타겟을 갱신합니다. 전원 풀피이면 null이 반환되어 Idle로 복귀합니다.

**DiePlayerState**

Die 상태는 캐릭터 사망 시 진입합니다. Enter에서 이동을 정지하고 `SetActive(false)`로 비활성화한 뒤, `PlayerManager.StartRevive()`를 호출하여 부활 타이머를 시작합니다.

부활 코루틴을 PlayerManager에서 실행하는 이유는, 캐릭터 본인의 GameObject가 `SetActive(false)`로 비활성화되면 해당 오브젝트에서 실행 중인 코루틴이 자동으로 중단되기 때문입니다. 부활 타이머가 중간에 끊기지 않도록, 비활성화되지 않는 PlayerManager에서 코루틴을 관리합니다.

부활이 완료되면 DiePlayerState의 `Exit()`에서 `Revive()`가 호출되어 HP 복구, 사망 플래그 해제, 탐색 타입 리셋이 이루어지고, SpawnPlayerState로 전이하여 배치 위치로 다시 걸어갑니다.

</details>

### 5-4. CC(행동불가) 처리

`isCC` 플래그가 true인 동안 Idle, Chase, Attack 상태의 `Update()` / `FixedUpdate()` 첫 줄에서 return하여 모든 행동이 정지됩니다. CC는 몬스터 담당이 작성한 스킬 코루틴에서 설정되며, 지속시간이 끝나면 해제됩니다.

### 5-5. 방향 전환 (FaceTarget)

Chase와 Attack 상태에서는 매 프레임 `FaceTarget()`을 호출하여 캐릭터의 스프라이트 방향을 타겟 쪽으로 전환합니다. 몬스터 담당이 작성한 `CharacterMovement`의 `LastDir` 프로퍼티를 개방하여, 이동 중이 아닐 때도(Attack 상태) 방향 정보를 외부에서 설정할 수 있도록 했습니다.

---

## 6. 스킬 시스템

### 6-1. 스킬 데이터 구조

캐릭터의 스킬은 `BaseSkill.skills` 리스트에 `Skill` 객체로 관리됩니다. `Init()` 시점에 JSON 데이터 테이블(`SKILL_TABLE`)에서 조회하여 구성되며, 인덱스가 스킬의 역할을 결정합니다.

| 인덱스 | 역할 | 등록 시점 |
|:---:|------|----------|
| [0] | 기본공격 | Init()에서 CHARACTER_TABLE의 ATK_ID로 조회 |
| [1] | 액티브 스킬 | Init()에서 CHARACTER_TABLE의 SKILL_ID로 조회 |
| [2] | 유물 스킬 (조건부) | ApplyRelicStats()에서 동적 추가 — 궁수 화살비("6508") / 마법사 지진마법("6509") |

### 6-2. 기본공격 흐름

AttackPlayerState에서 쿨타임이 충족되면 `BaseCharacter.UseSkill(0)` → `BaseSkill.UseSkill(0)`으로 호출이 이어지며, 스킬 데이터의 `SKILL_TYPE`에 따라 단일 타겟 또는 범위 공격으로 분기됩니다.

쿨타임은 `SKILL_TABLE.SKILL_TIME`에 값이 있으면 해당 값을 사용하고, 없으면 캐릭터의 `_attackSpeed`를 쿨타임으로 사용합니다.

**직업별 기본공격 처리**

| 직업 | Effect | 동작 |
|------|--------|------|
| 전사 | ATTACK_BASE | 공격력 × 배수로 단일 타겟 데미지 |
| 궁수 | ATTACK_BASE | 동일 계산 + `attackHitCount`에 따라 다타(3타) 반복 |
| 마법사 | ATTACK_BASE | 동일 계산 (단일 타겟) |
| 힐러 | HP | 공격력 × 배수로 아군 대상 회복 (`SetHeal`) |

궁수의 기본공격에서는 추가로 `PlayerRelics.TryMagicBow()`가 호출됩니다. 연속공격 확률(`_doubleAtkRate`)에 따라 확률적으로 추가 타격을 가하는 유물 효과입니다.

### 6-3. 액티브 스킬 흐름

액티브 스킬은 UI 터치를 통해 발동되며, `TryUseActiveSkill()`에서 검증 → `ExecuteActiveSkill()`에서 실행의 2단계로 분리되어 있습니다.

<details>
<summary>액티브 스킬 흐름도 (펼치기)</summary>

```mermaid
flowchart TD
    A[UI 터치] --> B{_isDead?}
    B -->|Yes| Z[return]
    B -->|No| C{isCC?}
    C -->|Yes| Z
    C -->|No| D{쿨타임 충족?}
    D -->|No| Z
    D -->|Yes| E{적 대상인데 타겟 없음?}
    E -->|Yes| Z
    E -->|No| F{컷신 영상?}
    F -->|있음| G[VideoManager.PlayVideo]
    G --> H[영상 종료 콜백]
    H --> I{_isDead? - 영상 중 사망 방어}
    I -->|Yes| Z
    I -->|No| J[ExecuteActiveSkill]
    F -->|없음| J

    J --> K{EActiveSkillBehavior?}
    K -->|DotField| L["UseSkill 1 + 지진마법 조건부"]
    K -->|Instant| M[UseSkill 1]
    L --> N[쿨타임 초기화]
    M --> N
    N --> O[PlayerRelics.TryShield]
```

</details>

검증은 사망 → CC → 쿨타임 → 타겟 순서로 수행되며, 하나라도 실패하면 즉시 return됩니다. 사망 체크를 가장 먼저 두는 이유는, 스킬 시전 중 사망 시 발동 안 되는 버그를 해결하면서 정한 원칙입니다. CC 상태인지, 쿨타임이 찼는지를 판단하는 것 자체가 살아있는 캐릭터에게만 의미 있는 검증이기 때문입니다.

실행부 진입 시에도 사망 체크를 한 번 더 수행합니다. 이는 스킬 컷신 영상이 재생되는 동안 캐릭터가 사망할 수 있기 때문에, 콜백 시점에서 다시 확인하는 방어 코드입니다.

| 직업 | EActiveSkillBehavior | 동작 |
|------|---------------------|------|
| 전사 | Instant | 공격력 × 배수 단일 타겟 데미지 (BASE_SKILL_WARRIOR) |
| 궁수 | Instant | 자기 공속 버프 + 기본공격 3타 전환 (ATK_SPEED_P → ArcherActiveCor) |
| 마법사 | DotField | 타겟 위치 기준 장판 생성 + 1초 간격 틱 데미지 (BASE_SKILL_WIZARD → DotFieldCor), 지진마법 유물 보유 시 추가 발동 |
| 힐러 | Instant | 살아있는 아군 전체 최대HP 비례 회복 + 사망 아군 즉시 부활 (MAX_HP_P → ImmediateRevive) |

실행 완료 후 쿨타임이 초기화되며, 보호막 유물 조건이 충족되면 `PlayerRelics.TryShield()`로 전체 아군에 무적 효과가 발동됩니다.

**스킬 게이지 충전**

스킬 게이지는 BaseCharacter의 `Update()`에서 `isBattle == true`이고 CC 상태가 아닐 때만 `_activeSkillCoolCount`가 누적됩니다. `isBattle` 플래그는 `PlayerManager.OnGameStateChanged()`에서 게임 상태에 따라 제어되며, Sort 상태에서는 false로 설정되어 게이지 충전이 중단됩니다.

### 6-4. 타겟 탐색 (FindTarget)

`EFindType` 열거형에 따라 탐색 방식이 분기됩니다.

| EFindType | 대상 | 용도 |
|:---|:---|:---|
| Nearest | 적 | 근접 — 가장 가까운 적 우선 (전사) |
| Farthest | 적 | 원거리 — 가장 먼 적 우선 (궁수, 마법사) |
| LowestHp | 아군 | 힐러 — HP 비율이 가장 낮은 아군 탐색 |

적 탐색 시에는 `Physics2D.OverlapCircle`로 `_chaseRange + GetRadius()` 범위의 대상을 검출하고, `CharacterMovement.CanReach()`로 NavMesh 경로 도달 가능 여부를 추가로 확인합니다.

힐러의 LowestHp 탐색은 `PlayerManager.Characters` 배열에서 살아있는 아군의 HP 비율을 비교하며, 풀피(`ratio >= 1.0f`)인 아군은 대상에서 제외합니다. 전원 풀피이면 null을 반환하여 Idle에 머뭅니다.

### 6-5. 범위 탐지 (RangeDetect)

범위 공격이나 장판 스킬에서는 몬스터 담당이 설계한 `BaseSkill.RangeDetect()`를 통해 대상을 탐지합니다. 스킬 데이터의 `SKILL_RANGE_TYPE`에 따라 탐지 형태가 결정됩니다.

| ERangeType | 탐지 방식 | 사용 예시 |
|:---|:---|:---|
| CIRCLE | 중심점 기준 원형 탐지 | 마법사 장판, 궁수 화살비 |
| BOX | 시전자 기준 4방향 박스 탐지 | 전사 범위 공격 |
| NONE | 시전자 위치 기준 원형 탐지 | 몬스터 ALL_TARGET |

---

## 7. 스탯 / 버프 시스템

### 7-1. 3-Sort 버프

Sort 페이즈에서 3-매치가 완성되면 SortManager가 `PlayerManager.ApplyBuff(int index, string objType, float bonus)`를 호출하여 해당 캐릭터에 버프를 적용합니다.

| objType | 적용 스탯 |
|---------|----------|
| OBJ_ATK | 공격력 |
| OBJ_DEF | 방어력 |
| OBJ_AS | 공격속도 |
| OBJ_HP | 최대 HP |

ApplyBuff 내부에서는 `_currentStats`, `_baseStats`, `_sortBuffStats` 세 곳에 동일한 bonus를 가산합니다. `_sortBuffStats`는 "Sort로 올라간 수치"만 별도로 기록하는 배열이며, 웨이브 종료 시 `ResetSortBuffs()`에서 이 기록분만 차감하여 Sort 버프만 정확히 제거합니다.

리셋 흐름은 `GameManager`의 상태가 Sort로 전환될 때 `OnGameStateChanged()`를 통해 자동으로 호출됩니다.

### 7-2. 레벨업 보상

레벨업 시 `PlayerManagerForEXP`에서 보상 선택 팝업을 띄우고, 플레이어가 선택하면 `OnSelectLevelUpReward()` → `ApplyLevelReward()` → `ApplySingleStat()` 순서로 호출됩니다.

`ApplySingleStat(string rewardType, float bonus)`는 전체 캐릭터를 순회하며 `_currentStats`와 `_baseStats` 양쪽에 동일하게 가산합니다. 레벨업 보상은 영구 적용이므로 Sort 리셋에 영향받지 않습니다.

<details>
<summary>레벨업 보상 타입 상세 (펼치기)</summary>

| rewardType | 적용 내용 |
|-----------|----------|
| ATK | 공격력 가산 |
| DEF | 방어력 가산 |
| ATK_SPEED | 공격속도 가산 |
| MAX_HP | 최대 HP 가산 |
| HP | 즉시 회복 (SetHeal) |
| MOVE_SPEED | 이동속도 가산 |
| CRITICAL_RATE | 치명타 확률 가산 |
| CRITICAL_DAMAGE | 치명타 데미지 가산 |

</details>

EXP 및 레벨업 판정 로직은 팀장이 작성한 `PlayerManagerForEXP.cs`에서 관리하며, 보상 데이터 조회와 선택 처리는 SortManager 담당이 작성한 레벨업 보상 시스템과 연동됩니다. 플레이어 시스템에서 담당하는 부분은 `ApplyLevelReward()`에서 `ApplySingleStat()`를 호출하여 실제 스탯에 반영하는 부분입니다.

### 7-3. 유물 효과 (ApplyRelicStats)

유물 효과는 `SpawnAllCharacters()` 내에서 전원 스폰 직후 1회 호출되는 `ApplyRelicStats()`에서 적용됩니다.

퍼센트 기반 보너스는 섹션 4-3에서 설명한 합연산 방식(퍼센트를 먼저 합산 후 기본값에 1회 곱셈)을 사용하며, 직업별 보너스와 공통(ALLY) 보너스를 합쳐서 계산합니다.

<details>
<summary>유물 효과 상세 (펼치기)</summary>

| 유물 효과 | 조건 | 동작 |
|----------|------|------|
| 기본 스탯 퍼센트 증가 | MAX_HP_P, ATK_P, DEF_P, ATK_SPEED_P, MOVE_SPEED_P | 해당 스탯에 퍼센트 합산 적용 |
| 모든 스탯 증가 | ALLY_UPGRADE_P | 전 스탯 퍼센트에 분배 합산 |
| 이동속도 고정값 | MOVE_SPEED | 고정값 직접 가산 |
| 연속공격 확률 | DOUBLE_ATK_RATE_P | PlayerStats._doubleAtkRate에 가산 (궁수) |
| 스킬범위 확대 | SKILL_UPGRADE_RANGE_P | skills[1].SKILL_RANGE_X 직접 증가 (마법사) |
| 치유 증폭기 | SKILL_UPGRADE | skills[1].SKILL_ABILLITY 직접 증가 (힐러) |
| 힐링팩터 | MAX_HP_RECOVERY_P > 0 | 1초마다 최대HP 비례 회복 코루틴 (전사) |
| 화살비 | SKILL_UPGRADE_DAMAGE_P > 0 + 궁수 | 일정 간격으로 범위 공격 코루틴 + skills[2]에 동적 추가 |
| 지진마법 | EARTHQUAKE_DAMAGE_P > 0 + 마법사 | skills[2]에 동적 추가, 액티브 스킬 사용 시 추가 발동 |
| 마법 활 | DOUBLE_ATK_RATE_P > 0 + 궁수 | 기본공격 시 확률적 추가 타격 (PlayerRelics.TryMagicBow) |
| 보호막 마법 | SHIELD_DURATION > 0 + 힐러 | 액티브 스킬 사용 시 전체 아군 무적 (PlayerRelics.TryShield) |

</details>

---

## 8. 부활 시스템

<details>
<summary>부활 시스템 흐름도 (펼치기)</summary>

```mermaid
flowchart TD
    A["HP ≤ 0"] --> B[CheckDeath]
    B --> C["_isDead = true"]
    C --> D[ChangeState - DiePlayerState]
    D --> E["SetActive(false)"]
    E --> F[PlayerManager.StartRevive]
    F --> G{GameOver?}
    G -->|Yes| H[return - 부활 차단]
    G -->|No| I[ReviveCoroutine 시작]
    I --> J[매 프레임 SetDeathCount UI 갱신]

    J --> K{도중에 힐러 액티브?}
    K -->|Yes| L[ImmediateRevive]
    L --> M{GameOver?}
    M -->|Yes| H
    M -->|No| N[기존 코루틴 중단]
    N --> O["SetActive(true) → SpawnState"]

    J --> P{도중에 GameOver?}
    P -->|Yes| Q[StopAllReviveCoroutines]

    J --> R{타이머 완료?}
    R -->|Yes| S["SetActive(true) → SpawnState"]
    S --> T["DiePlayerState.Exit → Revive()"]
```

</details>

### 8-1. 타이머 기반 부활

캐릭터가 사망하면 DiePlayerState에서 `PlayerManager.StartRevive()`를 호출하여 부활 타이머가 시작됩니다. 부활 시간은 `STATIC_VALUE_TABLE`의 `REVAIVAL_TIME` 값으로, `LoadStaticValues()`에서 1회 로드됩니다.

부활 코루틴은 매 프레임 슬롯 UI의 `SetDeathCount()`를 갱신하여 남은 부활 시간을 표시합니다. 타이머가 완료되면 `SetActive(true)` → `ChangeState(SpawnState)` → DiePlayerState `Exit()`에서 `Revive()`가 호출되어 HP 복구, 사망 플래그 해제, 탐색 타입 리셋이 이루어집니다.

### 8-2. 즉시 부활

힐러 액티브 스킬(MAX_HP_P)이 사망한 아군을 감지하면 `PlayerManager.ImmediateRevive()`를 호출합니다. 진행 중인 부활 코루틴을 중단하고 즉시 `SetActive(true)` → SpawnState 전이로 부활을 실행합니다.

### 8-3. GameOver 시 부활 차단

`OnGameStateChanged()`에서 GameOver 상태가 감지되면 `StopAllReviveCoroutines()`로 진행 중인 모든 부활 코루틴을 중단합니다. 이후 `StartRevive()`와 `ImmediateRevive()` 내부에서도 GameOver 가드가 동작하여 새로운 부활 시도를 차단합니다.

---

## 9. 외부 시스템 연동

플레이어 시스템은 단독으로 동작하지 않으며, 다른 팀원이 담당한 시스템들과 Service Locator 패턴을 통해 연동됩니다.

```mermaid
graph LR
    GM[GameManager] -->|상태 변화| PM[PlayerManager]
    SM[SortManager] -->|Sort 완료| PM
    PM -->|버프 리셋 / 전투 전환| BC[BaseCharacter]
    PM -->|ApplyBuff| BC

    PM -->|데이터 조회| DM[DataManager]
    PM -->|유물 조회| RM[RelicManager]
    PM -->|UI 생성| UM[UIManager]
    PM -->|Sort 동기화| SM

    BC -->|컷신 재생| VM[VideoManager]
    BC -->|SFX 재생| SndM[SoundManager]
    BC -->|이펙트| EM[EffectManager]
```

| 목적 | 연동 대상 | 설명 |
|------|----------|------|
| 게임 흐름 | GameManager | Sort / GameOver 상태 구독을 통한 버프 리셋, 전투 상태 전환, 부활 중단 |
| 전투 버프 | SortManager | Sort 완료 시 캐릭터별 버프 적용, 스폰 완료 후 Sort UI 슬롯 동기화 |
| 데이터 | DataManager, RelicManager | 캐릭터 스탯, 스킬, 부활 시간, 유물 보너스 수치 조회 |
| 연출 | VideoManager, SoundManager, EffectManager | 액티브 스킬 컷신 재생, 기본공격 SFX, 스킬 이펙트 생성 |
| UI | UIManager | 캐릭터 슬롯 생성, HP바·스킬 게이지·사망 표시 바인딩 |

---

## 10. 해결한 주요 버그

### 10-1. HP바 오버플로우

Sort 버프나 레벨업으로 `_maxHp`가 증가할 때, 스탯 구조체 안의 값은 갱신되지만 UI가 참조하는 `CurrentHp.MaxValue`는 초기값에 머물러 있어 HP바가 100%를 초과하여 표시되는 현상이 발생했습니다. 힐러의 경우 308%까지 넘어가는 것을 확인했습니다.

스탯 구조체 교체와 `CurrentHp.MaxValue` 갱신을 하나의 메서드(`UpdateStats`)에서 처리하도록 하고, 모든 스탯 변경 경로에서 이 메서드를 호출하도록 통합하여 해결했습니다.

### 10-2. 최대 HP 증가 시 현재 HP 미동기화

Sort 버프나 레벨업으로 최대 HP가 증가했을 때, 최대치만 올라가고 현재 HP는 그대로 유지되어 캐릭터가 피격당한 것처럼 보이는 문제가 있었습니다. 힐러가 불필요한 회복을 반복하는 부작용도 발생했습니다.

`UpdateStats` 내부에서 이전 최대 HP와 새 최대 HP의 차이(`hpDelta`)를 계산하여, 증가분만큼 현재 HP도 함께 회복하는 패턴을 추가했습니다. 사망 상태인 캐릭터는 스탯만 갱신하고 HP 회복은 부활 시점에서 처리하도록 `_isDead` 가드를 적용했습니다.

### 10-3. SO → 데이터 테이블 전환 시 이중 참조

데모 단계에서 BaseController의 `_stats`와 BaseCharacter의 `_currentStats`가 공존하여, 참조하는 위치에 따라 인스펙터 값 또는 SO 값이 읽히는 문제가 있었습니다.

CBT 전환 과정에서 중복 변수를 제거하고 단일 경로로 통합하여 해결했습니다.

### 10-4. 몬스터 디버프 해제 시 스탯 소실

보스 스킬 디버프 해제 시 스탯을 통째로 복원하는 방식을 사용하고 있었는데, 디버프 중 레벨업이나 Sort 버프로 변경된 수치가 해제 시점에 함께 사라지는 버그가 발생했습니다.

원본 복원 방식 대신 `_currentStats`와 `_baseStats`를 분리하고, 변화량을 기록하여 차감하는 델타 기반 구조로 재설계하여 해결했습니다.

### 10-5. Sort 버프 초기화 누락

Sort 버프가 웨이브 종료 후에도 리셋되지 않아, 다음 웨이브에서 이전 버프가 누적되는 문제가 있었습니다.

`_sortBuffStats[]` 배열에 Sort로 추가된 수치를 기록하고, 웨이브 종료 시 기록분만 차감하여 리셋하는 `ResetSortBuffs()` 메서드를 구현했습니다. `GameManager`의 상태 변화를 `OnGameStateChanged()`로 구독하여, Sort 상태 진입 시 자동으로 호출되도록 연결했습니다.

### 10-6. `skills[0]` 초기화 순서

스킬 리스트의 인덱스 순서가 보장되지 않아, 기본공격이 `skills[0]`이 아닌 위치에 들어가면서 공격이 발동되지 않는 문제가 발생했습니다.

`Init` 내부에서 기본공격을 `[0]`, 액티브 스킬을 `[1]`로 인덱스 순서를 명시적으로 지정하여 해결했습니다.

### 10-7. 스킬 초기화 순서 문제로 아군 공격

`skills` 인덱스 순서가 잘못된 상태에서, 기본공격의 `SKILL_AT`(타겟 타입)이 의도와 다른 값으로 읽혀 플레이어가 아군을 적으로 탐지하여 공격하는 현상이 발생했습니다. 궁수가 액티브 스킬을 사용하면 본인이 사망하는 증상으로 나타났습니다.

10-6의 스킬 인덱스 순서 수정과 함께, 프리팹 레이어 설정을 점검하여 탐지 필터가 정상 동작하도록 해결했습니다.

### 10-8. 힐러 타겟 재탐색 미수행

힐러가 한 번 잡은 회복 대상만 계속 치유하고, 더 체력이 낮은 다른 아군으로 타겟을 전환하지 않는 문제가 있었습니다. 전원 풀피 상태에서도 기존 타겟에게 회복을 반복하는 증상이 함께 나타났습니다.

`AttackPlayerState`에서 `EFindType.LowestHp`인 경우 매 공격 후 `FindTarget()`을 다시 호출하여 가장 HP 비율이 낮은 아군으로 타겟을 갱신하도록 했습니다. 전원 풀피이면 `null`이 반환되어 `Idle` 상태로 복귀하도록 처리했습니다.

### 10-9. 부활 스택 오버플로우

`DiePlayerState.Exit() → Revive() → ChangeState() → Exit()` 순환 호출로 스택 오버플로우가 발생했습니다.

`Revive()` 내부에서 상태 전이를 제거하고, 부활 코루틴 완료 시 `PlayerManager`에서 `ChangeState(SpawnState)`를 호출하는 구조로 분리하여 해결했습니다.

### 10-10. 스킬 시전 중 사망 시 스킬 미발동

스킬 컷신 영상이 재생되는 동안 캐릭터가 사망하면, `ExecuteActiveSkill()` 콜백이 사망 상태에서 실행되어 스킬이 정상 작동하지 않는 문제가 있었습니다.

`TryUseActiveSkill()` 첫 줄에 사망 체크를 추가하고(CC/쿨타임/타겟보다 우선), `ExecuteActiveSkill()` 진입부에도 동일한 체크를 추가하여 해결했습니다.

### 10-11. 튜토리얼 Sort 후 스탯 적용 에러

튜토리얼에서는 캐릭터 2명만 스폰되어 `_characters[]` 배열에 `null` 인덱스가 존재합니다. Sort 완료 시 `null` 캐릭터에 접근하면서 에러가 발생했습니다.

`ApplyBuff()`에 index 범위 체크 및 `null` 가드를 추가하고, 캐릭터 배열을 순회하는 모든 메서드(`ResetSortBuffs`, `SetCharacterBattleState`, `ApplyRelicStats`)에도 `null` 가드를 일괄 적용하여 해결했습니다. 또한 튜토리얼 분기에서 누락되어 있던 후처리(유물 적용, Sort UI 동기화, `GameManager` 상태 구독)를 추가했습니다.
