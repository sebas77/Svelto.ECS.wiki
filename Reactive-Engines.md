With Svelto ECS 2.8 the scope of DispatchOnSet and DispatchOnChange has been dramatically reduced to the point that they will be used only to let implementors (therefore platform specific events) communicate with one specific engine, which has the responsibility to handle these events. 

With this, I have been often asked how to handle events now. The answer is reactive engines. Reactive engines can be achieved in two ways, through the IReactOnAddAndRemove/IReactOnSwap interfaces and/or through the use of the EventStreams.

TO BE CONTINUED....


~~Currently these callbacks are some times used to listen to _DispatchOnSet/Change_ events, however this reason will soon be invalid too as the future refactored version of DispatchOnSet/Change will work in a different way and won't need the current methods to be used.~~

~~The real reason why these callbacks are still useful is that you can react on deletion and addition of entities when these  events actually happen.~~

~~As **BuildEntity** and **RemoveEntity** (and **SwapEntity**) won't Add and Remove entities immediately and as you may never assume when these operations will happen, the only way to react on something removed or added when this actually happens is through these callback. In fact, it would be wrong to change entity states in the moment they are removed or added, the pattern should always be to change these states when the add and remove callbacks are called.
In this way you can decouple the code that remove or add the entity from the code that execute the operations due to these events happening.~~

~~When groups are used as state of a state machine, the Add and Remove callbacks can then exploited to activate behaviour according from which group (state) an entity is going to be removed from and to which group (state) an entity has been added to.~~

## [[ExclusiveGroups in place of events]]