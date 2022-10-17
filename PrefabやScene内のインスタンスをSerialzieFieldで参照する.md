Prefab/Scene/ScriptableObjectのインスタンスを跨いで参照を持ちたい場合、`CrossReference` クラスを利用します。  
この手法は、ロードする予定のPrefabのインスタンスを、Layerに参照させる際にも有効です。  

```SampleBehaviour.cs
[SerializeField]
CrossReference<GameObject> _go;
```  

すると、インスペクター上ではこのように表示されます。  
![image](https://user-images.githubusercontent.com/33303650/196022255-8059938a-4e6c-4797-bbf3-da33fb581067.png)  

このフィールドにオブジェクトを挿入すると  
自動的に、 `CrossReferenceRegister` コンポーネントが生成され、  
インスタンスが登録されます。  
![image](https://user-images.githubusercontent.com/33303650/196021824-91454361-a053-4879-bc47-c81a2d77cab3.png)  

実行すると対象のオブジェクトのインスタンス化以降に、オブジェクト参照を取得できるようになります。  

## 注意点
シーンのGameObjectを参照しており、また該当のシーンが開かれていない場合、Inspector上ではシーンの参照とGlobalObjectIDが表示されます。  
![image](https://user-images.githubusercontent.com/33303650/196022299-0b6e5c36-cf44-49fd-9887-0c88c7ae93d6.png)  

## ScriptableObjectの場合  
ScriptableObjectをCrossReferenceに登録する場合、下記のように、メンバを設定しておく必要があります。  
```SampleScriptableObject.cs
[SerializeField]
CrossReferenceRegisterObject _crossReferenceRegister;
```  
その後、対象ScriptableObjectのInspectorを開き、  
[Register]ボタンをクリックしておきます。   
![image](https://user-images.githubusercontent.com/33303650/196022138-e272690d-662a-4aa0-ae49-692bc1a0f1bc.png)  
これで、ScriptableObjectがロードされたときに、自動的に参照が確保されるようになります。  