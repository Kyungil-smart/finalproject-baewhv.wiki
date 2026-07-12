# 아군NPC 기술문서

> 프로젝트: Atra's Order: Sort Heroes  
> 담당: 플레이어 캐릭터 시스템  
> 작성자: 원탁  
> 환경: Unity 6 / C# / Android (1080×2400)

---

## 시스템 개요

이 게임의 전투는 화면 하단에 배치된 4명의 아군 캐릭터(전사, 궁수, 마법사, 힐러)가 상단에서 내려오는 몬스터를 자동으로 상대하는 구조다.

플레이어 캐릭터 시스템에서 처리하는 범위는 다음과 같다.

- Addressables를 이용한 프리팹 로드 및 4명의 캐릭터 인스턴스 생성
- 데이터 테이블 기반 스탯 초기화 — 직업 분기는 클래스 상속 없이 데이터로만 결정
- 상태 머신(Spawn → Idle → Chase → Attack → Die)을 통한 자동 전투 AI
- 기본공격, 액티브 스킬 발동 및 쿨타임 관리
- 3-Sort 버프, 레벨업 보상, 유물 스탯의 실시간 반영
- 사망 후 자동 부활 처리 및 UI 연동
- GameState 변화에 따른 전투/소트/게임오버 전환 대응

---

## 클래스 구조

<details>
<summary>클래스 계층도 보기</summary>

```
[BaseManager<T>]
  └─ PlayerManager (partial)      ← 캐릭터 생성, 버프, 부활, 유물 적용

[BaseController]                  ← NPC 공통 부모 (HP, 피격, 힐, 감지)
  └─ BaseCharacter                ← 플레이어 캐릭터 본체

[PlayerStateMachine]
  └─ PlayerBaseState (abstract)
      ├─ SpawnPlayerState
      ├─ IdlePlayerState
      ├─ ChasePlayerState
      ├─ AttackPlayerState
      └─ DiePlayerState

[BaseSkill]                       ← 스킬 실행 엔진
  └─ BaseEffect (abstract)
      ├─ ATTACK_BASE              ← 기본 공격력 기반 데미지
      ├─ HP                       ← 힐/데미지 (사제 힐 포함)
      ├─ BASE_SKILL_WARRIOR       ← 전사 액티브 (공격력 배수)
      ├─ BASE_SKILL_WIZARD        ← 마법사 장판 스킬
      ├─ ATK_SPEED_P              ← 공격속도 버프/디버프
      └─ MAX_HP_P                 ← 최대체력 비례 회복 + 즉시 부활

[PlayerRelics]                    ← 유물 개별 발동 (마법활, 보호막)
[CharacterStats]                  ← 스탯 구조체 (struct)
[PlayerStats]                     ← 직업별 프리팹 설정 (첫전투 탐색, 액티브 방식 등)
```

</details>

### 스크립트 작성 구분

| 스크립트 | 작성자 | 비고 |
|:---|:---|:---|
| BaseCharacter, PlayerManager | 원탁 | 플레이어 시스템 핵심 |
| PlayerBaseState + 5개 State | 원탁 | 상태 머신 |
| PlayerRelics | 원탁 | 유물 발동 로직 |
| PlayerStateMachine, PlayerStats | 원탁 | |
| CharacterStats | 원탁 | 스탯 struct |
| Effect 클래스 6개 | 원탁 | BaseEffect 상속, 스킬 로직 구현 |
| BaseController — SetDamage, SetHeal | 원탁이 작성 | 이후 유훈님이 몬스터용 로직 추가 |
| BaseController — 나머지 | 유훈님/팀장 | 공용 NPC 부모 |
| BaseSkill, Skill | 유훈님 | 스킬 실행 엔진 기초 틀 |
| CharacterMovement | 유훈님 | NavMeshAgent 이동 |

---

## 초기화 흐름

게임이 시작되면 ReadyState에서 PlayerManager가 Awake되고, 아래 순서대로 캐릭터가 전투에 투입된다.

<details>
<summary>초기화 시퀀스 보기</summary>

