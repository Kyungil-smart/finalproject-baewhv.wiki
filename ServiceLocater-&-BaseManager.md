> 전역적으로 사용할 객체들을 관리하고 싱글톤 대비 결합도를 낮추기 위한 설계로써 크게는 전역 관리를 위한 `Service` 와 이에 런타임 생명주기 설정을 위한 `BaseManager` 로 구성 되어 있습니다  

## `EManagerType(열거형)`을 통해 각 3개의 생명주기를 관리합니다 
- `none` : 배정된 씬과 함께 사라지기 위한 매니저
- `dontDestroyOnLoad` : 모든 씬에서 파괴 되지 않아야 할 매니저
- `Session` : 하나의 씬만이 아닌 두개 이상의 씬에서 존재해야 할 매니저 

## `Service`의 역할 

### 씬에 존재할 전체 매니저를 관리하는 중앙 저장소의 역할입니다 

  - `private static Dictionary<Type, object> _services = new Dictionary<Type, object>()`
    클래스의 타입을 키값으로 이용하여 실제 오브젝트를 저장할 딕셔너리 입니다 
  - `Register` 매서드에서는 딕셔너리에 이미 동일한 타입의 키가 들어있다면 false를 리턴하여 중복 등록을 방지 `if (_services.ContainsKey(typeof(T))) return false`
동일한 타입의 키가 없다면 _services에 등록합니다 

  - `UnRegister` 매서드에서는 역할을 다한 매니저의 실제 객체를 받아 딕셔너리에서 제거하는 역할을 합니다 `if(_services.ContainsKey(typeof(T)) // 딕서너리 내부에 이 타입의 매니저가 등록되어 있는가? && (T)_services[typeof(T)] == service // 서비스에 등록되어있는 객체가 자기 자신이 맞는가?) _services.Remove(typeof(T))`

  - `Get` 매서드에서는 서비스에 등록된 매니저들을 끌어다 사용하는 역할을 합니다 `if (_services.TryGetValue(typeof(T), out object service) // 위 조건을 통해 딕셔너리 내부에 T가 있다면 그 데이터를 바로 받아와 줍니다) return (T)service;` 이후 `object`타입인 서비스를 `(T)`로 형변환 시켜 리턴하여 줍니다 


<details>
<summary> 전체 코드 </summary>

```csharp
public static class Service
{
    private static Dictionary<Type, object> _services = new Dictionary<Type, object>();

    public static bool Register<T>(T service, EManagerType managerType = EManagerType.none) where T : MonoBehaviour
    {
        if (_services.ContainsKey(typeof(T))) return false;

        _services[typeof(T)] = service;

        return true;
    }
    
    public static void UnRegister<T>(T service)  where T : MonoBehaviour
    {
        if(_services.ContainsKey(typeof(T)) && (T)_services[typeof(T)] == service) _services.Remove(typeof(T));
    }
    
    public static T Get<T>()
    {
        if (_services.TryGetValue(typeof(T), out object service)) return (T)service;
        return default;
    }
}
```
</details>

## `BaseManager`의 역할 

### 모든 매니저의 부모가 되어 생명주기를 조정해줄 추상 클래스 입니다 

  - `[SerializeField] protected EManagerType _eManager` 유니티 인스펙터 상에서 세부 구현된 매니저의 생명주기를 결정할 Enum값입니다 

  - `BaseManager`는 `Awake` 단계에서 `this as T`를 통해 세부구현 된 자식의 타입(T)으로 형 변환 시킨 후 `Service`에 등록하게 됩니다 이때 `if (!Service.Register(temp, EManagerType.dontDestroyOnLoad))` 를 통해 앞선 `Service`에서 `return false` 통해 등록에 실패했다면 이유는 `dontDestroyOnLoad`의 중복 생성일테니 방금 들어온걸 파괴합니다 
  - 그 후 처음 설정한 `Enum`값에 따라 
    - `dontDestroyOnLoad` : `DontDestroyOnLoad` 에서 관리 
    - `Session` : `Service.Get<SceneController>()?.MoveGameObjectToSessionScene(gameObject)` 생성된 씬중 `Session`에서 관리 
하게 됩니다 
  - 마지막으로 `OnDestroy` 단계에서 다시한번 형 변환 후 UnRegister를 통해 메모리에서 내리는 기능을 공통으로 수행합니다 

<details>
<summary> 전체 코드 </summary>

```csharp
public abstract class BaseManager<T> : MonoBehaviour where T : MonoBehaviour
{
    [SerializeField] protected EManagerType _eManager;
    protected virtual void Awake()
    {
        T temp = this as T;
        if (!Service.Register(temp, EManagerType.dontDestroyOnLoad))
        {
            Destroy(gameObject);
            return;
        }
        
        switch (_eManager)
        {
            case EManagerType.dontDestroyOnLoad:
                DontDestroyOnLoad(gameObject);
                break;
            case EManagerType.Session:
                Service.Get<SceneController>()?.MoveGameObjectToSessionScene(gameObject);
                break;
            default:
                break;
        }
    }

    protected void OnDestroy()
    {
        T temp = this as T;
        Service.UnRegister(temp);
    }
}
```
</details>

## 사용방법 
 1. 각 매니저는 BaseManager를 상속받아 줍니다 ex) `public class GameManager : BaseManager<GameManager>` 이를 통해 서비스에 등록 해제는 관리가 되게 됩니다 
 2. 이제 등록된 매니저 프리팹에 인스펙터 상에 `Eunm`값을 통해 생명 주기를 지정해 줍니다 이를 통해 설정은 완료 되었으며 
 3. 매니저 내부에서 받아와야 할 매서드는 `public`으로 열어주신 뒤 `Service.Get<받아올 매니저>()?.public으로 열려있는 매서드();`로 작성 해 주시면 됩니다 기존 사용하시던 싱글톤에서 `GameManager.Instance.매서드` 부분을 대체한다고 생각해 주시면 편할 겁니다 

## `interface`를 이용한 방식과의 차이점
- 딕셔너리의 `key`값으로 `interface` 대신 `MonoBehaviour`를 받아옵니다 
- `interface` 아닌 구체적인 `MonoBehaviour`에 의존합니다 

   - 장점 
      1. 유니티의 라이프 사이클 `Awake ~ OnDestroy`과의 연동이 편리합니다
      2. 이를 통해 유니티의 `Awake` 때 자동으로 등록되고, `OnDestroy` 시점에 자동으로 해제되므로 유니티 씬 전환시에 메모리 누수가 발생하지 않습니다
   - 단점
      1. 인터페이스 방식은 `MonsterManager`와 `PlayerManager`에서 같은 `interface`를 받고 있을 시 하나의 `interface`만으로 두 매니저가 다 참조가 가능하며 추후 추가 될 매니저또한 같은 `interface`를 구현 하면 교체나 추가가 간편하지만 해당 방식은 구체적인 Manager 클래스를 알아야 하기에 수정이나 교체 추가시 참조중인 다른 클레스를 건드려야 한다는 단점이 있습니다 