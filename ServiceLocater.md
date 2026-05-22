## ServiceLocater Pattern
<br/>

### 예제 코드
<br/>

```csharp
using System;
using System.Collections.Generic;

// 해당 스크립트는 전역적으로 인터페이스를 활용하기 위해 static으로 만듬
public static class ServiceLocator 
{
    // 딕셔너리를 통해 타입과 오브젝트를 <키,값>으로 설정
    // Type은 이 프로젝트에서 인터페이스 타입을 키로 설정하고, object는 그 인터페이스를 구현한 클래스의 값을 오브젝트로 저장한다.
    private static readonly Dictionary<Type, object> _services = new ();

    // 서비스 등록
    public static void Register<T>(T service)
    {
        // 사용자가 지정한 타입 즉, 제네릭 타입을 _service[type]으로 등록해준다.
        var type = typeof(T);
        _services[type] = service;
    }

    // 서비스 해제
    public static void Unregister<T>()
    {
        // 제네릭 타입을 찾고, 사용유무와 별개로 등록되어 있다면 해제해준다.
        // 이유 : 등록된 상태로 냅둔다면 힙 메모리상에 계속 남아있기 때문에 해제하여 메모리 누수를 방지해줘야 한다.
        var type = typeof(T);
        if (_services.ContainsKey(type)) // 해당되는 타입을 검색하여
        {
            _services.Remove(type); // 등록한 타입을 삭제
        }
    }

    // 서비스 획득
    public static T Get<T>()
    {
        // 제네릭 타입을 갖고있는 클래스를 찾고
        // 그 타입이 찾고 있는 타입이 맞다면 리턴시켜준다.
        var type = typeof(T);
        if (_services.TryGetValue(type, out var service))
        {
            return (T)service;
        }
        return default;
    }
}
```
<br/>

- ServiecLocater 클래스는 ServiceLocater 패턴을 사용한 스크립트다.
- ServiecLocater 패턴을 사용한 이유
  -  싱글톤 패턴은 전역적으로 단 하나만 존재하는 객체가 있어야 할 때, 사용되는 패턴이지만
  -  너무 남발하면 강한 커플링이 일어나고 추후 개방폐쇄 원칙 조건에 부합하지 않게된다.
  -  그래서 이 패턴을 사용하여 느슨한 커플링을 유도하고, 서로를 모르는 채로 상호작용 시켜줄 수 있는 효과를 기대함