```
PlayerManager.Awake()
  ├─ Service Locator 등록 (BaseManager<T>)
  ├─ isAllSpawn = false
  └─ LoadCharcterPrefab()
         │
         ▼  Addressables.LoadAssetAsync (비동기)
         │
    SpawnAllCharacters()
         │
         ├─ DataManager.CharacterTable에서 4명분 데이터 로드
         ├─ 배열 초기화 (_characters, _coroutines, _sortBuffStats, _slot 등)
         ├─ LoadStaticValues() → STATIC_VALUE_TABLE에서 부활시간 파싱
         │
         └─ for (i = 0 ~ 3)
                ├─ 스킬컷신 비디오 로드 (SKILL_CUTSCENE 주소가 있을 경우)
                ├─ Instantiate(프리팹, spawnPoints[i])
                ├─ homePosition, spawnPosition 세팅
                ├─ BaseCharacter.Init(CharacterRawData, PlayerStats)
                │      ├─ CHARACTER_ID 기반 애니메이터 오버라이드 로드
                │      ├─ CHARACTER_ID 기반 공격 SFX 매핑
                │      ├─ 스킬컷신 주소 저장
                │      ├─ CharacterStats 구조체 생성 (테이블 원본값)
                │      ├─ SkillTable에서 ATK_ID → skills[0] (기본공격)
                │      ├─ SkillTable에서 SKILL_ID → skills[1] (액티브)
                │      ├─ 첫전투 플래그, 초기 FindType, 연속공격확률 세팅
                │      ├─ CurrentHp, Agent.speed 동기화
                │      └─ StateMachine → SpawnPlayerState 진입
                │
                └─ UIManager에 슬롯 등록 (AddCharacter)
         │
         ├─ ApplyRelicStats() → 유물 스탯 일괄 적용
         │
         ├─ for (i = 0 ~ 3) UI 바인딩
         │      ├─ BindHpUI()    → 슬롯 HP바 + 캐릭터 머리 위 HP바
         │      ├─ BindSkillUI() → 스킬 게이지
         │      └─ BindDeathUI() → 사망/부활 표시
         │
         ├─ SortManager.AutoSetupUISlots()
         └─ GameManager.CurrentState.AddListener(OnGameStateChanged)
```

</details>

ApplyRelicStats()가 UI 바인딩보다 먼저 호출되는데, 유물로 인한 스탯 변동이 HP바 최대값에 반영되어야 하기 때문이다.

### SpawnState → ReadyState 완료 조건

각 캐릭터가 SpawnPlayerState에서 homePosition에 도달하면 IdlePlayerState로 전이되고, IsSpawning = false가 된다. IsAllSpawnPlayer()가 4명 전원의 스폰 완료를 확인하면 isAllSpawn.Value = true로 세팅되고, ReadyState에서 이를 감지해 GameState.Sort로 전환한다.

---

## 상태 머신

### 전이 흐름도

<details>
<summary>상태 전이도 보기</summary>

```
Spawn ──(홈 도착)──▶ Idle ──(타겟 발견)──▶ Chase
                       ▲                    │
                       │              (사거리 진입)
                       │                    ▼
                       ├──(타겟 소실)──── Attack
                       │                    │
                       │    ┌────(HP ≤ 0)───┘
                       │    ▼
                       │   Die ──(부활 완료)──▶ Spawn
                       │
                       └──(추적범위 이탈)
```

</details>

### 상태별 동작

**SpawnPlayerState**

Enter에서 IsSpawning = true, 장애물 회피를 끄고 NavMesh를 활성화한 뒤 homePosition으로 이동시킨다. Update에서 홈과의 거리가 0.1f 이하가 되면 Idle로 전이한다. Exit에서는 IsSpawning = false로 바꾸고, 장애물 회피를 복원하고, transform.position을 homePosition으로 보정한 뒤, IsAllSpawnPlayer()를 호출해서 전원 스폰 완료 여부를 체크한다.

**IdlePlayerState**

Update에서는 현재 타겟이 없고 홈과 0.2f 이상 떨어져 있으면 홈으로 복귀시킨다. FixedUpdate에서 FindTarget()으로 타겟을 탐색하고, 타겟이 발견되면 사거리 안이면 Attack, 아니면 Chase로 전이한다. 힐러(LowestHp)의 경우 아군이 풀피면 타겟이 null이라 Idle에 머문다.

