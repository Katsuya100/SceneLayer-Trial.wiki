Prefab/Scene/ScriptableObjectのインスタンスを跨いで参照を持ちたい場合、`CrossReference` クラスを利用する。  
```SampleBehaviour.cs
[SerializeField]
CrossReference<GameObject> _go;
```  

すると、インスペクター上ではこのように表示される。  
![image](https://user-images.githubusercontent.com/33303650/196022004-62df90f2-f869-4895-8e95-a433f52e3474.png)  

このフィールドにオブジェクトを挿入すると  
自動的に、 `CrossReferenceRegister` コンポーネントが生成され、  
インスタンスが登録される。  
![image](https://user-images.githubusercontent.com/33303650/196021824-91454361-a053-4879-bc47-c81a2d77cab3.png)  

実行すると対象のオブジェクトのインスタンス化以降に、オブジェクト参照を取得できるようになる。  
シーンのGameObjectを参照している場合、Inspector上ではシーンの参照とGlobalObjectIDが表示される。  
![image](https://user-images.githubusercontent.com/33303650/196022046-a1a27ce0-730b-491a-a8bd-28648bff81f3.png)  

## ScriptableObjectの場合の注意点  
ScriptableObjectをCrossReferenceに登録する場合、下記のように、メンバを設定しておく必要がある  
```SampleScriptableObject.cs
[SerializeField]
CrossReferenceRegisterObject _crossReferenceRegister;
```  
その後、対象ScriptableObjectのInspectorを開き、  
[Register]ボタンをクリックしておく。   
![image](https://user-images.githubusercontent.com/33303650/196022138-e272690d-662a-4aa0-ae49-692bc1a0f1bc.png)
