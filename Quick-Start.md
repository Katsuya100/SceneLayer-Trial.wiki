# Summary
Here is a simple introduction for those new to `SceneLayer`.  
The goal of the quick start is to be able to transition from the title to another scene in Play mode.

# Steps
## Create SceneLayerProject
1. Create a folder anywhere on Project.  
2. Decide on a folder name.(Example：`SceneLayerProject`)  
![image](https://user-images.githubusercontent.com/33303650/174470955-57e36766-97c5-450e-afc4-fcd497e44b0b.png)  
3. Select [Right-click > Create > SceneLayer > Project] in the folder you created.  
![image](https://user-images.githubusercontent.com/33303650/174471006-e592246e-2afc-4386-a830-833b98435b7d.png)

## Edit SceneLayer
1. Select `SceneLayerProject/Editor/SceneLayerProject` on Project.  
![image](https://user-images.githubusercontent.com/33303650/174471066-d327bc7e-7edc-4f87-aede-7e8855987296.png)
2. Click the `Open Scene Layer Editor` button on the Inspector.  
![image](https://user-images.githubusercontent.com/33303650/174471112-a055e838-cf5e-4bbd-905e-3397f7a8b694.png)
3. SceneLayerEditor was opened.  
![image](https://user-images.githubusercontent.com/33303650/174471986-915548f3-3035-45a1-bca0-12529e71a1a9.png)

## Create transition diagrams
1. Select [Right-click > Add Layer] on the SceneLayerEditor.  
![image](https://user-images.githubusercontent.com/33303650/174471325-c54ca3a4-de55-4593-9afe-d86820db150d.png)
2. `Layer` was created.  
![image](https://user-images.githubusercontent.com/33303650/174471351-712fae19-65dd-42d3-a7b0-d9e319bfb743.png)
3. Click on the `Layer` created and give it any name on Inspector.  
Here, we use `Title` as an example.  
![image](https://user-images.githubusercontent.com/33303650/207040546-6d69c93e-d150-41b7-835b-f8d72d090288.png)  
4. Follow the same procedure to create another `Layer` and give it an arbitrary name on Inspector.  
Here we use `ScreenSample` as an example.  
![image](https://user-images.githubusercontent.com/33303650/207040834-cc60b1bd-f971-4497-8071-8a73b0e91190.png)
5. Select [Right-click > Create Transition] on the `Title` Layer.  
![image](https://user-images.githubusercontent.com/33303650/207041040-90143f0f-7670-4a0b-9999-53f53d87b387.png)
6. Click on `ScreenSample` Layer to connect `Transiton`.   
![image](https://user-images.githubusercontent.com/33303650/207041324-4cd59a29-a4ad-4914-afe0-2767f7a244f2.png)
7. Click on the `Transition` created in step 6 and enter `Tap` in the `Trigger` property on Inspector.  
![image](https://user-images.githubusercontent.com/33303650/207041714-96752df9-a09f-442a-bf2b-2f54b80011b6.png)

## Create Scene
1. Create two arbitrary scenes.  
Here we use `Title.unity` `ScreenSample.unity` as an example.  
![image](https://user-images.githubusercontent.com/33303650/174471426-c5633d92-0e84-4a7b-9f06-41e14e09bc1a.png)
2. Place uGUI buttons on the Hierarchy of `Title.unity`.  
![image](https://user-images.githubusercontent.com/33303650/207042534-633e5749-7da3-4472-acd4-1f3b53410d1f.png)
3. Add a `TriggerButton` component to a GameObject that has a `Button` component.  
![image](https://user-images.githubusercontent.com/33303650/207042849-20da0466-1a1f-4e02-81b9-073ff6c87621.png)
4. Enter `Tap` in the `Trigger` property.  
![image](https://user-images.githubusercontent.com/33303650/207043171-f98525c4-7027-4094-ac8e-c79667df782e.png)
5. Put a Renderer in `ScreenSample.unity` for clarity.  
![image](https://user-images.githubusercontent.com/33303650/174471855-9a777d65-73b2-4792-9d47-2acdee83350e.png)  
6. Add `Title.unity` `ScreenSample.unity` in BuildSettings. 
![image](https://user-images.githubusercontent.com/33303650/207044387-448e8e8b-abd0-405d-997b-a0f7cd9aab74.png)

## Load Scene
1. Click on `Title` Layer on the `Scene Layer Editor`.
2. Click [+] on Inspector to create a `SceneLoader`.  
![image](https://user-images.githubusercontent.com/33303650/207044675-a0fe5a17-7ed7-426f-b967-86e89c73c780.png)
3. Specify `Title.unity` for the `Scene` property.  
![image](https://user-images.githubusercontent.com/33303650/207044766-49802ee6-c970-4fed-8530-1b9d395157c8.png)
4. Specify `ScreenSample.unity` for the `ScreenSample` Layer as well.  
![image](https://user-images.githubusercontent.com/33303650/207044821-956e89b9-5155-4c93-a93b-86797c144c28.png)

## Runtime Initialization
1. Create a startup scene.  
Here we use `Root.unity` as an example.  
![image](https://user-images.githubusercontent.com/33303650/174472262-832e2a09-3912-48a3-a38b-0575a7baa137.png)
2. Open `Root.unity`, create a GameObject and give it an arbitrary name. (Example: SceneLayerController)  
![image](https://user-images.githubusercontent.com/33303650/174472323-fb24b531-3774-4549-93a0-825b3656eed0.png)
3. Add a `SceneLayerController` component to the GameObject you created.  
![image](https://user-images.githubusercontent.com/33303650/174472418-585087d8-06f4-41bd-b98b-b2a31f72f2e7.png)
4. Add `SceneLayerProject/Runtime/Entry` to Entry on Inspector.  
![image](https://user-images.githubusercontent.com/33303650/174472485-597666c5-ff7d-4fa6-91d1-0439fe542d33.png)

## Playmode Test
Put `Root.unity` in Play mode and you will see that the `Title.unity` you just created is loaded.  
Click the `Tap` button to transition from `Title.unity` to `ScreenSample.unity`.  
![Animation2](https://user-images.githubusercontent.com/33303650/207046204-173d9a8e-5639-486d-912f-f69a42ea91eb.gif)  

From here, various scene changes can be realized by creating `Layers` and `Transitions`.  
![Animation](https://user-images.githubusercontent.com/33303650/207226916-3e88f6a8-f0b2-4473-801d-a52a1383bc58.gif)  

For more detailed operations, see [[How to operate SceneLayerEditor]].  