**ChasePlayerState**

Enter에서 NavMesh를 활성화하고 타겟 위치로 이동을 시작한다. Update에서 타겟이 사라지면 Idle로 복귀하고, 추적범위(_chaseRange)를 벗어나면 역시 Idle로 돌아간다. 사거리에 도달하면 Attack으로 전이한다. 매 프레임 FaceTarget()을 호출해서 스프라이트 방향을 맞춘다.

**AttackPlayerState**

Enter에서 AttackTimer = 0으로 초기화한다. Update에서 타겟이 죽었거나 null이면 Idle로 돌아가고, 사거리를 벗어나면 Chase로 보낸다. AttackTimer가 SkillCoolTime을 넘으면 공격 애니메이션 트리거 → UseSkill() → 공격 SFX 재생 → CompleteFirstCombat() 순서로 실행한다. 힐러는 매 공격 후 FindTarget()으로 타겟을 재탐색해서 HP 비율이 가장 낮은 아군을 다시 찾는다.

**DiePlayerState**

Enter에서 NavMesh를 정지시키고 SetActive(false) 처리 후 PlayerManager.StartRevive()를 호출한다. Exit에서 Revive()가 호출되어 HP 복구, _isDead = false, 첫전투 플래그 리셋이 이루어진다.

### CC(행동불가) 처리

isCC가 true인 동안 Idle, Chase, Attack 상태의 Update/FixedUpdate는 즉시 return한다. CC는 몬스터 스킬의 SetCcCor() 코루틴에서 설정되고 지속시간 후 해제된다.

---

## 스킬 시스템

### 스킬 데이터 구조

<details>
<summary>스킬 슬롯 구조 보기</summary>

```
BaseSkill.skills (List<Skill>)
  ├─ [0] 기본공격  ← CHARACTER_TABLE.ATK_ID로 SkillTable 조회
  ├─ [1] 액티브    ← CHARACTER_TABLE.SKILL_ID로 SkillTable 조회
  └─ [2] 유물 스킬 ← ApplyRelicStats()에서 동적 추가 (화살비 6508, 지진마법 6509)
```

</details>

### 기본공격

AttackPlayerState.Update()에서 AttackTimer가 SkillCoolTime을 초과하면 UseSkill(0)이 호출된다. SkillCoolTime은 SKILL_TABLE.SKILL_TIME이 0보다 크면 그 값을, 아니면 _attackSpeed를 사용한다.

실제 데미지 계산은 ATTACK_BASE Effect에서 처리한다.

<details>
<summary>ATTACK_BASE.cs — 기본공격 데미지 코드</summary>

```csharp
public override void ApplyEffect(BaseController user, ITargetable target, Skill skill)
{
    // 방어 무시 유물이 적용된 경우
    if (BaseSkill.isIgnoreDef)
    {
        target.GetTargetObject.TryGetComponent(out BaseController targetObject);
        if (targetObject == null) return;
        var stat = targetObject.CurrentStats;
        // 방어력을 데미지에 다시 더해서 SetDamage의 방어 계산을 상쇄시킴
        target.SetDamage((int)(user.CurrentStats._attackPower * skill.SKILL_AB_01) + stat._defense, skill);
    }
    else
    {
        // 궁수 연속공격: attackHitCount가 3이면 3번 타격
        for (int i = 0; i < BaseSkill.attackHitCount; i++)
        {
            target.SetDamage((int)(user.CurrentStats._attackPower * skill.SKILL_AB_01), skill);
        }
    }
}
```

</details>

### 피격 처리 (SetDamage)

BaseController.SetDamage()에서 무적 체크 → 일반공격 면역 체크 → 방어력 감산 → 데미지 감소율 적용을 순서대로 처리한다.

<details>
<summary>SetDamage 코드</summary>

