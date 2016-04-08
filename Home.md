Welcome to the Unity-RxSamples wiki!


Subject<T>를 이용하면 값을 발행하고 통지할 수 있다. 

모니터링하는 대상에 값을 통지할 수 있다. 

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