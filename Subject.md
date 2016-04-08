
[original pages can be found here](http://qiita.com/toRisouP/items/83fd28b6d4a70a7ed1d2)

Subject<T>를 이용한 값의 통지
---------------------------

Subject<T>를 이용하면 값을 발행하고 통지할 수 있다. 

모니터링하는 대상에 값을 통지할 수 있다. 

OnVisibleScript.cs

``` csharp
using  UnityEngine ; 
using  UniRx ; 
/// <summary> 
/// GameObject가 카메라에 찍힌 것을 통지하는 스크립트 
/// </ summary> 
public  class  OnVisibleScript  :  MonoBehaviour 
{ 
    /// <summary> 
    /// 카메라에 비친 GameObject를 흘리는 스트림 
    /// </ summary> 
    Subject < GameObject >  onVisibleStream  =  new  Subject < GameObject > ();

    /// <summary> 
    /// 외부에 공개하는 Observable 
    /// </ summary> 
    public  IObservable < GameObject >  OnVisibleObservable 
    { 
        get 
        { 
            return  onVisibleStream . AsObservable (); 
        } 
    }

    /// <summary> 
    /// 카메라에 비친 때 실행되는 Unity 콜백 
    /// </ summary> 
    public  void  OnBecameVisible () 
    { 
        // OnNext에서 자신의 GameObject를 스트림에 흐르는 
        onVisibleStream . OnNext ( this . gameObject ); 
    } 
}
```

ObserveScript.cs
``` csharp
using  UnityEngine ; 
using  UniRx ;

/// <summary> 
/// 대상을 감시하는 측면 
/// </ summary> 
public  class  ObserveScript  :  MonoBehaviour 
{ 
    // 관측 대상의 GameObject 
    public  GameObject  targetCube ;

    void  Start () 
    { 
        // OnVisibleScript을 취득 
        var  targetOnvisibleScript  =  targetCube . GetComponent < OnVisibleScript > ();

        // Subscribe 값에 가입 
        targetOnvisibleScript . OnVisibleObservable 
            . Subscribe ( x  =>  Debug . Log ( x )); 
    } 
}
```

이제 OnVisibleScript이 부여 된 GameObject가 카메라에 찍힌 순간에 OnVisibleObservable 값이 흐릅니다. 
OnVisibleObservable을 감시하고있다 ObserveScript가 그것을 감지하고 Debug.Log가 실행됩니다.
OnNext ()이 값을 통지하거나 "Event를 발화하는"것과 같은 처리에 해당됩니다. 

Subscribe ()가 기존의 Event에서 "EventHandler 등록"에 해당한다고 생각하세요.
Event를 사용하는 경우 대리자를 정의하고 EvetnArgs을 정의하는 등 복잡한 처리가 많았 습니다만 UniRx 절대로 Subject를 정의하는 것만으로 매우 간단하게 쓸 수 있습니다.


이벤트 합성
----------


``` csharp
using  UnityEngine ; 
using  System.Collections ; 
using  System.Linq ; 
using  UniRx ; 
using  System ;

public  class  ObserveScript  :  MonoBehaviour  { 
    /// <summary> 
    /// TargetCube을 묶는 GameObject 
    /// UnityEditor에서 설정해두면 
    /// </ summary> 
    public  GameObject  cubes ;

    void  Start () 
    { 
        // OnVisibleScript을 함께 취득 
        var  onVisibleScripts  =  cubes . GetComponentsInChildren < OnVisibleScript > ();

        // Merge에서 여러 OnVisibleObservable을 하나로 통합 
        var  allOnVisibleObservable  =  Observable 
            . Merge ( onVisibleScripts . Select ( x  =>  x . OnVisibleObservable ));

        // 250ms 이내에 화면에 함께 찍힌 GameObject를 세는 
        allOnVisibleObservable 
            . Buffer ( allOnVisibleObservable . Throttle ( TimeSpan . FromMilliseconds ( 250 ))) 
            . Subscribe ( x  =>  Debug . Log ( x . Count )); 
    }

}
```

 Observable.Merge ()를 사용하여 여러 스트림을 하나의 스트림을 allOnVisibleObservable로 합성

``` csharp
// Merge에서 여러 OnVisibleObservable을 하나로 통합 
var  allOnVisibleObservable  =  Observable 
    . Merge ( onVisibleScripts . Select ( x  =>  x . OnVisibleObservable ));
```

Buffer는 이벤트가 모음으로 정리하고 있고, 해제 이벤트가 올 때까지 계속 실속 계속합니다. Buffer 해제 ​​이벤트는 Throttle을 사용 생성합니다.

Throttle은 마지막으로 값이 와서 일정 기간 경과하면 발화 하는 것입니다. 이번에는 마지막에 값이 와서 250m 초 이상 지나면 Buffer를 해제하기 로했습니다. (즉, 250ms 이내에 화면에 비친 것은 동시에 비친 것으로 계산된다)


``` csharp
buffer
// 250ms 이내에 화면에 함께 찍힌 GameObject를 세는 
allOnVisibleObservable 
    . Buffer ( allOnVisibleObservable . Throttle ( TimeSpan . FromMilliseconds ( 250 ))) 
    . Subscribe ( x  =>  Debug . Log ( x . Count ));
```

