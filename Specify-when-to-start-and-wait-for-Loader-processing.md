You can specify when to start processing a `Loader` and when to wait.  
First, find the `Loader` you want to optimize in the `Layer` inspector.  
![image](https://user-images.githubusercontent.com/33303650/196205359-a35503c9-63a8-4365-8c76-c5bbb8d1e7e3.png)  

Open [Advanced Options].  
![image](https://user-images.githubusercontent.com/33303650/196205880-1ab397b3-56ad-408b-bb8a-82b01e8ddc1c.png)  

For example, to adjust the start timing of the Load process, change [Load > Start].  
![image](https://user-images.githubusercontent.com/33303650/196206320-28386702-92cd-4325-93f9-33fa15600239.png)  
  
To adjust the wait timing for the Destroy process, change [Load > Wait For Complete].  
![image](https://user-images.githubusercontent.com/33303650/196206418-cb3efd7e-e84e-4f5d-81ac-8f07dbdbffce.png)  

There are four different values that can be selected here, as follows  
*However, some of these options may not be available depending on the parameter situation.  
  
| タイミング | 説明 |  
| ---- | ---- |  
| PreTransition | Pre-transition.<br>At the beginning of the exit from the previous layer. |  
| Transition | In-transition.<br>At the time of completion of the exit from the previous layer. |  
| PostTransition | Post-Transition.<br>At the start of entry to the next layer. |  
| Lazy | Do not wait for completion.<br>Used for LazyLoad and other processes. |  
  
*Please see [[Sequence Event]] for more information on timing.

## If Instantiate runs before Load
A special condition may be set as shown in the image below.   
![image](https://user-images.githubusercontent.com/33303650/196207357-f9dac171-ece5-4fc7-a73f-8a73e70ac2e6.png)  
It is set up so that `Instantiate` is executed before `Load` is run.  
In this case, FailSafe will automatically call `Load` and Instantiate will be executed immediately afterwards.  