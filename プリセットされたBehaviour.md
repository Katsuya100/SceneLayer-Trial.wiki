# 概要
プリセットされたBehaviourを一覧で解説します。  
これらのBehaviourはプロジェクトによっては使う必要がないかもしれませんが  
SceneLayerの使い始めの学習用途では十分な機能を持っているかと思います。

# LayerBehaviour
## LayerBehaviour
`Layer`の共通基底クラスです。  
アセットをLoadだけして、何もしない場合はこれを指定してください。  

# TransitionBehaviour
## Trigger 
トリガー文字列の発行を検知して`Transition`を実行します。  
AnimatorのTriggerのような挙動を行います。  
![image](https://user-images.githubusercontent.com/33303650/196198183-fb96f341-9cbb-420a-ac14-9dfc8bfc1a1c.png)
  
SceneLayerEditorでTriggerの`Transition`を選択し、Inspectorからパラメーターを指定できます。  
![image](https://user-images.githubusercontent.com/33303650/196200280-5d1f210c-082d-4caf-9db5-9d122effdae8.png)  
  
| パラメーター | 説明 |  
| -- | -- |
| Trigger | トリガー文字列を自由に指定する。<br>例：TitleTap |  
  
トリガー文字列は下記の記法で発行できます。  
```
Trigger.Set([トリガー文字列]);
```  

### TriggerButtonコンポーネント
![image](https://user-images.githubusercontent.com/33303650/196199042-9185b370-a4b2-4bea-bbd4-707bf1f60d6f.png)  
uGUIの `Button` コンポーネントと一緒に`Trigger Button`コンポーネントを追加すると、  
ボタン押下時に自動的に`Trigger.Set([トリガー文字列])`が実行されます。  
コードからの設定が面倒なときに便利です。  

## BackKey
バックキーの押下を検知して`Transition`を実行します。  
![image](https://user-images.githubusercontent.com/33303650/196199238-782f9767-13a2-4741-a97c-0252966d489b.png)  
パラメーターはありません。  

# LoaderBehaviour
## SceneLoader
BuildSettingsに登録されたシーンを`Load`します。  
![image](https://user-images.githubusercontent.com/33303650/196200499-19c671d9-22ec-4f1b-9076-d09acc7a75a1.png)  
SceneLayerEditorでSceneLoaderの設定された`Layer`を選択しInspectorからパラメーターを指定できます。  
![image](https://user-images.githubusercontent.com/33303650/196200721-cbdf4ca6-50a5-4e8d-969b-544f7e9af324.png)  

| パラメーター | 説明 |  
| -- | -- |
| Scene | シーン指定用プロパティ<br>ドラッグ&ドロップなどで表示したいシーンを指定する |  
| Is Active Scene | アクティブシーンにする場合は<br>チェックを入れる |

## ResourcesPrefabLoader
Resourcesフォルダ以下のPrefabをロードします。  
![image](https://user-images.githubusercontent.com/33303650/196201493-b94216fb-969d-4537-8d88-d8ea21629c8e.png)  
SceneLayerEditorで`ResourcePrefabLoader`の設定された`Layer`を選択しInspectorからパラメーターを指定できます。  

| パラメーター | 説明 |  
| -- | -- |
| Prefab | Prefab指定用プロパティ<br>ドラッグ&ドロップなどで表示したいPrefabを指定する。 |  
| Parent | 親にしたいGameObjectをドラッグ&ドロップで指定する。<br>CrossReferenceで参照しているため、シーンやPrefabを跨いで参照を保持できる。 |

※CrossReferenceについては[[こちら|PrefabやScene内のインスタンスをSerialzieFieldで参照する]]。
  