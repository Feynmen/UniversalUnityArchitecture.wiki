# Managers
The main logic of Managers is creating some instances which will contain the logic of features which will be needed in all application lifetime. For example Server Communication Logic.
# Manager Using
Managers can be used only in classes which inherited from **[ControllerBase](https://github.com/Feynmen/UniversalUnityArchitecture/wiki/Controller)** or **[SceneControllerBase](https://github.com/Feynmen/UniversalUnityArchitecture/wiki/SceneController)** using **[Injection](https://github.com/Feynmen/UniversalUnityArchitecture/wiki/Injecting)**
# Example Manager
```C#
public class TestManager : IManager
{
	public void Init()
	{
			
	}

	public void Release()
	{
			
	}

	public void ShowTestMessage()
	{
		Debug.Log("Test message");
	}
}
```
# IManager
```C#
public interface IManager: IInitializable, IReleaseble
{
}
public interface IInitializable
{
    void Init();
}
public interface IReleaseble
{
    void Release();
}
```
