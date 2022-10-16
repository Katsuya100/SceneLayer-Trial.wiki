Prefab/Scene/ScriptableObjectのインスタンスを跨いで参照を持ちたい場合、  
下記のように記載する。  
```.cs
[SerializeField]
CrossReference<GameObject> _go;
```  
インスペクターからオブジェクトを挿入すると  
自動的に、 `CrossReferenceRegister` コンポーネントが生成され、  
インスタンスが登録される。  
実行すると対象のオブジェクトのインスタンス化以降に、オブジェクト参照を取得できるようになる。  
シーンのGameObjectを参照している場合、Inspector上ではシーンの参照とGlobalObjectIDが表示される。

## ScriptableObjectの場合の注意点  
ScriptableObjectをCrossReferenceに登録する場合、下記のように、メンバを設定しておく必要がある  
```SubScriptableObject.cs
[SerializeField]
CrossReferenceRegisterObject _crossReferenceRegister;
```  
その後、対象ScriptableObjectのInspectorを開き、  
[Register]ボタンをクリックしておく。 