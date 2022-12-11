This section describes how to extend the inspector of `LayerBehviour`, `TransitionBehaviour` and `LoaderBehaviour`.  
Only the properties of each Behaviour can be extended.  
We will support the editor part on the system in the future upon request.  

## Inspector Class
|  Class  |  Corresponding Behaviour  |
|  --  |  --  |
|  LayerInspector  | LayerBehaviour |
|  TransitionInspector  | TransitionBehaviour |
|  LoaderInspector  | LoaderBehaviour |

## Steps
1. Select [Right-click > Create > SceneLayer] on the Project view. 
2. Select the inspector class you wish to create.  
![image](https://user-images.githubusercontent.com/33303650/197378803-febd5412-7890-4c43-9b68-7abf66cd26f8.png)  
3. Enter the name of the editor script (Example:`TitleEditor`)  
![image](https://user-images.githubusercontent.com/33303650/197378971-59b37722-c928-4ffe-bb73-00fbd1dbc883.png)  
3. Fill in the `CustomEditor` argument with the derived type of the Behaviour you wish to edit. (Example:`Title`) 
```
[CustomEditor(typeof(Title), true)]
public class TitleEditor : LayerInspector
```
4. Override the `OnPropertyInspectorGUI` function and write the editor extension.

## Note
Extending `UnityEditor.Editor` by direct inheritance may lead to problems.  
Also, be careful not to use `OnInspectorGUI`.