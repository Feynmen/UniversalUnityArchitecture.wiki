# Managers
The main logic of Managers is creating some instances which will contain the logic of features which will be needed in all application lifetime. For example Server Communication Logic.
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
