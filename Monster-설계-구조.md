- 구현 목표 : 몬스터는 가장 근접한 플레이어 오브젝트를 쫓아가서 공격하고 플레이어 오브젝트가 존재하지 않을 시 성벽을 공격해야 함.
- 구현 방법 : 몬스터는 상태 패턴으로 구현
- 설계 의도 :
- 결과 :

## 몬스터 오브젝트 설계 구조
- BaseMonster
  - NormalMonster
  - SpecialMonster
    - MonsterSkill
- BossMonster
  - MonsterSkill

BaseMonster (Base클래스)
일반 몬스터, 특수 몬스터의 패턴을 세분화하고 확장성을 넓히기 위해 몬스터 상위 클래스 생성

