## 概要
SceneLayerシステムは、  
ゲーム全体のシーン/遷移管理を俯瞰するシステムです。  
エディタ上ではノードベースで画面遷移を管理しているため  
可視性が高く見通しの良いゲーム開発が可能になります。  
また、編集も容易です。  

![Animation](https://user-images.githubusercontent.com/33303650/207226916-3e88f6a8-f0b2-4473-801d-a52a1383bc58.gif)

ランタイム上ではシーンのメタ情報や遷移情報を常にオンメモリで保持しています。  
そのため、シーン間の情報伝達が容易になります。  
シーンやGameObjectそのものは必要になったときにLoadできるため、省メモリな実装が可能です。  
加えてPreloadやLazyLoadにも対応しており、Loadのコストも必要最小限になります。  
  
このシステムを構成するデータは大きく3種類に分かれています。
  
一画面の単位である `Layer`  
遷移単位である `Transition`  
ロード処理を実装する `Loader`  
  
それぞれがBehaviourになっており、  
overrideすることで高いカスタム性を発揮します。  
  
## 利用条項
**SceneLayer体験版** は下記の条項に従い利用してください。

### やっていいこと

- 無償でのSceneLayer体験版の利用。
- 商用でのSceneLayer体験版の利用。
- SceneLayer体験版を使って作ったソースコードの公開。
- SceneLayer体験版を使って作ったソフトウェアの公開。
- プロジェクトメンバー内でのSceneLayer体験版パッケージの共有。

### やってはいけないこと

- 「やっていいこと」に含まれないすべての二次配布
- SceneLayer体験版に含まれるソースコードの改造/変更。
- 左上に表示される表記 **[Thanks for using "SceneLayer Trial Version"!]** を消す/隠す行為。
- 他の人がSceneLayer体験版を使って作ったソフトウェアやソースコードを権利者の許可なしに公開すること。
- 意図を問わず、自身の成果物を、開発者Katuusagi(Katsuya100)によるオフィシャルなものであるかのように誤認させること。
- 意図を問わず、差別的、宗教的、政治的用途での利用。
- 意図を問わず、人を不快にさせる用途での利用。
- 意図を問わず、Katuusagi(Katsuya100)を貶めるような利用。

**SceneLayer製品版** はAssetStore上のライセンス規約に準拠します。
  
## ページ一覧
### 基本
- [[クイックスタート]]
- [[インストール方法]]*
- [[SceneLayerEditorの操作方法]]
- [[プリセットされたBehaviour]]
- [[Behaviourをカスタムする]]
- [[シーケンスイベント]]
- [[システム内の処理の実行順序]]
- [APIリファレンス](https://github.com/Katsuya100/SceneLayer-Trial/releases)
- [サンプル](https://github.com/Katsuya100/SceneLayer-Trial/releases)

### 応用
- [[PrefabやScene内のインスタンスをSerialzieFieldで参照する]]
- [[Layer間データ転送]]
- [[LoaderのインスタンスイベントをLayerで受け取る]]
- [[Loaderの処理の開始、待機のタイミングを指定する]]
- [[プリロード]]
- [[Load順序の制御]]

### エディタ
- [[デフォルトのBehaviourを変更する]]
- [[インスペクタ拡張]]
- [[Loadステータスの確認]]

### 製品版の機能
- [[コールバックをasyncで実装する|コールバックをasyncで実装する(製品版のみ)]]
- [[Entry Sceneを即座に開く|Entry Sceneを即座に開く(製品版のみ)]]
- [[Layerのプレビュー|Layerのプレビュー(製品版のみ)]]
- [[体験版から製品版、製品版から体験版に移行する]]

### その他
- [[アセットが破損した時]]
- [[よくある質問]]
