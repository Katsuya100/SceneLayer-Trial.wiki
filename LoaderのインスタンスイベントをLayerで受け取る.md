データを受信するLayerBehaviourのメンバに [LayerInstanceObjectAttribute] を設定する。  
```.cs
[LayerInstanceObject]
GameObject _obj;
```  
このメンバの型と `LoaderBehaviour.InstanceType` の型は代入可能である必要がある。  
※「カスタムした暗黙的キャスト」には非対応。 `Type.IsAssignableFrom` がtrueでなければならない。  
  
LayerのInspectorを開き、対象のLoaderを見つける。  
[Advanced Options > Receive Field]に、先述したメンバを指定する。  
※受け取り側の型が間違っている場合、選択できないので注意。  
  
また、関数の引数経由で受け取ることも可能。  
```.cs
[LayerInstanceObject]
private void OnInstantiatedGameObject(GameObject go)
{
  :
}
```  
その場合、 [Advanced Options > On Instantiated]に、先述したメンバ関数を指定する。  
  
`LoaderBehaviour` やその派生クラスのインスタンスを受け取ることも可能。  
```.cs
[LayerInstanceObject]
private void OnInstantiatedGameObject(CustomLoader loader)
{
  :
}
```
  
破棄時も同じ[LayerInstanceObjectAttribute] を指定することでフックできる。  
こちらは、 `LoaderBehaviour` やその派生クラスのみ受け取ることができる。  
```.cs
[LayerInstanceObject]
private void OnDestroyedGameObject(CustomLoader loader)
{
  :
}
```  
その場合、 [Advanced Options > On Destroyed]に、先述したメンバ関数を指定する。  