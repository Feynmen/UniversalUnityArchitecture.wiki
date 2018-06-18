# ViewBase Description

In your scene, you can create View to help work with components. For example, you have the main menu with 2 pages (Menu and Setting Menu). You can create [Controller](https://github.com/Feynmen/UniversalUnityArchitecture/wiki/Controller) and 2 Views (MenuView and SettingView). MenuView will be added to Parent Game Object of Menu Panel and SettingView to Setting Panel. Views will contain UI items from panels and implement initialization and access to UI items. 
**_You must invoke Init function of View manually, in [Controller's](https://github.com/Feynmen/UniversalUnityArchitecture/wiki/Controller) Init function_**

# ViewBase Features
For cleaning data, you can override function Release, which will be invoked when a component Destroying
```C#
public override void Release() 
{ 
    //Remove some data
}
```
# ViewBase Example
View
```C#
public class ButtonView : ViewBase
{
    [SerializeField] private Button _button;
	
    public override void Init() { }

    public void AddButtonOnClickListener(UnityAction action)
    {
        _button.onClick.AddListener(action);
    }
}
```
Controller
```C#
public class TestController : ControllerBase
{
    [SerializeField] private ButtonView _buttonView;
		
    protected override void Init()
    {
        _buttonView.Init();
        _buttonView.AddButtonOnClickListener(() =>
	{
	    Disable();
	    SceneController.Enable<AnotherTestController>();
	});
    }
}
```
