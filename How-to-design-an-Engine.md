With Svelto, when a new engine is designed, you must always ask yourself what entity the engine is managing. Managing is not the right word either, please don't design engines that manage entities, engines are not managers!
Engines are entities behaviors applied to a system of entities. After this first step you must always create a new entityview for each engine. If you are using an existing entityview you are doing it wrong.
Entityviews can be reused only if the engines are part of the same context and level of abstraction (which you can formalise with the use of specialized namespaces).

[[remember that in Svelto is very important to abstract behaviors. | behaviour abstraction]]
