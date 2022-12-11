This section describes how to transfer data on Transition between Layers.  
First, connect the `Layer`s you want to pass data to with a `Transition`.  
![image](https://user-images.githubusercontent.com/33303650/196023697-b9df4d7b-8158-415a-9aad-558199f4a808.png)

Layer should be custom `LayerBehaviour`.  
![image](https://user-images.githubusercontent.com/33303650/196023822-0080b4d3-b682-485d-b52f-2aa44301a235.png)

Set the `LayerOutputAttribute` to the member of the LayerBehaviour to which you want to send data.  
```.cs
[LayerOutput]
int _output;
```
  
Set the `LayerInputAttribute` to a member of the LayerBehaviour that will receive the data.  
```.cs
[LayerInput]
int _input;
```
  
Select `Transition` and open the inspector.  
Open [Out/In Mapping] to see a menu of value mappings.  
![image](https://user-images.githubusercontent.com/33303650/196023870-0400b475-a131-445e-9044-6a6631822ff3.png)  

Click the left terminal (Output) and connect it to the right terminal (Input).  
![image](https://user-images.githubusercontent.com/33303650/196023889-cf5ae5bb-97d3-4243-b0a4-f3190bef44d4.png)  

Then the value of _output will be automatically transferred to _input when Transition is executed.  