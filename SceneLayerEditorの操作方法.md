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
![image](https://user-images.githubusercontent.com/33303650/197382662-e0e2b055-03f0-40d6-bb4b-0b3c2f3ed3e3.png)
  
# Layerの作成  
`Layer` とは、画面表示の単位のことを指します。  
  
1. SceneLayerEditorの何も配置されていない場所で[右クリック > Add Layer]を選択。  
![image](https://user-images.githubusercontent.com/33303650/197382788-f96cf006-11a0-48ee-84c2-0ec46b0a223f.png)
2. ノードが生成される。  
![image](https://user-images.githubusercontent.com/33303650/197382817-4e5baa3e-b9dc-4d3f-ba0e-6c6db2c21e42.png)

このノードを`Layer`と呼びます。  
`Layer`を作成すると、Layerの実体となるScriptableObjectが生成されます。

## Layerの編集
![image](https://user-images.githubusercontent.com/33303650/197382898-00f0356a-f579-45f6-a59e-dd29a2b7301b.png)  
LayerをクリックするとProject上の実態が選択され、Inspector上に編集画面が表示されます。

|  プロパティ  |  説明  |
|  --  |  --  |
|BeheviourType|Layerの型を指定する。<br>カスタムしたスクリプトを指定できる。<br>([[Behaviourをカスタムする]]を参照。)|
|Name|Layerの名前を指定する|
|PreviewLayer|Layerをプレビューする。<br>製品版専用機能。<br>([[Layerのプレビュー]])|
|+|Loaderを追加する。<br>[Loaderの作成](#Loaderの作成)を参照。|


## 子Layerの作成
Layerをダブルクリックすると子レイヤーの作成が行われます。  
SceneLayerEditorの上部のバーから親レイヤーの編集画面に戻れます。  
![image](https://user-images.githubusercontent.com/33303650/197382843-a1183ae3-d4dd-4bd5-8f08-f51358473f61.png)
  
# Transitionの作成  
Transitionとは画面遷移を指す。  
  
1. SceneLayerEditorのLayer上で[右クリック > Create Transition]を選択。  
2. 他のLayerを選択  
3. Layer間が矢印で結ばれる。  
これをTransitionと呼ぶ。  
  
# Loaderの作成  
Loaderとはアセットをロードする機能を指す。  
  
1. SceneLayerEditorのLayerを選択。  
2. Inspector上の[+]ボタンを選択  
3. Inspector上に項目が増える。  
これをLoaderと呼ぶ。  