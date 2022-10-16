LoaderでLoadしたデータをLayerで受け取る方法について解説します。

インスタンスを受け取りたいLayerBehaviourのメンバに [LayerInstanceObjectAttribute] を設定します。  
```.cs
[LayerInstanceObject]
GameObject _obj;
```  
このメンバの型と `LoaderBehaviour.InstanceType` の型は代入可能である必要があります。  
※「カスタムした暗黙的キャスト」には非対応です。 `Type.IsAssignableFrom` がtrueでなければなりません。  
  
LayerのInspectorを開き、対象のLoaderを見つけます。  
[Advanced Options > Receive Field]に、先述したメンバを指定します。  
※受け取り側の型が間違っている場合、選択できないので注意。  
![image](https://user-images.githubusercontent.com/33303650/196027701-1ba19768-2c3b-45de-a3c0-42dca9f7dd3e.png)  
これで、インスタンス生成時に結果を受け取ることができます。
  
また、関数の引数経由で受け取ることも可能です。  
```.cs
[LayerInstanceObject]
private void OnInstantiatedGameObject(GameObject go)
{
  :
}
```  
その場合、 [Advanced Options > On Instantiated]に、先述したメンバ関数を指定します。  
![image](https://user-images.githubusercontent.com/33303650/196027754-e26d6d43-68b3-4d6c-9085-55c923e1d08f.png)  
  
`LoaderBehaviour` やその派生クラスのインスタンスを受け取ることも可能です。  
```.cs
[LayerInstanceObject]
private void OnInstantiatedGameObject(ResourcesPrefabLoader loader)
{
  :
}
```
  
破棄時も同じ[LayerInstanceObjectAttribute] を指定することでフックできます。  
こちらは、 `LoaderBehaviour` やその派生クラスのみ受け取ることができます。  
```.cs
[LayerInstanceObject]
private void OnDestroyedGameObject(ResourcesPrefabLoader loader)
{
  :
}
```  
その場合、 [Advanced Options > On Destroyed]に、先述したメンバ関数を指定します。  
![image](https://user-images.githubusercontent.com/33303650/196027863-212f62b5-fab7-4099-a9f4-6133e6a92f41.png)
