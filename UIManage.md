> UI Manager도 ServiceLocater 형태를 이용해 제작했습니다.
### UIManager 구성
ServiceLocater 형태로 제작하여 다음과 같은 함수를 가집니다.
- Register : UI를 Dictionary에 등록합니다.
- UnRegister : UI를 Dictionary에서 제거합니다.
- **GetUI<T>** : T형태의 UI를 받아옵니다.

외부에서 UIManager접근 및 UI 획득 예시
```csharp
Service.Get<UIManager>()?.GetUI<IngameUIBottomController>?.SetHPGauge();
```

### UIController
- 설정창 UI를 제외하고는 해당 씬에 배치된 UI에만 접근하도록 설정되어있습니다.
  - ServiceLocater는 Session이나 DDOL에 의해 주기가 관리되고 있지만 UI는 해당 씬을 벗어나면 소멸합니다.


### UI 연동작업 규칙
- 각 객체의 행동에 따라 UI에 변화가 필요할 경우. (EX : PlayerHP바 표기)
  1. 해당 객체에 ObserveValue를 생성합니다.
  2. 해당 객체를 관리하는 Manager에서 Start단계에 해당 객체를 생성 또는 연결할 때 ObserveValue에 UI 함수를 구독합니다.
- UI 반응에 따라 객체에 전달해야하는경우 (EX : Skill Button, SortEnd)
  1. 해당 매니저에서 UI 반응에 해당하는 함수를 만들어 public으로 열어둡니다.
  2. UI상에서 Service를 이용해 해당 매니저에 접근하여 함수를 호출합니다.

### 마무리
- UI의 역할은 복잡한 계산을 최대한 덜어내고 MVC 혹은 MVP 패턴의 VIEW역할만 하고자 합니다.
- 주요한 계산은 매니저에서 작업해주시고 UI에서는 최소한의 상호작용만 만드려합니다.