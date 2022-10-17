### SceneLayerプロジェクトの作成  
1. Assets以下の好きな場所にフォルダを作成  
2. フォルダ名は自由につけて良い。  
`SceneLayerProject` など。  
3. 作成したフォルダを[右クリック > Create > SceneLayer > Project]を選択  
  
このフォルダがSceneLayerのプロジェクトフォルダになる。  
  
### ランタイム準備  
1. Hierarchy上で[右クリック > Create Empty]  
2. 作成したGameObjectをクリック  
3. Inspector上で[Add Component > Scene Layer Controller]を選択。  
4. Entryに `[SceneLayerプロジェクトフォルダ]/Runtime/Entry` をドラッグ＆ドロップ。  
5. シーンを保存する。  
  
### SceneLayerEditorの開き方  
1. `[SceneLayerプロジェクトフォルダ]/Editor/SceneLayerProject` を選択。  
2. Inspectorから `Open Scene Layer Editor` を選択。  
3. SceneLayerEditorが開く。  
  
### Layerの作成  
Layerとは、画面表示の単位のことを指す。  
  
1. SceneLayerEditorの何も配置されていない場所で[右クリック > Add Layer]を選択。  
2. ノードが生成される。  
これをLayerと呼ぶ。  
  
Layerをダブルクリックすると子レイヤーの作成が行われる。  
SceneLayerEditorの上部のバーから親レイヤーの編集画面に戻れる。  
  
### Transitionの作成  
Transitionとは画面遷移を指す。  
  
1. SceneLayerEditorのLayer上で[右クリック > Create Transition]を選択。  
2. 他のLayerを選択  
3. Layer間が矢印で結ばれる。  
これをTransitionと呼ぶ。  
  
### Loaderの作成  
Loaderとはアセットをロードする機能を指す。  
  
1. SceneLayerEditorのLayerを選択。  
2. Inspector上の[+]ボタンを選択  
3. Inspector上に項目が増える。  
これをLoaderと呼ぶ。  