```csharp
public void SetDamage(int damage, Skill skill)
{
    if (isInvincible) return;
    if (BaseSkill.isNormalImmunity && (skill.SKILL_ID == "6500" || skill.SKILL_ID == "6502")) return;

    int def = Mathf.Max(damage - _currentStats._defense, 0);

    if (BaseSkill.isReduction && BaseSkill.skills.Count > 1)
    {
        def -= (int)(def * (BaseSkill.skills[1].SKILL_AB_01 / 100f));
    }

    CurrentHp.Value -= def;
    HitFlash();
    if (CurrentHp.Value < 0) CurrentHp.Value = 0;
}
```

</details>

### 액티브 스킬

액티브 스킬은 BaseCharacter.Update()에서 isBattle == true이고 isCC가 아닐 때만 _activeSkillCoolCount가 누적된다. UI 터치 시 TryUseActiveSkill()이 호출되고, 쿨타임/CC/타겟 검증을 거친 뒤 실행된다.

<details>
<summary>TryUseActiveSkill 코드</summary>

```csharp
public void TryUseActiveSkill()
{
    if (this.isCC) return;
    if (_activeSkillCoolCount < ActiveSkillCoolTime) return;
    if (BaseSkill.skills[1].SKILL_AT == ETargetType.ENEMY && GetCurrentTarget == null) return;

    // 스킬 컷신 영상이 있으면 영상 재생 후 실행, 없으면 바로 실행
    VideoClip clip = Service.Get<ResourcesManager>()?.GetVideo(_skillCutsceneAddress);
    if (clip != null) Service.Get<VideoManager>()?.PlayVideo(clip, () => { ExecuteActiveSkill(); });
    else ExecuteActiveSkill();
}
```

</details>

ExecuteActiveSkill()에서는 EActiveSkillBehavior에 따라 분기한다. DotField(마법사)이면 장판 스킬 실행 후 지진마법 유물이 있는지 체크하고, Instant(나머지)이면 바로 스킬을 사용한다. 실행 후 쿨타임을 0으로 초기화하고, PlayerRelics.TryShield()로 보호막 유물 발동도 체크한다.

### 타겟 탐색 (FindTarget)

EFindType에 따라 탐색 방식이 달라진다.

| EFindType | 대상 | 용도 |
|:---|:---|:---|
| Nearest | 적 | 기본 (궁수, 마법사, 전사 첫전투 이후) |
| Farthest | 적 | 전사 첫전투 전용 — 가장 먼 적부터 공격 |
| LowestHp | 아군 | 힐러 — HP 비율이 가장 낮은 아군 탐색 |

전사의 경우 _isFirstCombat = true인 동안 프리팹에 설정된 _initFindType(Farthest)으로 동작하다가, 첫 공격 후 CompleteFirstCombat()에서 Nearest로 전환된다.

힐러의 LowestHp 탐색은 PlayerManager.Characters 배열에서 살아있는 아군의 HP 비율을 비교하고, 풀피(ratio >= 1.0f)인 아군은 대상에서 제외한다. 전원 풀피면 null을 반환해서 Idle에 머문다.

---

## 스탯 시스템

### CharacterStats 구조

CharacterStats는 struct로 선언했다. struct이기 때문에 값을 수정할 때 반드시 지역변수에 복사한 뒤 수정하고 다시 할당해야 한다.

<details>
<summary>struct 복사 패턴 예시</summary>

```csharp
// 올바른 패턴
var stats = character.CurrentStats;  // 복사
stats._attackPower += 10;            // 수정
character.UpdateStats(stats, baseStats); // 재할당

// 잘못된 패턴 — struct라서 원본이 바뀌지 않는다
character.CurrentStats._attackPower += 10;
```

</details>

### UpdateStats — 스탯 변경 단일 진입점

모든 스탯 변경은 BaseCharacter.UpdateStats()를 거친다.

<details>
<summary>UpdateStats 코드</summary>

```csharp
public void UpdateStats(CharacterStats currentStats, CharacterStats baseStats)
{
    int previousMaxHp = _currentStats._maxHp;
    _currentStats = currentStats;
    _baseStats = baseStats;

    CurrentHp.MaxValue = _currentStats._maxHp;

    int hpDelta = _currentStats._maxHp - previousMaxHp;
    if (hpDelta > 0 && !_isDead)
    {
        CurrentHp.Value += hpDelta;
    }

    if (CurrentHp.Value > _currentStats._maxHp)
    {
        CurrentHp.Value = _currentStats._maxHp;
    }
}
```

