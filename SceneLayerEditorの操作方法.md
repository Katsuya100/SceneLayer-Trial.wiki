# SceneLayerプロジェクトの作成
SceneLayerを使うためには、まずエディタ上でセットアップを行います。  
このセットアップでは`SceneLayerプロジェクト`というプロジェクトディレクトリを作成します。  

## 手順
1. Assets以下の好きな場所にフォルダを作成。フォルダ名は自由につける。  (例: `SceneLayerProject` など。)  
![image](https://user-images.githubusercontent.com/33303650/197381836-aaec9756-6f30-494b-93a0-310596b4858d.png)
2. 作成したフォルダを[右クリック > Create > SceneLayer > Project]を選択  
![image](https://user-images.githubusercontent.com/33303650/197381911-eaee7ed7-c589-405c-baf4-c3befc6e6330.png)  

このフォルダがSceneLayerのプロジェクトフォルダになります。  
  
# ランタイム準備
ランタイムで、SceneLayerを使うためのセットアップを行います。  
このセットアップでは初回起動シーンにコントローラーを配置します。  

## 手順
1. 初回起動シーンを作成する。(例:`GameSample.unity`)
2. Hierarchy上で[右クリック > Create Empty]
3. 作成したGameObjectをクリック
4. Inspector上で[Add Component > Scene Layer Controller]を選択。  
![image](https://user-images.githubusercontent.com/33303650/197382198-f851676e-118a-4ae7-982e-13be8285a92a.png)
5. Entryプロパティに `[SceneLayerプロジェクトフォルダ]/Runtime/Entry` をドラッグ＆ドロップ。  
![image](https://user-images.githubusercontent.com/33303650/197382386-16a51c3d-3d21-46f2-a7a6-622f2254455c.png)  
![image](https://user-images.githubusercontent.com/33303650/197382242-33643300-e6d1-4314-9290-c1b3f918a727.png)  
6. シーンを保存する。  
  
# SceneLayerEditorの開き方
SceneLayerのシーン遷移を組むためにはScene Layer Editorを使用します。
下記の手順を踏むことでScene Layer Editorを開くことができます。

## 手順
1. `[SceneLayerプロジェクトフォルダ]/Editor/SceneLayerProject` を選択。  
![image](https://user-images.githubusercontent.com/33303650/197382452-7cf78a9f-44a2-4d14-9fd5-01996ad1b2b8.png)  
2. Inspectorから `Open Scene Layer Editor` を選択。  
![image](https://user-images.githubusercontent.com/33303650/197382439-36f60ecc-886d-454c-ab98-bcca01ae8cac.png)  
3. SceneLayerEditorが開く。  
![image](https://user-images.githubusercontent.com/33303650/197382494-e7bb28ed-2659-4e44-ab28-9b93f84ac389.png)  
  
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