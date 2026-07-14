# 3-Sort

---

 **프로젝트:** Atra's Order: Sort Heroes  
 **담당:** 소트(Sort) 퍼즐 및 매칭 버프 시스템  
 **작성자:** 손지원  
 **환경:** Unity 6 / C# / Android (1080×2400)

---

# 1. 시스템 개요

전투 중 특정 조건에서 진입하는 '소트 페이즈(Sort Phase)'를 관리한다. 레일 위에 지속적으로 생성되는 퍼즐 블록을 하단 캐릭터 슬롯으로 드래그 앤 드롭하여 3매칭을 달성하고, 콤보와 매칭 결과에 따라 아군 캐릭터에게 전투 버프를 부여한다.

 **주요 기능 및 역할**
 - 상/하단 2개의 레일 슬롯 관리 및 블록 자동 스폰/정렬 알고리즘
 - BagRandom과 가중치 기반의 퍼즐 블록 스폰 확률 제어
 - EventSystem을 활용한 블록 드래그 앤 드롭 및 UI 슬롯 안착 판정
 - 슬롯 3매칭 및 레일 위 자동 3매칭(콤보) 시스템 처리
 - DOTween을 활용한 블록 생성, 이동, 파괴 애니메이션 제어
 - 소트 종료 시 콤보 및 매칭 횟수를 비례 연산하여 'PlayerManager'로 버프 전달

---

# 2. 클래스 구조

 **클래스 계층도**
 ```text
 [BaseManager<T>]
   └─ SortManager                  ← 퍼즐 시스템의 본체 (시간, 레일, 콤보, 버프 정산 관리)
 
 [MonoBehaviour]
   └─ DragAndDrop                  ← 개별 블록 프리팹에 부착되는 UI 드래그 컨트롤러
 
 [Data Structure]
   └─ SortBuffData (struct)        ← 매칭된 슬롯 인덱스, 버프 타입, 누적 수치를 담는 구조체
 ```

---

# 3. 초기화 흐름

 게임이 소트 상태(`GameState.Sort`)로 전환되면 `OnStartSort()`가 호출되며 아래 순서대로 퍼즐이 세팅된다.

 **초기화 시퀀스**
 ```text
 SortManager.OnStartSort()
   ├─ 이전 데이터 초기화 (isEndSort, CurrentCombo, BuffsBox 리셋)
   ├─ 캐릭터 UI 슬롯 내부의 기존 블록들 모두 파괴 (X0 텍스트 초기화)
   ├─ DataManager에서 맵 데이터 조회 → 이번 웨이브의 maxSortTime 설정
   └─ InitializeRail() 호출
          │
          ├─ AutoSetupRailSlots() → 상단/하단 레일 UI 바인딩
          ├─ 기존 레일 위 잔여 블록 모두 파괴 및 리스트 클리어
          ├─ initialBlockBag 셔플 → 초기 스폰용 블록 백(Bag) 생성
          └─ StartRail() 코루틴 실행
                 │
                 ├─ isAnimating = true, 유저 입력(PlayerInputLock) 차단
                 ├─ SpawnInitialBlock() 반복 호출 (레일의 최대 용량에 맞춰 순차적으로 생성)
                 ├─ 3연속 자동 매칭 검사 (ComboAnimation)
                 └─ isAnimating = false, 유저 입력 허용
 ```

---

# 4. 레일 및 블록 스폰 시스템

 ****BagRandom과 가중치 기반의 퍼즐 블록 스폰 확률 제어 (SpawnBlockOnRail)**

 단순한 랜덤이 아니라, 현재 레일 위에 어떤 블록이 부족한지 계산하여 스폰 확률을 보정하는 가중치(Pity) 시스템이 적용되어 있다.

 ```csharp
 float baseProbability = 25f;
 float formulaValue = (3f - currentCounts[i]) * 2.5f; // 개수가 3개 미만이면 확률 가산
 weights[i] = baseProbability + formulaValue;
 ```
 계산된 확률 총합 내에서 난수를 뽑아 가장 적절한 프리팹을 선택하고, 상단 레일의 빈 슬롯을 최우선으로 감지하여, 하단 레일 우측의 블록을 순차적으로 이동/배치한다. 이 과정에서 발생하는 하단 레일 좌측의 빈 공간에는 신규 블록을 스폰한다.

