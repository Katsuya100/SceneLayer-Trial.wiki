# Creating a SceneLayer Project
To use SceneLayer, first perform a setup in the editor.  
This setup creates a project directory called `SceneLayer Project`.  

## Steps
1. Create a folder in any location under Assets. Name the folder as you like.  
(Example: `SceneLayerProject`, etc.)   
![image](https://user-images.githubusercontent.com/33303650/197381836-aaec9756-6f30-494b-93a0-310596b4858d.png)
2. Right-click on the created folder and select `Right-click > Create > SceneLayer > Project`.  
![image](https://user-images.githubusercontent.com/33303650/197381911-eaee7ed7-c589-405c-baf4-c3befc6e6330.png)  

This folder will be the project folder for SceneLayer.   
  
# Runtime setup
Setup to use SceneLayer at runtime.  
This setup places the controller in the initial startup scene.  

## Steps
1. Create the initial startup scene.(Example:`GameSample.unity`)  
2. Right-click on the Hierarchy `Right-click > Create Empty`.  
3. Click on the GameObject you created.  
4. Select `Add Component > Scene Layer Controller` on Inspector.  
![image](https://user-images.githubusercontent.com/33303650/197382198-f851676e-118a-4ae7-982e-13be8285a92a.png)
5. Drag and drop `[SceneLayer project folder]/Runtime/Entry` into the Entry property.  
![image](https://user-images.githubusercontent.com/33303650/197382386-16a51c3d-3d21-46f2-a7a6-622f2254455c.png)
![image](https://user-images.githubusercontent.com/33303650/197382242-33643300-e6d1-4314-9290-c1b3f918a727.png)  
6. Save the scene.  
  
# How to use the SceneLayerEditor
The `SceneLayerEditor` is used to create scene transitions in SceneLayer.  
This section lists and describes the functions of the `SceneLayerEditor`.  

## How to open
1. Select `[SceneLayer project folder]/Editor/SceneLayerProject`.  
![image](https://user-images.githubusercontent.com/33303650/197382452-7cf78a9f-44a2-4d14-9fd5-01996ad1b2b8.png)  
2. Select `Open Scene Layer Editor` on Inspector.  
![image](https://user-images.githubusercontent.com/33303650/197382439-36f60ecc-886d-454c-ab98-bcca01ae8cac.png)  
3. The `SceneLayerEditor` opens.  
![image](https://user-images.githubusercontent.com/33303650/197382662-e0e2b055-03f0-40d6-bb4b-0b3c2f3ed3e3.png)
  
## Right-click menu on the editor
![image](https://user-images.githubusercontent.com/33303650/197505222-18c50b1f-8acc-4202-ad80-19d7c033ea1a.png)  
|  Menu  |  Details  |
|  --  |  --  |
|Add Layer|Add `Layer`.<br>See [Layer](#Layer) for details.|
|Paste Layer|Duplicate and paste the copied `Layer`.<br>See [Right-click menu on the Layer](#Layer) for how to copy.|
|Focus Running Layer|Play mode only. Focuses on the running `Layer`.|
|Open Entry Scene|Open the scene to which the SceneLayer currently being edited is associated.<br>To associate, follow the steps in [Runtime setup](#Runtime-setup).|

# Layer   
A `Layer` is a unit of a single screen.  
Its main role is to manage the game system and objects within a single screen.  
Also, [[customizing a Layer| Customize Behaviour]] makes it possible to implement game code.  
  
## Create Layer
1. Select `Right Click > Add Layer` in an empty space in the `SceneLayerEditor`.  
![image](https://user-images.githubusercontent.com/33303650/197382788-f96cf006-11a0-48ee-84c2-0ec46b0a223f.png)
2. Node is created.  
![image](https://user-images.githubusercontent.com/33303650/197382817-4e5baa3e-b9dc-4d3f-ba0e-6c6db2c21e42.png)

This node is the `Layer`.  
Creating `Layer` creates a ScriptableObject on the Project.
This ScriptableObject is the entity of `Layer`.

## Right-click menu on the Layer
![image](https://user-images.githubusercontent.com/33303650/197506337-b23d150a-9d27-438a-9287-b12ce146c1f9.png)  
|  Menu  |  Details  |
|  --  |  --  |
|Copy Layer|Copy `Layer`.<br>[Right-click menu on the editor](#Right-click-menu-on-the-editor)Duplicate it using `Paste Layer` from the [Right-click menu on the editor](#Right-click-menu-on-the-editor)|
|Remove Layer|Remove `Layer`.|
|Create Transition|Create `Transition`.<br>See [Transition](#Transition) for details.|
|Set Entry|Set as the first `Layer` to be executed.|

## Edit Layer
![image](https://user-images.githubusercontent.com/33303650/197382898-00f0356a-f579-45f6-a59e-dd29a2b7301b.png)  
Clicking `Layer` selects the entity on the Project and brings up the editing window in Inspector. 

|  Parameter  |  Details  |
|  --  |  --  |
|Active|Active state of `Layer`.<br>Unchecking disables `Layer`.|
|Beheviour Type|Specify the type of `Layer`.<br>Custom scripts can be specified.<br>(See [[Customize Behaviour]] for details.)|
|Name|Specify the name of the `Layer`.|
|Preview Layer|Preview `Layer`.<br>Features exclusive to the Pro Version.<br>(See [[Preview scenes in Layer.(Pro Only)]] for details.)|
|+|Add a `Loader`.<br>Use `Loader` to display objects on the screen.<br>(See [Create Loader](#Create-Loader) for details.)|

## Create child Layer
Double-click on `Layer` to create a child layer.  
You can return to the parent layer editing screen from the bar at the top of the `SceneLayerEditor`.  
![image](https://user-images.githubusercontent.com/33303650/197382843-a1183ae3-d4dd-4bd5-8f08-f51358473f61.png)
  
# Transition 
A `Transition` is a screen transition.  
Connecting `Layer` to `Layer` by `Transition` allows you to transition between `Layers`.  
This function allows you to change objects in the Hierarchy.  
  
## Create Transition
1. Right-click on `Layer` on the `SceneLayerEditor` and select `Right-Click > Create Transition`.  
![image](https://user-images.githubusercontent.com/33303650/197383270-ef2cb195-29a1-4984-aee1-1a48167eff7f.png)
2. Select another `Layer`.  
3. Arrows connect between `Layers`.  
![image](https://user-images.githubusercontent.com/33303650/197383291-1f34f462-55a4-4866-91f8-7e91caaa0913.png)  
  
This arrow is called `Transition`.  

## Right-click menu on the Transition
![image](https://user-images.githubusercontent.com/33303650/197506938-59bfdd39-fbb0-4de0-ac28-54cb77615b5e.png)  
|  Menu  |  Details  |
|  --  |  --  |
|Disconnect Transition|Disconnect `Transition`.|

## Edit Transition
![image](https://user-images.githubusercontent.com/33303650/197383774-74f4ed4d-d931-4965-902b-99267160f0cc.png)  
Clicking `Transition` selects the entity on the Project and brings up the editing window in Inspector.  

|  Parameter |  Details  |
|  --  |  --  |
|Active|Active state of `Transition`.<br>Unchecking disables `Transition`.|
|Beheviour Type|Specify the type of `Transition`.<br>Custom scripts can be specified.<br>(See [[Customize Behaviour]] for details.)|
|Out/In Mapping|Data transfer between `Layers` can be configured via `Transition`.<br>(See [[Data transfer between Layers]] for details.)|
|+|Create a `Transition` with the same source/destination.|
|-|Remove `Transition`.|

See [[Preset Behaviour]] for preset `Transitions` such as `Trigger`.

## When you connect Transition from Any
![image](https://user-images.githubusercontent.com/33303650/197384260-147b0741-7c7f-4c1d-87a8-2fae436e87d7.png)  
Connecting `Any` to `Transition` will allow you to transition from all `Layer`.  
However, only one `TransitionBehaviour` ScriptableObject is created.  
Therefore, no matter which `Layer` you transition from, you will always use the same `Transition`.  

# Loader 
The `Loader` is the function that loads the assets.  
It is responsible for `Load` `Instantiate` `Destroy` `Unload`.  

## Create Loader
1. Select `Layer` on the `SceneLayerEditor`.  
2. Select the `+` button on the Inspector.   
![image](https://user-images.githubusercontent.com/33303650/197384528-6e9bd2c6-a7d7-4fdc-bc3d-791911366aee.png)
3. More items on Inspector.  

The item added here is called a `Loader`.  
When you create a `Loader`, an entity ScriptableObject is created on the Project.

## Right-click menu on the Loader
![image](https://user-images.githubusercontent.com/33303650/197539904-6f3213f7-3f1f-496f-a697-c21a824eebc9.png)  

|  Menu  |  Details  |
|  --  |  --  |
|Move Up|Move `Loader` up.|
|Move Most Up|Move `Loader` to the top.|
|Move Down|Move `Loader` down.|
|Move Most Down|Move `Loader` to the bottom.|
|Duplicate|Duplicate `Loader`.|

## Loaderの編集
![image](https://user-images.githubusercontent.com/33303650/197384476-a43575a7-0a40-4337-b434-1cd1926d141f.png)

|  Parameter  |  Details  |
|  --  |  --  |
|Beheviour Type|Specify the type of `Loader`.<br>Custom scripts can be specified.<br>(See [[Customize Behaviour]] for details.)|
|Name|Specify the name of the `Loader`.|
|Advanced Options|Higher-level options.|

See [[Preset Behaviour]] for preset `Loaders` such as `SceneLoader`.  

### Advanced Options

![image](https://user-images.githubusercontent.com/33303650/197384691-ac9d0c0e-3829-4a89-b83f-1c3d5e948075.png)

|  Parameter  |  Details  |
|  --  |  --  |
|Receive Field|A variable can be specified to which the Instantiated object is recieved.<br>(See [[Receive Loader instance events in Layer]] for details.)|
|On Instantiated|A function can be specified to which the Instantiated object is recieved.<br>(See [[Receive Loader instance events in Layer]] for details.)|
|On Destroyed|Specify a function to receive the Destroyed Notification.<br>(See [[Receive Loader instance events in Layer]] for details.)|
|Load From|Specify which `Layer` to perform the Load on.<br>Unloaded when transitioning to an unspecified `Layer`.<br>(See [[Preload]] for details.)|
|Load.Start|Specify the timing to start Load with a sequence event.<br>(See [[Specify when to start and wait for Loader processing]] for details.)|
|Load.Wait For Complete|Specify the timing to wait for Load by a sequence event.<br>(See [[Specify when to start and wait for Loader processing]] for details.)|
|Instantiate.Start|Specify the timing to start Instantiate with a sequence event.<br>(See [[Specify when to start and wait for Loader processing]] for details.)|
|Instantiate.Wait For Complete|Specify the timing to wait for Instantiate by a sequence event.<br>(See [[Specify when to start and wait for Loader processing]] for details.)|
|Destroy.Start|Specify the timing to start Destroy with a sequence event.<br>(See [[Specify when to start and wait for Loader processing]] for details.)|
|Destroy.Wait For Complete|Specify the timing to wait for Destroy by a sequence event.<br>(See [[Specify when to start and wait for Loader processing]] for details.)|
|Unload.Start|Specify the timing to start Unload with a sequence event.<br>(See [[Specify when to start and wait for Loader processing]] for details.)|
|Unload.Wait For Complete|Specify the timing to wait for Unload by a sequence event.<br>(See [[Specify when to start and wait for Loader processing]] for details.)|
|Dependence Loader|Available when there are multiple `Loader`.<br>You can specify a dependent `Loader`.<br>When a dependency is specified, the `Loader` waits until the dependent party completes.|
