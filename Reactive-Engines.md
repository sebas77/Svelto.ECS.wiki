With Svelto ECS 2.8 the scope of _DispatchOnSet_ and _DispatchOnChange_ has been drastically reduced to the point that they are meant to be used only to let implementors (and therefore platform specific events) communicate with one specific engine, which has the responsibility to handle these events. 

With this, I have been often asked how to handle events now. The answer is reactive engines. Reactive engines can be achieved in two ways, through the _IReactOnAddAndRemove/IReactOnSwap_ interfaces and/or through the use of the _EventStreams_.

As **BuildEntity** and **RemoveEntity** (and **SwapEntity**) won't add or remove entities immediately and as you can't assume when these operations happen, the only way to react on entities removed or added is through these callbacks. 
In this way, you can decouple the code that remove or add the entity from the code that execute the operations due to these events happening.

The EventStream is instead a new entitiesDB method that allow to communicate, using a publisher/consumer pattern, entities data change between engines and engines root. The pattern usually consists in querying a specific entity as usual, change its data and then publish the fact that this data changed using the egid of the entity just modified. Other engines will separately poll continuously their relative consumer that will be not empty only once one or more entities change are published. EntityStreams work only with pure EntityStructs and once an EntityStruct is published, the EntityStream will hold a copy of that EntityStruct until it's consumed.

Now I will list some scenarios when these callbacks and 

~~When groups are used as state of a state machine, the Add and Remove callbacks can then exploited to activate behaviour according from which group (state) an entity is going to be removed from and to which group (state) an entity has been added to.~~

## [[ExclusiveGroups in place of events]]