---

 **레일 이동 및 애니메이션 (BlockMove)**

 블록의 파괴 및 스폰에 따른 재정렬 프로세스에서, `DOTween`의 `DOAnchorPos` 기반 트윈 애니메이션을 적용하여 전체 블록의 이동 경로와 속도를 정밀하게 제어한다. 이때 `.SetUpdate(true)`를 설정해 게임의 TimeScale 변화와 무관하게 UI 애니메이션이 부드럽게 작동하도록 처리했다. 이동 중에는 PlayerInputLock을 걸어 유저가 블록을 조작하지 못하게 통제한다.

---

# 5. 드래그 앤 드롭 및 매칭 시스템

 **드래그 처리 (DragAndDrop.cs)**
 - **OnBeginDrag:** SortManager.StartTimer()를 트리거하여 타이머를 개시하고, 캔버스의 최상단으로 부모를 옮겨 다른 UI에 가려지지 않게 한다. 동시에 blocksRaycasts = false로 설정한다.
 - **OnEndDrag:** 정상적인 타겟 슬롯을 찾지 못했다면 ReturnToRail()이 호출되어 본래 레일 위치로 원상복구된다.

---

 **슬롯 안착 판정 (ObjectDrop)**
 - 애니메이션 진행 중이거나, 시간/횟수가 다 끝났으면 ReturnToRail() 처리.
 - 타겟 슬롯에 이미 다른 종류의 블록이 하나라도 있다면 이름 비교 후 거부.
 - 비어있는 서브 슬롯이 있다면 부모를 슬롯으로 바꾸고 CheckSlotState() 호출.

---

 **3-Sort 매칭 검사 (CheckSlotState)**
 - 매칭 성공 시 블록을 파괴하고 해당 캐릭터 인덱스와 버프 타입(objType)을 BuffsBox 리스트에 누적.
 - SoundManager를 통해 매칭 카운트에 따른 단계별 효과음(Sort_1, Sort_2, Sort_3) 재생.

---

# 6. 레일 콤보 시스템 (ComboAnimation)

 - railABlocks, railBBlocks 리스트를 순회하며 연속된 3개의 블록 이름이 같은지 검사.
 - 매칭 시 AddCombo(1) 호출 → 콤보 증가, COMBO_TIME 테이블 값을 읽어와 소트 제한시간(RemainingSorts) 연장.
 - 블록이 축소되는(DOScale(Vector3.zero)) 연출 종료 후 SpawnBlockOnRail을 3회 호출하여 파괴된 수만큼 다시 보충.

---

# 7. 정산 및 버프 적용 (FinishSortPhase)

 **버프 계산식**
 ```csharp
 BuffValue = (objAbility * totalSortCount) + (objAbility * (finalCombo * objWeight));
 ```
 OBJ_AS(공격속도)는 소수점이 필요할 수 있어 그대로 전달하고, 나머지 스탯은 Mathf.CeilToInt로 올림 처리하여 정수 형태로 playerManager.ApplyBuff()에 넘긴다.

---

# 8. 설계 시 고려한 것들

 - **Time.timeScale 독립성 유지:** 시간 계산 시 Time.unscaledDeltaTime을 사용하고, DOTween 애니메이션 전반에 .SetUpdate(true)를 붙여 UI 로직이 전투 프레임과 독립적으로 동작하도록 설계했다.
 - **물리적 입력 예외 통제 (PlayerInputLock):** isAnimating 상태일 때 블록의 enabled와 레이캐스트를 철저히 Lock/Unlock 하여 인덱스 꼬임이나 런타임 참조 오류를 방지했다.
 - **문자열 클렌징 (GetCleanName):** (Clone) 텍스트를 제거하고 Trim 처리하는 유틸리티를 만들어, 프리팹 원본 이름과 런타임 객체 이름 간의 비교 시 발생할 수 있는 에러를 원천 차단했다.