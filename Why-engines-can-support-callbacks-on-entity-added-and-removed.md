The reasons why these callbacks exist in the first place are very old and actually obsolete now as those reasonings cannot be adopted anymore. 

Currently these callbacks are some times used to listen to _DispatchOnSet/Change_ events, however this reason will soon be invalid too as the future refactored version of DispatchOnSet/Change will work in a different way and won't need the current methods to be used.

The real reason why these callbacks are still useful is that you can react on deletion and addition of entities when these  events actually happen.

As **BuildEntity** and **RemoveEntity** (and **SwapEntity**) won't Add and Remove entities immediately and as you may never assume when these operations will happen, the only way to react on something removed or added when this actually happens is through these callback. In fact, it would be wrong to change entity states in the moment they are removed or added, the pattern should always be to change these states when the add and remove callbacks are called.
In this way you can decouple the code that remove or add the entity from the code that execute the operations due to these events happening.

When groups are used as state of a state machine, the Add and Remove callbacks can then exploited to activate behaviour according from which group (state) an entity is going to be removed from and to which group (state) an entity has been added to.

## [[ExclusiveGroups in place of events]]