# Trial Version
## Method 1: Import remotely using the Unity Package Manager
If you have already set up a git environment, this is the recommended method.  
  
1. Start Unity.
2. Click [Window > Package Manager to open the Unity Package Manager.   
![image](https://user-images.githubusercontent.com/33303650/226091155-37121e54-7797-4ffc-9250-fa4a1b240cd0.png)
3. Click [+ > Add package from git URL...]  
![image](https://user-images.githubusercontent.com/33303650/226091218-481a5497-1b82-4cfc-9f4e-1403c12053fe.png)
4. Type `https://github.com/Katsuya100/SceneLayer-Trial.git?path=packages` and click [Add].  
![image](https://user-images.githubusercontent.com/33303650/226091295-16383dfe-3297-4bf5-90d5-f240d3cbf5ad.png)

## Method 2: Import from local using Unity Package Manager
If you want to keep the package locally, this is the recommended method.  
  
1. Download any version of `com.katuusagi.scenelayer.tgz` from [release](https://github.com/Katsuya100/SceneLayer-Trial/releases).
2. Place `com.katuusagi.scenelayer.tgz` in the Packages folder of UnityProject.  
![image](https://user-images.githubusercontent.com/33303650/226091401-f72f2d60-37fd-4034-a294-9f0f5d3bb9cc.png)
3. Start Unity.
4. Click [Window > Package Manager to open the Unity Package Manager.  
![image](https://user-images.githubusercontent.com/33303650/226091155-37121e54-7797-4ffc-9250-fa4a1b240cd0.png)
5. Click [+ > Add package from tarball...].  
![image](https://user-images.githubusercontent.com/33303650/226091467-bfb24aa8-e811-405b-b463-3028d1a330dd.png)
6. Open `com.katuusagi.scenelayer.tgz` in the Packages folder.

## Method 3: Import with .unitypackage
If you want to manage the contents of a Package under Assets, for example, this is useful if you do not want to use the Unity Package Manager for some reason.  
  
1. Download any version of `Katuusagi.SceneLayer.unitypackage` from [release](https://github.com/Katsuya100/SceneLayer-Trial/releases).
2. Select [Assets > Import Package > Custom Package...].  
![image](https://user-images.githubusercontent.com/33303650/226091673-82c144ff-6bb4-4edd-a334-5654cf472e51.png)
3. Open `Katuusagi.SceneLayer.unitypackage.  
4. Click [Import].  
![image](https://user-images.githubusercontent.com/33303650/226091779-31df1133-812f-4e19-834a-224f6e2eb6e9.png)

# Production Version
AssetStore application planned.

# Sample
## Method 1: Download sample projects
1. Download any version of `SceneLayerSample.zip` from [release](https://github.com/Katsuya100/SceneLayer-Trial/releases).
2. Unzip `SceneLayerSample.zip` and open it in Unity.

## Method 2: Installation from Unity Package Manager
You can import samples on the Unity Package Manager only if you installed the package from the Unity Package Manager.

1. Open the Unity Package Manager and select the imported SceneLayer package.  
2. Install samples of your choice from Samples.  
![image](https://user-images.githubusercontent.com/33303650/226092328-5f2f24ba-d304-49e7-a81d-4f08d5d4066f.png)