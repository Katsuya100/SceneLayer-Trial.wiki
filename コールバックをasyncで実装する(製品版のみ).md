SceneLayerでは、`Transition`などの非同期イベントは、IEnumeratorを返却します。  
しかし、下記の手順を行うことでTaskで実装できるようになります。

## 手順
[Player Settings > Scripting Define Symbols] に `ENABLE_LAYER_ASYNC` を追加しましょう。  
![image](https://user-images.githubusercontent.com/33303650/197379877-651e3146-a8ed-4135-a774-e15acc8ea392.png)  
  
[[`IEnumerator` を返却しているコルーチンイベント|シーケンスイベント]]が`LayerAsync` を返却するようになります。  
これらは `async/await` で処理できます。  

例：  
```.cs
protected override IEnumerator OnTransitTo(TransitionBehaviour transition)
{
  yield return ...;
}
```
　↓
```.cs
protected override async LayerAsync OnTransitTo(TransitionBehaviour transition)
{
  await ...;
}
```