</details>

이 메서드를 단일 진입점으로 쓰는 이유는, HP 최대값이 바뀔 때 현재 HP 동기화와 클램프 처리를 빠뜨리지 않기 위해서다. ApplyBuff(), ApplySingleStat(), ApplyRelicStats() 전부 이 메서드를 통해 스탯을 반영한다.

### 스탯 적용 순서

<details>
<summary>스탯 적용 계층 보기</summary>

```
데이터 테이블 원본 (Init에서 세팅)
      ↓
유물 효과 적용 (ApplyRelicStats — 퍼센트 합산 후 1회 적용)
      ↓
레벨업 보상 적용 (ApplySingleStat — 고정값 가산)
      ↓
3-Sort 버프 적용 (ApplyBuff — 델타 기록, 웨이브 종료 시 차감)
      ↓
최종 전투 스탯
```

</details>

### 3-Sort 버프 — 델타 패턴

Sort에서 버프가 적용될 때 _sortBuffStats[index]에 올린 수치를 기록해둔다. 웨이브가 끝나면 ResetSortBuffs()에서 기록된 만큼 정확히 차감한다.

<details>
<summary>ApplyBuff / ResetSortBuffs 코드</summary>

```csharp
// ApplyBuff — 적용 시
stats._attackPower += (int)bonus;
baseStats._attackPower += (int)bonus;
sortBuff._attackPower += (int)bonus;  // 얼마 올렸는지 기록
_characters[index].UpdateStats(stats, baseStats);
_sortBuffStats[index] = sortBuff;

// ResetSortBuffs — 해제 시
stats._attackPower -= _sortBuffStats[i]._attackPower;  // 기록한 만큼만 빼기
```

</details>

원본 백업 후 복원하는 방식을 쓰지 않은 이유가 있다. Sort 버프가 걸려있는 도중에 레벨업 보상이 들어올 수 있는데, 백업 방식으로 복원하면 레벨업으로 올라간 수치까지 같이 롤백되기 때문이다.

### 유물 퍼센트 적용

ApplyRelicStats()에서 퍼센트 보너스는 전부 합산한 뒤 기본값에 1회만 곱한다.

<details>
<summary>퍼센트 합산 적용 코드</summary>

```csharp
stats._maxHp += Mathf.CeilToInt(stats._maxHp * hpPercent / 100f);
stats._attackPower += Mathf.CeilToInt(stats._attackPower * atkPercent / 100f);
```

</details>

퍼센트를 하나씩 순차 적용하면 복리 효과가 생긴다. 5% + 3%를 순차 적용하면 실제로는 8.15%인데, 합산 후 1회 적용하면 정확히 8%다.

---

## 부활 시스템

### 사망 → 부활 전체 흐름

<details>
<summary>부활 흐름도 보기</summary>

```
HP ≤ 0 → CheckDeath() 콜백
  ├─ _isDead = true
  ├─ IsAlived.Value = false (UI에 사망 알림)
  └─ StateMachine → DiePlayerState
         │
         Enter():
         ├─ NavMesh 정지
         ├─ SetActive(false)
         └─ PlayerManager.StartRevive() 호출
                │
                ▼
         ReviveCoroutine (PlayerManager 위에서 실행)
         ├─ _revaivalTime초 카운트다운
         ├─ 매 프레임 UI 부활 카운트 갱신
         │
         ▼ (카운트 종료)
         ├─ SetActive(true)
         └─ StateMachine → SpawnPlayerState
                │
                Exit() → Revive() 호출
                ├─ _isDead = false
                ├─ Agent.Warp(spawnPosition)
                ├─ CurrentHp = MaxHp
                ├─ 첫전투 플래그/FindType 리셋
                └─ IsAlived.Value = true (UI 복구)
```

</details>

부활 시간은 LoadStaticValues()에서 STATIC_VALUE_TABLE의 REVAIVAL_TIME 항목을 파싱해서 가져온다. 하드코딩이 아니라 테이블에서 읽어오기 때문에 기획에서 값을 바꾸면 코드 수정 없이 반영된다.

