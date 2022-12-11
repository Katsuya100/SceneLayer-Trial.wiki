If you want to control the order of execution of `Loader`, use `Load Order Graph`.

If the `Layer` is set to `Loader`, a [Load Order Graph] button will appear on the Inspector.  
Click on it.  
![image](https://user-images.githubusercontent.com/33303650/196215783-97eefb28-baef-4c06-86b0-72db00d49fe2.png)  

The `Loader` is noded on the `Load Order Graph`.  
Select the node you want to execute first with [Right-Click > Create Dependence].  
![image](https://user-images.githubusercontent.com/33303650/196216548-3b46c2d9-56ff-41a7-bd32-9df6aa69ad70.png)

You can then explicitly specify the order of Load execution by clicking on the nodes you wish to execute.  
![image](https://user-images.githubusercontent.com/33303650/196216398-ef1eded1-7eb3-4292-a5d6-5ec48cc1eed0.png)
  
## When sorting
Nodes can be moved by dragging, but after specifying the Load execution order, they can be sorted by [Right-Click > Sort].   
![image](https://user-images.githubusercontent.com/33303650/196216992-0cab53b8-94be-4623-85e8-4e24bebe864b.png)  
![image](https://user-images.githubusercontent.com/33303650/196217031-5b125a99-816a-4dd7-add4-f05a5dd77011.png)  
