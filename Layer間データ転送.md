データを送信するLayerBehaviourのメンバに `LayerOutputAttribute` を設定する。  
```.cs
[LayerOutput]
int _output;
```
  
データを受信するLayerBehaviourのメンバに `LayerInputAttribute` を設定する。  
```.cs
[LayerInput]
int _input;
```
  
2つのLayer間をTransitionで繋ぎ、Transitionのインスペクターを開く。  
[Out/In Mapping]を開くと、値のマッピングメニューが表示される。  
左側(Output)の端子をクリックし、右側(Input)の端子に繋ぐ。  
すると、Transition実行時に自動的に値が転送される。  