### 즉시 부활 (힐러 액티브)

MAX_HP_P Effect에서 아군 중 _isDead인 캐릭터가 발견되면 PlayerManager.ImmediateRevive()를 호출한다. 진행 중인 부활 코루틴이 있으면 중단하고 즉시 SpawnState로 전환한다.

<details>
<summary>MAX_HP_P.cs — 힐 + 즉시부활 코드</summary>

```csharp
foreach (BaseCharacter chr in characters)
{
    if (!chr._isDead)
        chr.SetHeal((int)(chr.CurrentStats._maxHp * skill.SKILL_AB_01 / 100));
    else
        Service.Get<PlayerManager>()?.ImmediateRevive(chr);
}
```

</details>

### GameOver 시 부활 차단

OnGameStateChanged(GameState.GameOver)에서 StopAllReviveCoroutines()로 모든 부활 코루틴을 중단한다. StartRevive()와 ImmediateRevive() 진입부에도 GameOver 가드가 있어서 이후 부활 요청은 무시된다.

---

## 유물 시스템

### 적용 구조

유물 스탯 적용은 PlayerManager.ApplyRelicStats()에서 캐릭터 생성 직후 1회 실행된다. 캐릭터별로 아래 순서를 따른다.

1. PlayerRelics.Init(jobType) — 보호막 지속시간 등 유물 데이터 초기화
2. effectType별로 RelicManager.GetTotalRelicBonus()를 호출해서 직업 보너스 + 전체 아군(ALLY) 보너스 합산
3. 퍼센트 스탯은 합산 후 1회 적용, 고정값(MOVE_SPEED)은 직접 가산
4. 특수 효과 분기 처리
5. UpdateStats() 호출
6. 힐링팩터(전사), 화살비(궁수), 지진마법(마법사) 코루틴/스킬 추가

### 특수 유물 효과

| effectType | 직업 | 처리 |
|:---|:---|:---|
| DOUBLE_ATK_RATE_P | 궁수 | PlayerStats._doubleAtkRate에 확률 가산 |
| SKILL_UPGRADE_RANGE_P | 마법사 | skills[1]의 SKILL_RANGE_X 퍼센트 증가 |
| SKILL_UPGRADE | 힐러 | skills[1]의 SKILL_ABILLITY 퍼센트 증가 |
| ALLY_UPGRADE_P | 전체 | 모든 퍼센트 스탯에 동시 가산 |
| MAX_HP_RECOVERY_P | 전사 | HealingFactor 코루틴 — 1초마다 최대HP 비례 회복 |
| SKILL_UPGRADE_DAMAGE_P | 궁수 | RainOfArrows 코루틴 — SKILL_CD 간격으로 화살비 발동 |
| EARTHQUAKE_DAMAGE_P | 마법사 | 지진마법 스킬(6509) 추가, 액티브 발동 시 연계 |

### 마법활 (PlayerRelics.TryMagicBow)

궁수의 기본공격 시 _doubleAtkRate 확률로 추가 타격이 발생한다. BaseSkill.UseSkill() 내부에서 SINGLE_TARGET이면서 ENEMY 타겟일 때 호출된다.

### 보호막 (PlayerRelics.TryShield)

액티브 스킬 사용 시 보호막 유물이 있으면 살아있는 모든 아군에게 _shieldDuration초간 isInvincible = true를 적용한다.

---

## 외부 시스템 연동

### 데이터 테이블 참조

| 테이블 | 용도 | 접근 시점 |
|:---|:---|:---|
| CharacterTable | 4명 캐릭터 기본 스탯 | SpawnAllCharacters() |
| SkillTable | 기본공격, 액티브, 유물 스킬 데이터 | Init(), ApplyRelicStats() |
| StaticValueTable | 부활 시간 등 상수 | LoadStaticValues() |

### GameState별 처리

<details>
<summary>OnGameStateChanged 코드</summary>

