# 概要
プリセットされたBehaviourを一覧で解説します。  
これらのBehaviourはプロジェクトによっては使う必要がないかもしれませんが  
SceneLayerの使い始めの学習用途では十分な機能を持っているかと思います。

# LayerBehaviour
## LayerBehaviour

# TransitionBehaviour
## Trigger 
トリガー文字列の発行を起点にした`Transition`です。  
AnimatorのTriggerのような挙動を行います。  
  
SceneLayerEditorでTriggerの`Transition`を選択し  
Inspectorからパラメーターを指定します。  
![image](https://user-images.githubusercontent.com/33303650/196198183-fb96f341-9cbb-420a-ac14-9dfc8bfc1a1c.png)
  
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
バックキーを押下すると実行される `Transition` です。  
![image](https://user-images.githubusercontent.com/33303650/196199238-782f9767-13a2-4741-a97c-0252966d489b.png)

# LoaderBehaviour
## SceneLoader
## ResourcesPrefabLoader