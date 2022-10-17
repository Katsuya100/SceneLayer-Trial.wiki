Playモード中、想定通りのLoad状況になっているか確認することができます。  
Playモードで`SceneLayerController`コンポーネントをアタッチしているGameObjectのInspectorを開きます。  
![image](https://user-images.githubusercontent.com/33303650/196221904-f4def164-5af5-4ae0-ba66-5788f8638be0.png)  
LoadViewコンポーネントが生成されており、Loadステータスの確認ができます。  
ここで表示されているステータスは下記に記載します。  
  
| ステータス | 説明 |  
| --- | --- |  
| Loading | `LoaderBehaviour` の `Load` コールバックが実行中 |  
| Loaded | `LoaderBehaviour` の `Load` コールバックが完了しており、`InstantiateObject` コールバックが実行されていない状態。<br>また、 `DestroyObject` コールバック完了後もこのステータスになる。 |  
| Instantiating | `LoaderBehaviour` の `InstantiateObject` コールバックが実行中 |  
| Instantiated | `LoaderBehaviour` の `InstantiateObject` コールバックが完了 |  
| Destroying | `LoaderBehaviour` の `DestroyObject` コールバックが実行中 |  
| Unloading | `LoaderBehaviour` の `Unload` コールバックが実行中 |  
| LoadingDependencies | 依存先のLoaderのLoad処理中 |  
| InstantiatingDependencies | 依存先のLoaderのInstantiate処理中 |  
| DestroyingDependencies | 依存先のLoaderのDestroy処理中 |  
| UnloadingDependencies | 依存先のLoaderのUnload処理中 |  
| LoadingReverseDependencies | 依存元のLoaderのLoad処理中 |  
| InstantiatingReverseDependencies | 依存元のLoaderのInstantiate処理中 |  
| DestroyingReverseDependencies | 依存のLoaderのDestroy処理中 |  
| UnloadingReverseDependencies | 依存のLoaderのUnload処理中 |  