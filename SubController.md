# SubControllerBase
This class you can use if you want to separate the logic of your controller. _**You must manually initialize SubControllers like [Views](https://github.com/Feynmen/UniversalUnityArchitecture/wiki/View)**_


# SubControllerBase Features
For cleaning data, you can override function Release, which will be invoked when a component Destroying
```C#
public override void Release() 
{ 
    //Remove some data
}
```
# SubControllerBase Example
SubController
```C#
public class TestSubController : SubControllerBase 
{	
    public override void Init() { }
}
```
Controller
```C#
public class TestController : ControllerBase
{
    [SerializeField] private TestSubController _testSubController;
		
    protected override void Init()
    {
        _testSubController.Init();       
    }
}
```
