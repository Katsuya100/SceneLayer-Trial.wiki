`Loader`の処理開始タイミングや待機タイミングを指定することができます。  
まず`Layer`のInspectorから最適化したい`Loader`を見つけます。  
![image](https://user-images.githubusercontent.com/33303650/196205359-a35503c9-63a8-4365-8c76-c5bbb8d1e7e3.png)  

[Advanced Options] を開きます。  
![image](https://user-images.githubusercontent.com/33303650/196205880-1ab397b3-56ad-408b-bb8a-82b01e8ddc1c.png)  

例えばLoad処理の開始タイミングを調整したい場合は、[Load > Start] を変更します。  
![image](https://user-images.githubusercontent.com/33303650/196206320-28386702-92cd-4325-93f9-33fa15600239.png)  
  
Destroy処理の待機タイミングを調整したい場合は、[Load > Wait For Complete] を変更します。  
![image](https://user-images.githubusercontent.com/33303650/196206418-cb3efd7e-e84e-4f5d-81ac-8f07dbdbffce.png)  

ここで選択できる値は下記の4種類あります。  
※ただし、パラメーター状況に応じて選択できないものもあります。  
  
| タイミング | 説明 |  
| ---- | ---- |  
| PreTransition | 遷移前。<br>前レイヤーからの退出開始時点。 |  
| Transition | 遷移中。<br>前レイヤーから退出完了時点。 |  
| PostTransition | 遷移後。<br>次レイヤーへの入場開始時点。 |  
| Lazy | 完了を待機しない。<br>LazyLoad等の処理に使用。 |  
  
※タイミングについて詳しくは[[シーケンスイベント]]をご確認ください。

## LoadよりもInstantiateが先に走る場合
特殊な状態として下記画像のように設定された場合があります。  
![image](https://user-images.githubusercontent.com/33303650/196207357-f9dac171-ece5-4fc7-a73f-8a73e70ac2e6.png)  
`Load`が走る前に`Instantiate`が実行される設定になっています。  
この場合、FailSafeによって自動的に`Load`が呼び出され、直後にInstantiateが実行されます。  