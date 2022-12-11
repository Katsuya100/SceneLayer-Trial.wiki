You may want to perform a pre-Load process while in the previous scene, for example, when you want to optimize the scene.  
Or you may want to return to the current scene immediately.  
You may want to keep the used objects without releasing them after the transition.  
In such cases, the **Preload** can be utilized.  
  
First, find the `Loader` you want to preload from the `Layer` inspector.  
![image](https://user-images.githubusercontent.com/33303650/196211994-67031cf7-3eb5-4805-a059-0602dfe67024.png)  

Select [Advanced Options > Load From].  
![image](https://user-images.githubusercontent.com/33303650/196212413-1c519f30-6746-48fd-b396-088486c86566.png)  

A popup will appear, allowing you to specify at which Layer you wish to preload.  
In this case, the `Layer` to be preloaded will be highlighted in the SceneLayerEditor.  
![image](https://user-images.githubusercontent.com/33303650/196212608-ee76101b-5bee-456b-80d4-c9da87573869.png)
![image](https://user-images.githubusercontent.com/33303650/206894117-c67cce2a-756f-46a2-bb86-cc7c671b0a40.png)  

In the example in the above image, a Prefab used in a `Layer` called `InGamePlay` is loaded in a `Layer` called `Ready`.

## 注意点
Note that an error will occur if the path does not go through to your `Layer`.   
If the path is not followed, the error is visualized like this.  
![image](https://user-images.githubusercontent.com/33303650/206894140-e34c4f8d-ee67-4e63-8acb-190b12b70bd5.png) 
