[Player Settings > Scripting Define Symbols] に `ENABLE_LAYER_ASYNC` を追加する。  
`IEnumerator` を返却しているコルーチンイベントが  
`LayerAsync` を返却するようになる。  
これらは `async/await` で処理できる。