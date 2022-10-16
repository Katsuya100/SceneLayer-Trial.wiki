## Prefab/Scene内のインスタンスをSerialzieFieldで参照する  
Prefab/Scene/ScriptableObjectのインスタンスを跨いで参照を持ちたい場合、  
下記のように記載する。  
```.cs
[SerializeField]
CrossReference<GameObject> _go;
```  
インスペクターからオブジェクトを挿入すると  
自動的に、 `CrossReferenceRegister` コンポーネントが生成され、  
インスタンスが登録される。  
実行すると対象のオブジェクトのインスタンス化以降に、オブジェクト参照を取得できるようになる。  
シーンのGameObjectを参照している場合、Inspector上ではシーンの参照とGlobalObjectIDが表示される。  
  
### ScriptableObjectの場合の注意点  
ScriptableObjectをCrossReferenceに登録する場合、下記のように、メンバを設定しておく必要がある  
```SubScriptableObject.cs
[SerializeField]
CrossReferenceRegisterObject _crossReferenceRegister;
```  
その後、対象ScriptableObjectのInspectorを開き、  
[Register]ボタンをクリックしておく。  
  
## LoaderのインスタンスイベントをLayerで受け取る  
データを受信するLayerBehaviourのメンバに [LayerInstanceObjectAttribute] を設定する。  
```.cs
[LayerInstanceObject]
GameObject _obj;
```  
このメンバの型と `LoaderBehaviour.InstanceType` の型は代入可能である必要がある。  
※「カスタムした暗黙的キャスト」には非対応。 `Type.IsAssignableFrom` がtrueでなければならない。  
  
LayerのInspectorを開き、対象のLoaderを見つける。  
[Advanced Options > Receive Field]に、先述したメンバを指定する。  
※受け取り側の型が間違っている場合、選択できないので注意。  
  
また、関数の引数経由で受け取ることも可能。  
```.cs
[LayerInstanceObject]
private void OnInstantiatedGameObject(GameObject go)
{
  :
}
```  
その場合、 [Advanced Options > On Instantiated]に、先述したメンバ関数を指定する。  
  
`LoaderBehaviour` やその派生クラスのインスタンスを受け取ることも可能。  
```.cs
[LayerInstanceObject]
private void OnInstantiatedGameObject(CustomLoader loader)
{
  :
}
```
  
破棄時も同じ[LayerInstanceObjectAttribute] を指定することでフックできる。  
こちらは、 `LoaderBehaviour` やその派生クラスのみ受け取ることができる。  
```.cs
[LayerInstanceObject]
private void OnDestroyedGameObject(CustomLoader loader)
{
  :
}
```  
その場合、 [Advanced Options > On Destroyed]に、先述したメンバ関数を指定する。  
  
## ロード順序の制御  
Loaderの実行順序を制御したい場合、  
LayerのInspectorから[Load Order Graph]を使用する。  
Loaderの実行順序をグラフで制御できる。  
ノードを[右クリック > Create Dependence]。  
そのあとに実行したいノードをクリックすると、  
ロードの実行順序を明示的に指定でき、可視化される。  
  
## Loaderの処理の開始/待機タイミングの指定  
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
  
## プリロード  
Layer内のLoaderのLoad/Unload処理を事前に行ったり、解放を一時待機することができる。  
まず、LayerのInspectorからプリロードしたいLoaderを見つける。  
[Advanced Options > Load From] を選択する。  
Popupが出るため、どのLayerの時点でプリロードしておきたいか指定する。  
この際、自身のLayerまでパスが通っていない場合、エラーになるため注意しておく。  
  
## ロードステータスの確認  
Playモード中の、ロード状況の確認を行うことができる。  
Playモードで  
`SceneLayerController` コンポーネントをアタッチしているGameObjectのInspectorを開く。  
LoadViewコンポーネントが生成されており、ロードステータスの確認ができる。  
ここで表示されているステータスは下記参照。  
  
| ステータス | 説明 |  
| --- | --- |  
| Loading | `LoaderBehaviour` の `Load` コールバックが実行中 |  
| Loaded | `LoaderBehaviour` の `Load` コールバックが完了しており、`InstantiateObject` コールバックが実行されていない状態。<br>また、 `DestroyObject` コールバック完了後もこのステータスになる。 |  
| Instantiating | `LoaderBehaviour` の `InstantiateObject` コールバックが実行中 |  
| Instantiated | `LoaderBehaviour` の `InstantiateObject` コールバックが完了 |  
| Destroying | `LoaderBehaviour` の `DestroyObject` コールバックが実行中 |  
| Unloading | `LoaderBehaviour` の `Unload` コールバックが実行中 |  
| LoadingDependencies | 依存先のLoaderのLoad処理中 |  
| InstantiatingDependencies | 依存先のLoaderのInstantiate処理中 |  
| DestroyingDependencies | 依存先のLoaderのDestroy処理中 |  
| UnloadingDependencies | 依存先のLoaderのUnload処理中 |  
| LoadingReverseDependencies | 依存元のLoaderのLoad処理中 |  
| InstantiatingReverseDependencies | 依存元のLoaderのInstantiate処理中 |  
| DestroyingReverseDependencies | 依存のLoaderのDestroy処理中 |  
| UnloadingReverseDependencies | 依存のLoaderのUnload処理中 |  
  
## Layer間データ転送  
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
  
## インスペクタ拡張  
1. Projectビュー上で[右クリック > Create > SceneLayer > xxxx Inspector]を選択。  
2. エディタスクリプトの名前を入力（ `TitleEditor` 等）  
3. `CustomEditor` の引数に、編集したいBehaviourの派生型を記入  
4. Scriptを開き、好きな処理を記載する。  
  
## デフォルトのBehaviourを変更する  
使用するLoaderBehaviourが決まっている場合等  
毎回差し替えるのも面倒なので、デフォルトのBehaviourを決められるようになっている。  
`SceneLayerProjectフォルダ/Editor/SceneLayerProject` を選択し、インスペクターを表示する。  
ここで、各Behaviourのデフォルトスクリプトを指定できる。  
  
## Layerのプレビュー(製品版のみ)  
Layerをクリックしインスペクターを表示する。  
[Preview Layer]をクリックすると、そのLayerをInstantiateしたときの状態が、Hierarchyに再現される。  
※LoaderBehaviourをカスタムしている場合、エディタモードでも動作するよう対応しておくよう注意。  
  
## コールバックをasyncで実装する(製品版のみ)  
[Player Settings > Scripting Define Symbols] に `ENABLE_LAYER_ASYNC` を追加する。  
`IEnumerator` を返却しているコルーチンイベントが  
`LayerAsync` を返却するようになる。  
これらは `async/await` で処理できる。  

## Entry Sceneを即座に開く(製品版のみ)  
`Scene Layer Editor` 内の何もない場所を右クリックし、  
`Open Entry Scene` をクリックすると、  
「Entryを設定済みのSceneLayerController」を持つシーンを開く事ができる。  
未作成の場合、上記設定を施したシーンを生成する。  
  
### 注意点  
上記設定を施したシーンあるにも関わらず、開くことができない場合は、  
EditorBuildSettingsへの登録が漏れていないかを確認する。  
  
## 製品版と体験版間でアセットをやりとりする場合  
製品版と体験版でスクリプトのGUIDが異なるため、  
Repair処理を実行する必要がある。  
  
1. Projectブラウザから、対象のSceneLayerProjectフォルダを右クリック。  
2. [SceneLayer > Repair GUID]を実行する。  