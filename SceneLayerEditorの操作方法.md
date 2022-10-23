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
  
# Layer  
`Layer` とは、一画面の単位のことを指します。  
一画面内のゲームシステムや、オブジェクト管理を主な役割としています。  
また、[[Layerをカスタムすれば|Behaviourをカスタムする]]ゲームコードの実装が可能になります。    
  
## Layerの作成
1. SceneLayerEditorの何も配置されていない場所で[右クリック > Add Layer]を選択。  
![image](https://user-images.githubusercontent.com/33303650/197382788-f96cf006-11a0-48ee-84c2-0ec46b0a223f.png)
2. ノードが生成される。  
![image](https://user-images.githubusercontent.com/33303650/197382817-4e5baa3e-b9dc-4d3f-ba0e-6c6db2c21e42.png)

このノードが`Layer`です。  
`Layer`を作成すると、実体となるScriptableObjectがProject上に作成されます。

## Layerの編集
![image](https://user-images.githubusercontent.com/33303650/197382898-00f0356a-f579-45f6-a59e-dd29a2b7301b.png)  
LayerをクリックするとProject上の実態が選択され、Inspector上に編集画面が表示されます。

|  パラメーター  |  説明  |
|  --  |  --  |
|Active|Layerの有効状態。<br>チェックを外すと無効なLayerになる。|
|BeheviourType|Layerの型を指定する。<br>カスタムしたスクリプトを指定できる。<br>([[Behaviourをカスタムする]]を参照。)|
|Name|Layerの名前を指定する|
|PreviewLayer|Layerをプレビューする。<br>製品版専用機能。<br>([[Layerのプレビュー(製品版のみ)]]を参照。)|
|+|Loaderを追加する。<br>画面上にオブジェクトを表示するにはLoaderを使う。<br>([Loaderの作成](#Loaderの作成)を参照。)|

## 子Layerの作成
Layerをダブルクリックすると子レイヤーの作成が行われます。  
SceneLayerEditorの上部のバーから親レイヤーの編集画面に戻れます。  
![image](https://user-images.githubusercontent.com/33303650/197382843-a1183ae3-d4dd-4bd5-8f08-f51358473f61.png)
  
# Transition 
`Transition`とは画面遷移を指します。  
`Transition`によって`Layer`と`Layer`をつなぐと、`Layer`間を遷移できるようになります。  
この機能によって、Hierarchyのオブジェクトを変更できます。  
  
## Transitionの作成
1. SceneLayerEditorのLayer上で[右クリック > Create Transition]を選択。  
![image](https://user-images.githubusercontent.com/33303650/197383270-ef2cb195-29a1-4984-aee1-1a48167eff7f.png)
2. 他のLayerを選択  
3. Layer間が矢印で結ばれる。  
![image](https://user-images.githubusercontent.com/33303650/197383291-1f34f462-55a4-4866-91f8-7e91caaa0913.png)  
  
この矢印をTransitionと呼びます。  
  
## Transitionの編集
![image](https://user-images.githubusercontent.com/33303650/197383774-74f4ed4d-d931-4965-902b-99267160f0cc.png)  
`Transition`をクリックするとProject上の実態が選択され、Inspector上に編集画面が表示されます。  

|  パラメーター  |  説明  |
|  --  |  --  |
|Active|Transitionの有効状態。<br>チェックを外すと無効なTransitionになる。|
|BeheviourType|Transitionの型を指定する。<br>カスタムしたスクリプトを指定できる。<br>([[Behaviourをカスタムする]]を参照。)|
|Out/In Mapping|Transitionを介してLayer間のデータ転送を設定できる。<br>([[Layer間データ転送]]を参照。)|
|+|同じ遷移元/遷移先を持つTransitionを作成する。|
|-|Transitionを削除する。|

`Trigger`などのプリセットされた`Transition`については[[プリセットされたBehaviour]]を参照してください。

## AnyからTransitionをつなぐと
![image](https://user-images.githubusercontent.com/33303650/197384260-147b0741-7c7f-4c1d-87a8-2fae436e87d7.png)  
`Any`から`Transition`をつなぐと、すべての`Layer`から遷移できるようになります。  
ただし`TransitionBehaviour`のScriptableObjectは1つしか生成されません。  
そのため、どのLayerから遷移しても、必ず同じ`Transition`を使用します。  

# Loader 
`Loader`とはアセットをLoadする機能を指します。  
Load、Instantiate、Destroy、Unloadを担当します。  

## Loaderの作成
1. SceneLayerEditorのLayerを選択。  
2. Inspector上の[+]ボタンを選択  
![image](https://user-images.githubusercontent.com/33303650/197384528-6e9bd2c6-a7d7-4fdc-bc3d-791911366aee.png)
3. Inspector上に項目が増える。  

ここで増えた項目を`Loader`と呼びます。  
`Loader`を作成すると、実体となるScriptableObjectがProject上に作成されます。

## Loaderの編集
![image](https://user-images.githubusercontent.com/33303650/197384476-a43575a7-0a40-4337-b434-1cd1926d141f.png)

|  パラメーター  |  説明  |
|  --  |  --  |
|BeheviourType|Loaderの型を指定する。<br>カスタムしたスクリプトを指定できる。<br>([[Behaviourをカスタムする]]を参照。)|
|Name|Loaderの名前を設定する。|
|Advanced Options|より高レベルな機能。|

`SceneLoader`などのプリセットされた`Loader`については[[プリセットされたBehaviour]]を参照してください。

### Advanced Options

![image](https://user-images.githubusercontent.com/33303650/197384691-ac9d0c0e-3829-4a89-b83f-1c3d5e948075.png)

|  パラメーター  |  説明  |
|  --  |  --  |
|Receive Field|Instantiateしたオブジェクトを渡す変数を指定できる。<br>([[PrefabやScene内のインスタンスをSerialzieFieldで参照する]]を参照。)|
|On Instantiated|Instantiateしたオブジェクトを渡す関数を指定できる。<br>([[PrefabやScene内のインスタンスをSerialzieFieldで参照する]]を参照。)|
|On Destroyed|Destroyした通知を渡す変数を指定できる。<br>([[PrefabやScene内のインスタンスをSerialzieFieldで参照する]]を参照。)|
|Load From|どのLayerでLoadを実行するかを指定できる。<br>指定されていないLayerに遷移した場合、Unloadされる。<br>([[プリロード]]を参照)|
|Load.Start|Loadを開始するタイミングをシーケンスイベントで指定する。<br>([[Loaderの処理の開始、待機のタイミングを指定する]]を参照。)|
|Load.Wait For Complete|Loadを待機するタイミングをシーケンスイベントで指定する。<br>([[Loaderの処理の開始、待機のタイミングを指定する]]を参照。)|
|Instantiate.Start|Instantiateを開始するタイミングをシーケンスイベントで指定する。<br>([[Loaderの処理の開始、待機のタイミングを指定する]]を参照。)|
|Instantiate.Wait For Complete|Instantiateを待機するタイミングをシーケンスイベントで指定する。<br>([[Loaderの処理の開始、待機のタイミングを指定する]]を参照。)|
|Destroy.Start|Destroyを開始するタイミングをシーケンスイベントで指定する。<br>([[Loaderの処理の開始、待機のタイミングを指定する]]を参照。)|
|Destroy.Wait For Complete|Destroyを待機するタイミングをシーケンスイベントで指定する。<br>([[Loaderの処理の開始、待機のタイミングを指定する]]を参照。)|
|Unload.Start|Unloadを開始するタイミングをシーケンスイベントで指定する。<br>([[Loaderの処理の開始、待機のタイミングを指定する]]を参照。)|
|Unload.Wait For Complete|Unloadを待機するタイミングをシーケンスイベントで指定する。<br>([[Loaderの処理の開始、待機のタイミングを指定する]]を参照。)|
|Dependence Loader|複数のLoaderがあるときに利用可能。<br>依存しているLoaderを指定できる。<br>依存を指定すると、依存先が完了するまでLoaderを待機させる。|
