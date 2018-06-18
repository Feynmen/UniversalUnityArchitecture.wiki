# CoreSystem
This script finds all class which implement the interface **IManager**, сreates an instance, and add it to the dictionary. This logic starts in the static constructor. 
In the editor, when you start a project, on the game object with this script you can see all connected managers.

You have two functions for access to managers:
```C#
 public T GetManager<T>() where T : IManager
 public object GetManager(Type type)
```

When Unity invoke OnApplicationQuit, in all managers will execute function **Release**
