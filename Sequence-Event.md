# Summary
In SceneLayer, strict sequence control is in place, and Events in a sequence can be hooked by functions.  
Knowing the events will aid in the implementation of initialization, deallocation, etc.   

# List of Sequence Events
The following events exist in the SceneLayer system.
|  Event  |  Details  |  Corresponding event function  |
| -- | -- | -- |
|PreTransition|Pre-transition event.<br>It is processed asynchronously and across multiple frames.<br>It is used, for example, to implement fade-out processing.<br>It is also possible to Load the object to be transitioned to in advance from this point.<br>This event is executed as soon as the transition sequence begins.|LayerBehaviour.OnPreTransitTo<br>LayerBehaviour.OnPreTransitFrom<br>LayerBehaviour.OnPreParentTransitTo<br>LayerBehaviour.OnPreParentTransitFrom<br>LayerBehaviour.OnPreChildTransit<br>TransitionBehaviour.OnPreTransit|
|Transition|In-transition event.<br>It is processed asynchronously and across multiple frames.<br>・Load or instantiate the object to be transitioned to<br>・Release or destroy the object from which the transition originates<br>and others.|LayerBehaviour.OnTransitTo<br>LayerBehaviour.OnTransitFrom<br>LayerBehaviour.OnParentTransitTo<br>LayerBehaviour.OnParentTransitFrom<br>LayerBehaviour.OnChildTransit<br>TransitionBehaviour.OnTransit|
|PostTransition|Post-transition event.<br>It is processed asynchronously and across multiple frames.<br>・fade-in process.<br>・LazyLoad and instantiation of the object to be transitioned to.<br>・Release of the object from which the transition originates.<br>and others.<br>The transition sequence is also not complete until this event is completed.|LayerBehaviour.OnPostTransitTo<br>LayerBehaviour.OnPostTransitFrom<br>LayerBehaviour.OnPostParentTransitTo<br>LayerBehaviour.OnPostParentTransitFrom<br>LayerBehaviour.OnPostChildTransit<br>TransitionBehaviour.OnPostTransit|
|Entry|Layer Entry event.<br>Only one frame is executed.<br>Simple initialization in the Layer is done here.|LayerBehaviour.OnEntry|
|Update|Layer Update event<br>Multiple frames are performed repeatedly.<br>Implement the main loop and update process in the game.|LayerBehaviour.OnUpdate|
|Exit|Layer Exit event.<br>Only one frame is executed.<br>The cleanup of the process performed in Layer is done here.|LayerBehaviour.OnExit|

The order of execution of sequence events is [[here|Order of execution of events in the system#Order of execution of sequence events]]. 