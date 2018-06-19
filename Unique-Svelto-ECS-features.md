Svelto.ECS comes packed with several unique features that are not found on other ECS implementation. The caviat is to not abuse these features, as before starting to use them, the question to ask is: "what would have I done it with a standard ECS implementation?".

Usually standard ECS implementations don't have any form of communication between Systems others than polling data from entities and the entities themselves can be accessed only through an array.

Knowing so the unique features of Svelto are:

* the concept of EntityViewStruct and Implementor
* the add and remove entity callback in the engines
* the data binding system provided by DispatchOnSet and DispatchOnChange
* the sequencer
* being able to query entities per index
* being able to query entities per group
* all the power provided by Svelto.Tasks

if you use them wisely, they will be valuable tools to write powerful code, but if abused, could turn your code in spaghetti code again. 

