LoaderでLoadしたデータをLayerで受け取る方法について解説します。

データを受信するLayerBehaviourのメンバに [LayerInstanceObjectAttribute] を設定します。  
```.cs
[LayerInstanceObject]
GameObject _obj;
```  
このメンバの型と `LoaderBehaviour.InstanceType` の型は代入可能である必要があります。  
※「カスタムした暗黙的キャスト」には非対応です。 `Type.IsAssignableFrom` がtrueでなければなりません。  
  
LayerのInspectorを開き、対象のLoaderを見つけます。  
[Advanced Options > Receive Field]に、先述したメンバを指定します。  
※受け取り側の型が間違っている場合、選択できないので注意。  
  
また、関数の引数経由で受け取ることも可能です。  
```.cs
[LayerInstanceObject]
private void OnInstantiatedGameObject(GameObject go)
{
  :
}
```  
その場合、 [Advanced Options > On Instantiated]に、先述したメンバ関数を指定します。  
  
`LoaderBehaviour` やその派生クラスのインスタンスを受け取ることも可能です。  
```.cs
[LayerInstanceObject]
private void OnInstantiatedGameObject(CustomLoader loader)
{
  :
}
```
  
破棄時も同じ[LayerInstanceObjectAttribute] を指定することでフックできます。  
こちらは、 `LoaderBehaviour` やその派生クラスのみ受け取ることができます。  
```.cs
[LayerInstanceObject]
private void OnDestroyedGameObject(CustomLoader loader)
{
  :
}
```  
その場合、 [Advanced Options > On Destroyed]に、先述したメンバ関数を指定します。  