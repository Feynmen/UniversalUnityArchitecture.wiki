# Inject Attribute Description
In [Controllers](https://github.com/Feynmen/UniversalUnityArchitecture/wiki/Controller) you can using [Managers](https://github.com/Feynmen/UniversalUnityArchitecture/wiki/Managers) Inject Attribute. Inject working only with a property.

# Inject Features
* Inject by property type
```C#
[Inject] 
private TestManager testManager { set; get; }
```
* Inject by atribute parametr
```C#
[Inject(typeof(TestManager))]
private ITestManager testManager { set; get; }
```