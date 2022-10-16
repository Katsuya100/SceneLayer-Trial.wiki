Layer間のTransitionに乗せてデータを転送する方法について紹介します。  
まず、データを受け渡したい `Layer` 同士を `Transition` でつなぎます。  
![image](https://user-images.githubusercontent.com/33303650/196023697-b9df4d7b-8158-415a-9aad-558199f4a808.png)

Layerは `LayerBehaviour` をカスタムしておきます。  
![image](https://user-images.githubusercontent.com/33303650/196023822-0080b4d3-b682-485d-b52f-2aa44301a235.png)

データを送信するLayerBehaviourのメンバに `LayerOutputAttribute` を設定します。  
```.cs
[LayerOutput]
int _output;
```
  
データを受信するLayerBehaviourのメンバに `LayerInputAttribute` を設定します。  
```.cs
[LayerInput]
int _input;
```
  
`Transition` を選択しインスペクターを開きます。  
[Out/In Mapping]を開くと、値のマッピングメニューが表示されます。  
![image](https://user-images.githubusercontent.com/33303650/196023870-0400b475-a131-445e-9044-6a6631822ff3.png)  

左側(Output)の端子をクリックし、右側(Input)の端子に繋ぎます。  
![image](https://user-images.githubusercontent.com/33303650/196023889-cf5ae5bb-97d3-4243-b0a4-f3190bef44d4.png)  

すると、Transition実行時に自動的に_outputの値が_inputに転送されるようになります。  