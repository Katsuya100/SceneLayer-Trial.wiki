This section explains how to receive data loaded by Loader in a Layer.

Set [LayerInstanceObjectAttribute] to the member of the LayerBehaviour that is to receive the instance.  
```.cs
[LayerInstanceObject]
GameObject _obj;
```  
The type of this member and the type of `LoaderBehaviour.InstanceType` must be assignable.  
*Not supported for "custom implicit casts". Type.IsAssignableFrom` must be true.  
  
Open Layer's Inspector and find the target Loader.  
Specify the previously mentioned member in [Advanced Options > Receive Field].  
*Note that if the recipient's type is incorrect, it cannot be selected.  
![image](https://user-images.githubusercontent.com/33303650/196027701-1ba19768-2c3b-45de-a3c0-42dca9f7dd3e.png)  
You can now receive the result at the time of instance creation.  
  
It can also be received via function arguments.  
```.cs
[LayerInstanceObject]
private void OnInstantiatedGameObject(GameObject go)
{
  :
}
```  
In that case, specify the member function described above in [Advanced Options > On Instantiated].  
![image](https://user-images.githubusercontent.com/33303650/196027754-e26d6d43-68b3-4d6c-9085-55c923e1d08f.png)  
  
It is also possible to receive instances of `LoaderBehaviour` and its derived classes.  
```.cs
[LayerInstanceObject]
private void OnInstantiatedGameObject(ResourcesPrefabLoader loader)
{
  :
}
```
  
The same [LayersInstanceObjectAttribute] can be used to hook the destruction.  
Only `LoaderBehaviour` and its derived classes can be accepted.  
```.cs
[LayerInstanceObject]
private void OnDestroyedGameObject(ResourcesPrefabLoader loader)
{
  :
}
```  
In that case, specify the member function described above in [Advanced Options > On Destroyed].  
![image](https://user-images.githubusercontent.com/33303650/196027863-212f62b5-fab7-4099-a9f4-6133e6a92f41.png)
