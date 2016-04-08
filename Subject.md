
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
==========

