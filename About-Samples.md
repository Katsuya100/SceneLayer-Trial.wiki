# SceneLayerSample  
## Summary  
  
These samples are a brief introduction to the functions of SceneLayer.  
Tutorials are provided for each sample.  
You can try out what functions are available by actually operating the samples.  
  
## Basic Operation  
### Sample Structure  
  
The following folder structure is unified for each sample.

- 0x_SampleName
  - Resources  
  - SceneLayerProject(SceneLayer Project Folder.)  
    - Editor  
      - SceneLayerProject.asset(SceneLayer project file for editor.)  
      - SceneLayerThumbnail.asset(Thumbnail data.)  
    - Runtime  
      - Entry.asset(Entry point data of SceneLayer.)  
        ：  
  - Scenes  
  - Scripts  
  - xxxxSample.unity(Sample start scene.)  
  
![image](https://user-images.githubusercontent.com/33303650/226095666-613e7dc5-dbd2-441a-8856-02d33b60397e.png)

### Sample Verification Procedure
  
1. Open the folder of the sample you want to display.  
2. Open the Sample start scene (see above)  
3. Click on the SceneLayer project file for the editor (see above).  
4. Select `Open Scene Layer Editor` from Inspector.  
  
The SceneLayerEditor can be used to check the transition state of the scene and the loading state.  
  
You can check the operation in Play mode or Edit the diagram according to the official documentation.  
For detailed instructions, please refer to "Creating Transition Diagrams" in the official documentation.  

## Sample Explanation
### 01_LoadSample  
  
First, we will learn how to display a scene.  
This is a sample that dynamically loads a scene or Prefab.  
![image](https://user-images.githubusercontent.com/33303650/226095722-59296eef-eab5-4c32-b65c-5487a0661f4c.png)
  
#### Challenge  
  
Click on "Layer" and you will see that two Loaders are attached.  
Let's replace them with other scenes and Prefab to see how they work.  
  
### 02_TransitionSample  
  
This is a sample of transition processing.  
A transition from SceneA to SceneB is written.  
![image](https://user-images.githubusercontent.com/33303650/226095740-c17fd4cd-d0fe-4160-8fb2-f1d9bf457e5a.png)

#### Challenge  
  
Let's make it possible to transition from SceneB to SceneA as well.  
To perform transitions with Trigger, we need to use the `Trigger.Set([event name])` function.  
  
### 03_ChildLayerSample  
  
this is a sample for creating a child layer.  
![image](https://user-images.githubusercontent.com/33303650/226095755-b2e54928-789d-4311-abad-fbe18bbeeb17.png) 
  
#### Challenge  
  
Create a new layer directly under [Root] and  
Let's write a transition from the `Parent` layer.  
When you leave the `Parent` layer, you will see that all child layers are released.  
  
### 04_CustomBehaviour
  
This is the process of customizing Behaviour.  
  
- Transition that automatically transitions when a password is entered  
- Loader to play SE  
  
which plays a Transition SE that automatically transitions when a password is entered.  
![image](https://user-images.githubusercontent.com/33303650/226095813-bf80a741-e4dd-4d44-8203-63d143fc87f4.png)
  
#### Challenge  
  
We have a custom Root layer.  
Let's write a fade-out/in process and see how it works.  
  
### 99_GameSample  
  
This is an example of a use case in game creation.  
No challenges are provided for this sample.  
Feel free to modify it and use it to verify the behavior.  
![image](https://user-images.githubusercontent.com/33303650/226095853-ea46cd09-d122-4a7c-9dbe-10249233948c.png)　　
  
#### About images, animations and other materials
Unity assets are used in `99_GameSample`.  
`© Unity Technologies Japan/UCL`  
  
#### About sound materials
  
Material sounds distributed by [OtoLogic](https://otologic.jp) are used.  
License: CC BY 4.0  
  
## If you want to use the full version of SceneLayer  
  
1. delete com.katuusagi.scenelayer from [Windows > PackageManager].  
2. Import the commercial version of SceneLayer.  
3. Right-click on `Assets` in the Project Browser.  
4. Execute [SceneLayer > Repair GUID].  
