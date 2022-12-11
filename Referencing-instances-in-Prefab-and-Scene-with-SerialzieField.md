If you want to have references across Prefab/Scene/ScriptableObject instances, use the `CrossReference` class.  
This technique is also useful when you want to have a reference to a Prefab instance that you plan to load into a Layer.   

```SampleBehaviour.cs
[SerializeField]
CrossReference<GameObject> _go;
```  

It will then appear like this on the inspector.  
![image](https://user-images.githubusercontent.com/33303650/196022255-8059938a-4e6c-4797-bbf3-da33fb581067.png)  

Inserting an object into this field automatically creates a `CrossReferenceRegister` component and registers the instance.  
![image](https://user-images.githubusercontent.com/33303650/196021824-91454361-a053-4879-bc47-c81a2d77cab3.png)  

When executed, the object reference can be obtained after instantiation of the target object.  

## Note
If a scene's GameObject is referenced and the corresponding scene is not open,
the scene reference and GlobalObjectID will be displayed in the Inspector.  
![image](https://user-images.githubusercontent.com/33303650/196022299-0b6e5c36-cf44-49fd-9887-0c88c7ae93d6.png)  

## ScriptableObjectの場合  
When registering a ScriptableObject with CrossReference, the member must be set as follows.  
```SampleScriptableObject.cs
[SerializeField]
CrossReferenceRegisterObject _crossReferenceRegister;
```  
Then, open the Inspector of the target ScriptableObject and click on the [Register] button.   
![image](https://user-images.githubusercontent.com/33303650/196022138-e272690d-662a-4aa0-ae49-692bc1a0f1bc.png)  
This will ensure that references are automatically allocated when the ScriptableObject is loaded.  