```csharp
private void OnGameStateChanged(GameState state)
{
    if (state == GameState.Sort) ResetSortBuffs();
    if (state == GameState.GameOver) StopAllReviveCoroutines();
    SetCharacterBattleState(state != GameState.Sort);
}
```

</details>

Sort 진입 시 이전 웨이브 버프를 제거하고, GameOver 시 부활을 중단하고, Sort가 아닌 상태에서만 스킬 게이지가 충전되도록 처리한다.

### 외부에서 호출되는 메서드

| 메서드 | 호출 주체 | 용도 |
|:---|:---|:---|
| ApplyBuff() | SortManager | 3-Sort 매칭 시 캐릭터별 버프 |
| ApplyLevelReward() | LevelManager | 레벨업 보상 전체 적용 |
| Characters[] | BaseMonster | 몬스터가 공격 대상 참조 |
| StartRevive() | DiePlayerState | 사망 시 부활 시작 |
| ImmediateRevive() | MAX_HP_P Effect | 힐러 즉시 부활 |

---

## 히트 이펙트

### 히트 플리커

BaseCharacter에서 CurrentHp에 리스너를 등록해두고, HP가 이전값보다 감소하면 PlayHitFlicker()가 호출된다. DOTween Sequence로 스프라이트 렌더러를 껐다 켰다 반복하는 방식이다.

<details>
<summary>PlayHitFlicker 코드</summary>

```csharp
private void PlayHitFlicker()
{
    StopHitFlicker();
    _hitFlickerSeq = DOTween.Sequence();
    _hitFlickerSeq.AppendCallback(() => _characterRenderer.enabled = false);
    _hitFlickerSeq.AppendInterval(_flickerInterval);   // 0.05초
    _hitFlickerSeq.AppendCallback(() => _characterRenderer.enabled = true);
    _hitFlickerSeq.AppendInterval(_flickerInterval);
    _hitFlickerSeq.SetLoops(_flickerCycleCount);       // 3회
    _hitFlickerSeq.OnComplete(() => _characterRenderer.enabled = true);
}
```

</details>

OnDisable()에서 StopHitFlicker()를 호출해서 사망 시 렌더러가 꺼진 상태로 남는 것을 방지한다.

### 히트 플래시

BaseController.HitFlash()는 DOTween으로 스프라이트 색상을 빨간색으로 깜빡이는 효과다. SetDamage() 내부에서 호출된다.

---

## 설계 시 고려한 것들

**데이터 주도 설계** — 전사/궁수/마법사/힐러의 행동 차이는 전부 데이터 테이블과 프리팹의 PlayerStats에서 결정된다. BaseCharacter를 상속받는 직업별 하위 클래스는 없다. 새 직업을 추가할 때 코드를 수정할 필요가 없다.

**struct 복사 패턴** — CharacterStats가 struct이기 때문에 프로퍼티 접근으로는 원본이 수정되지 않는다. 팀 내에서 이걸 모르고 직접 수정하려다 원본이 안 바뀌는 상황이 있었고, 모든 스탯 변경을 UpdateStats()로 통일하게 된 이유 중 하나다.

**델타 기반 버프** — Sort 버프를 백업/복원이 아닌 델타 기록/차감으로 구현했다. 버프가 걸려있는 도중 레벨업 보상이 들어오는 상황을 고려한 결과다.

**부활 코루틴은 PlayerManager에서 실행** — 캐릭터가 사망하면 SetActive(false)가 호출되면서 해당 GameObject 위의 모든 코루틴이 중단된다. 부활 카운트다운은 캐릭터가 비활성화된 상태에서도 돌아가야 하기 때문에 PlayerManager 위에서 실행한다.

**유물 퍼센트 가산 적용** — 복수의 퍼센트 유물을 순차 곱하면 복리 효과가 생기는데, 기획 의도는 단순 합산이었다. 합산 후 1회 적용하는 방식으로 맞췄다.

**Addressables 핸들 해제** — PlayerManager.OnDestroy()에서 Addressables 핸들을 Release한다. 스테이지 재진입 시 캐시된 프리팹이 동기 콜백을 발생시키는 문제가 있었는데, 핸들을 해제하면 다음 로드에서 정상적으로 비동기 처리된다.
