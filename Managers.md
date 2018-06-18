# IManager
```C#
public interface IManager : IInitializable, IReleaseble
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
# Managers