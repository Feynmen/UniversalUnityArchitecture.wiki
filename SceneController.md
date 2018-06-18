# SceneControllerBase Description
On each scene, you must create the class which inherited from SceneControllerBase and it to GameObject on the scene. This class is the start point of the workflow on the scene. 
The second step is to add scene name to this script on the scene. (_This option will be removed in future_)

This class do finding on the scene all GameObjects with class **ControllerBase**, add it to the dictionary, inject managers and init ControllerBase.

# SceneControllerBase Initialization workflow
1. Unity Awake
* Finding class which inherited from CoreSystem and add reference. (In **Editor** mode you mustn't add ApplicationSystem into the current scene. ApplicationSystem will be Instantiate to the scene from the path in variable **DEBUG_APPSYS_PREFAB_PATH** )
* Adding SceneController reference into founded Controllers using Injection 
2. Unity IEnumerator Start
* Adding Managers reference into founded Controllers which using Injection attribute
* Init founded Controllers
* Execute **PreInitExecutionQueue**
* Invoke Init function of SceneController