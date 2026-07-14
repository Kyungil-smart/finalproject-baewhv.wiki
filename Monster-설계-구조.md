# 몬스터 오브젝트 설계 구조
## 시스템 개요
- 스테이지 진입 후 3-sort를 마치면 웨이브 정보에 따라 몬스터를 풀링으로 스폰
- 데이터 테이블에서 몬스터의 정보를 드리븐해서 받아옴
- 상태 패턴 (Idle, Chase, Attack, Die) 상태를 가지며 자동 전투 AI
- 일반 및 보스 몬스터의 기본 공격과 스킬 로직 구현


## 클래스 구조

```
[BaseManager<T>]
  ├─ [MonsterSpawnManager]         -> 웨이브 정보, 몬스터 데이터 드리븐, 스폰 요청
  └─ [PoolManager]                 -> 풀링을 사용해 몬스터 실제 스폰, 이펙트 풀링

[BaseController]
  ├─ [BaseMonster]                 -> 스테이터스, 상태 패턴 관리
       └─ MonsterState
            ├─ Idle
            ├─ Chase
            ├─ Attack
            └─ Die
  └─ [BaseSkill]                   -> NPC 오브젝트의 스킬 관리
       ├─ [Skill]                  -> 테이블에서 현재 오브젝트가 사용할 스킬 정보 관리
       └─ [Effect : BaseEffect]    -> 모든 스킬 로직 관리

```
## 시스템 흐름도
- 스테이지 진입 시 현재 스테이지에 스폰될 몬스터 정보를 받아온다. 3-Sort가 완료되면 각 웨이브에 스폰될 몬스터를 PoolManager로 보내 스폰시킨다.

```
[GameManager.State == ReadyState]                             -> 스테이지 진입
  └─ [MonsterSpawnManager.StateMonster()]                     -> 스테이지에 스폰될 몬스터 데이터 테이블 파싱(Addressables.LoadAssetAsync)
       │
       ▼  -> 3-Sort 종료
       │
     [MonsterSpawnManger.WaveStart()]                         -> 웨이브 시작
       ├─ [AddMonsterData()]                                  -> 현재 웨이브에 소환될 몬스터 정보 추가
       └─ [SpawnMonster()]
            └─ [PoolManager.GetPool()]                        -> 받은 정보로 몬스터를 풀링해서 스폰
                 └─ [BaseMonster.State == Idle]               -> 몬스터 패시브 스킬 사용 (테이블 상 스킬 쿨타임 -1이라면 패시브)
                      │
                      ▼  -> 전투 진입
                      │
                    [BaseMonster.State == Chase]
                      └─ [BaseMonster.FindTarget()]           -> 성벽 추적 (단, 플레이어가 존재할 시 플레이어 우선 추적 로직)
                           │
                           ▼  -> 공격 범위 체크
                           │
                         [BaseMonster.State == Attack]
                           └─ [BaseSkill.UseSkill(index)]     -> index == 0 : 기본 공격, 1 : 스킬
                                │
                                ▼  -> 몬스터 사망
                                │
                              [BaseMonster.State == Die]
                                ├─ [EffectManager.SpawnEffect()]   -> 사망 이펙트 풀링 요청
                                     └─ [PoolManager.GetPool()]    -> 실제 이펙트 풀링 생성
                                ├─ [PlayerManager.GetExp()]        -> 플레이어 경험치 획득
                                ├─ [SoundManager.PlaySfxSound()]   -> 사망 사운드 출력
                                └─ [DespawnMonster()]
                                     └─ [PoolManager.ReturnPool()] -> 몬스터 디스폰
                 
```

## 상태 패턴

- **IdleState** : 스폰 시 Idle 상태로 진입하며 패시브 스킬(테이블 상 스킬 쿨타임 -1로 설정된 스킬)을 가지고 있는 몬스터는 이 때 패시브 스킬을 사용

- **ChaseState** : 성벽을 찾고 성벽 오브젝트를 추적한다.(단, 플레이어 오브젝트가 존재한다면 플레이어 오브젝트를 우선적으로 추적) 공격 범위 안에 타겟이 존재한다면 공격 상태로 전환한다.

- **AttackState** : 스킬 정보에 따라 기본 공격 및 스킬을 사용한다. 타겟이 공격 범위 내에 사라졌다면 추적 상태로 전환한다.

- **DieState** : 사망 시 이펙트 및 사운드 출력 후 플레이어의 경험치 연산처리 함수를 실행한다. 그 후 몬스터 오브젝트는 디스폰된다.

## 스킬 로직 구현
- 보스 몬스터의 스킬 뿐만 아니라 일반 몬스터의 기본 공격 또한 스킬로 취급하도록 구현했다. 첫 설계 시 BaseController에서 스킬 로직도 관리하도록 하였으나 BaseController의 부담이 커지고 결합도가 높아지는 현상이 발생해 BaseSkill 스크립트에서 스킬 로직만 따로 관리하도록 구현했다.

스킬 로직 : https://github.com/Kyungil-smart/finalproject-baewhv/wiki/%EC%8A%A4%ED%82%AC-%EB%A1%9C%EC%A7%81-%EC%84%A4%EA%B3%84


