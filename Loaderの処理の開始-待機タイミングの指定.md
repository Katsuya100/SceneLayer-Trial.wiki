Loaderの処理開始タイミングや待機タイミングを指定することができる。  
まず、LayerのInspectorからプリロードしたいLoaderを見つける。  
[Advanced Options] を開く。  
例えばLoad処理の開始タイミングであれば、[Load > Start] を変更する。  
例えばDestroy処理の待機タイミングであれば、[Load > Wait For Complete] を変更する。  
ここで選択できるタイミングは下記の4種類ある。  
※ただし、パラメーター状況に応じて選択できないものもある。  
  
| タイミング | 説明 |  
| ---- | ---- |  
| PreTransition | 遷移前。<br>前レイヤーからの退出開始時点。 |  
| Transition | 遷移中。<br>前レイヤーから退出完了時点。 |  
| PostTransition | 遷移後。<br>次レイヤーへの入場開始時点。 |  
| Lazy | 完了を待機しない。<br>LazyLoad等の処理に使用。 |  
  
Load開始/待機をPostTransition、Instantiate開始をTransition  
のように設定された場合など  
`InstantiateObject` コールバックまでに `Load` コールバックが実行されていない場合がある。  
その場合、FailSafeによって自動的に `Load` コールバックが呼び出される。  