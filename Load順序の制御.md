`Loader`の実行順序を制御したい場合は`Load Order Graph`を使用します。

`Layer`に`Loader`が設定されている場合、Inspector上に[Load Order Graph]ボタンが出現します。  
これをクリックします。  
![image](https://user-images.githubusercontent.com/33303650/196215783-97eefb28-baef-4c06-86b0-72db00d49fe2.png)  

`Load Order Graph`上には`Loader`がノード化されています。  
最初に実行したいノードを[右クリック > Create Dependence]で選択してください。    
![image](https://user-images.githubusercontent.com/33303650/196216548-3b46c2d9-56ff-41a7-bd32-9df6aa69ad70.png)

その後に実行したいノードをクリックすると、Load実行順序を明示的に指定できます。  
![image](https://user-images.githubusercontent.com/33303650/196216398-ef1eded1-7eb3-4292-a5d6-5ec48cc1eed0.png)
  
## 整頓する場合
ノードはドラッグで移動できますが、Load実行順序を指定した後は、[右クリック > Sort]で整頓することができます。  
![image](https://user-images.githubusercontent.com/33303650/196216992-0cab53b8-94be-4623-85e8-4e24bebe864b.png)  
![image](https://user-images.githubusercontent.com/33303650/196217031-5b125a99-816a-4dd7-add4-f05a5dd77011.png)  
