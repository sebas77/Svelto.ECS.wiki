The first step to take when designing a new engine is to ask what entities the engine must manage. Manage is actually misleading as engines must not be seen as managers, but rather as behaviors applied to a system of entities. Next step is to create a new entity view bound to the engine. Existing entity views can be reused only if engines are part of the same or more abstracted context (which can be formalised with the use of namespaces).

[[With Svelto is very important to abstract engine behaviors. | behaviour abstraction]]

The right way to design an Engine is to think about it as a behaviour of a set of entities. The trick name the engine correctly, in order to be sure that it's going to do the right thing. Always keep in mind that what the entity and its behaviours are, so that you can name an Engine like **[BehaviourName][EntityName]Engine**. _BreakingWallsEngine_ is an Engine the defines the behaviour that allows walls to break.
