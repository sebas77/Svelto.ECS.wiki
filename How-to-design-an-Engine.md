With Svelto, when a new engine is designed, you must always ask yourself what entity the engine is managing. Managing is not the right word either, please don't design engines that manage entities, engines are not managers!
Engines are entities behaviors applied to a system of entities. After this first step you must always create a new entityview for each engine. If you are using an existing entityview you are doing it wrong.
Entityviews can be reused only if the engines are part of the same context and level of abstraction (which you can formalise with the use of specialized namespaces).

[[remember that in Svelto is very important to abstract behaviors. | behaviour abstraction]]

The right way to design an Engine is to think about it as a Behaviour of a set of entities. The trick is to give to the Engine the right name, to be sure it's doing the right thing. Always keep in mind the Entity and it's behaviour, so that you can name an Engine like **[EntityName][BehaviourName]Engine**. _BreakableEntitiesSwappingGUICellEngine_ is an Engine the define the behaviour that allows Breakable Entities to swap GUI cells. 
