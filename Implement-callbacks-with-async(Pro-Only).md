In SceneLayer, [[asynchronous events|Sequence Event]] such as `Transition` return IEnumerator.  
However, it can be implemented with Task by following the steps below.

## Steps
Add `ENABLE_LAYER_ASYNC` to [Player Settings > Scripting Define Symbols]. 
![image](https://user-images.githubusercontent.com/33303650/197379877-651e3146-a8ed-4135-a774-e15acc8ea392.png)  
  
Coroutine events returning `IEnumerator` will now return `LayerAsync`.  
These can be handled with `async/await`.  

Example：  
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