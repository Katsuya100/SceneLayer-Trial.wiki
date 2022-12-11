# 概要
The following is a list of preset Behaviours.  
You may not need to use these Behaviour depending on your project.  
However, I think they have enough functionality for learning the use of SceneLayer at the beginning.

# LayerBehaviour
## LayerBehaviour
Common base class for `Layer`.  
Specify this if you only want to Load the asset and do nothing else.  

# TransitionBehaviour
## Trigger 
Detects the issuance of a trigger string and executes a `Transition`.  
It behaves like Animator's Trigger.  
![image](https://user-images.githubusercontent.com/33303650/196198183-fb96f341-9cbb-420a-ac14-9dfc8bfc1a1c.png)
  
You can select the Trigger `Transition` in the SceneLayerEditor and specify the parameters from the Inspector.  
![image](https://user-images.githubusercontent.com/33303650/196200280-5d1f210c-082d-4caf-9db5-9d122effdae8.png)  
  
| Parameter | Detais |  
| -- | -- |
| Trigger | Specify a trigger string freely.<br>Example：TitleTap |  
  
Trigger strings can be issued with the following notation.   
```
Trigger.Set([Trigger strings]);
```  

### TriggerButton Component
![image](https://user-images.githubusercontent.com/33303650/196199042-9185b370-a4b2-4bea-bbd4-707bf1f60d6f.png)  
If you add a `Trigger Button` component along with the `Button` component of the uGUI, `Trigger.Set()` will be automatically executed when the button is pressed.  
This is useful when setting up from code is troublesome.  

## BackKey
Detects back key presses and executes `Transition`.   
![image](https://user-images.githubusercontent.com/33303650/196199238-782f9767-13a2-4741-a97c-0252966d489b.png)  
No parameters.  

# LoaderBehaviour
## SceneLoader
Loads a scene registered in BuildSettings.  
![image](https://user-images.githubusercontent.com/33303650/196200499-19c671d9-22ec-4f1b-9076-d09acc7a75a1.png)  
On the SceneLayerEditor, select the `Layer` where the SceneLoader is set and specify the parameters from the Inspector.  
![image](https://user-images.githubusercontent.com/33303650/196200721-cbdf4ca6-50a5-4e8d-969b-544f7e9af324.png)  

| Parameter | Details |  
| -- | -- |
| Scene | Property for scene specification.<br>Specify the scene you want to display by dragging and dropping or other operations. |  
| Is Active Scene | Check the box to make it an active scene.  |

## ResourcesPrefabLoader
Load Prefab under the Resources folder.    
![image](https://user-images.githubusercontent.com/33303650/196201493-b94216fb-969d-4537-8d88-d8ea21629c8e.png)  
You can select a `Layer` with `ResourcePrefabLoader` in the SceneLayerEditor and specify parameters from the Inspector.  

| Parameter | Details |  
| -- | -- |
| Prefab | Property for Prefab specification.<br>Specify the Prefab to be displayed by drag & drop or other operation. |  
| Parent | Specify the GameObject you want to parent by dragging and dropping it.<br>CrossReference allows references to be maintained across scenes and Prefab. |

*For more information about CrossReference, [[click here|Referencing instances in Prefab and Scene with SerialzieField]].
  