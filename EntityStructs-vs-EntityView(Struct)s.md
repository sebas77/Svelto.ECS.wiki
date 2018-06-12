With Svelto, when a new engine is designed, you must always ask yourself what entity this engine is managing. Managing is not the right word either, please don't design engines that manages entities, engines are not managers!
Engines are entities behaviors. It's a behavior applied on a system of entities. After this first step you must always create a new entityview for each engine. If you are using an existing entityview you are doing it wrong.
Entityviews can be reused only if the engines are part of the same context and level of abstraction.

[[remember that in Svelto is very important to abstract behaviors. | behaviour abstraction]]

AbstractBehaviourEngine -> AbstractEntityView shared by many entities
SpecializedBehaviourEngine -> SpecializedEntityView probably on one or very few entities type

EntityViews is a very unique feature of Svelto and allows you to write modular and abstracted code, but they will clash with the new EntitStructs.

EntityViews are how Engines see Entities. EntityStruct are just pure data. The engine will forget the concept of entity and just handle data. This is why EntityStruct are really dangerous under the code design point of view.

However EntityStruct allow cache friendly code and 0 allocation code, so if performance is critical, EntiyStructs are desirable. More about it in my latest article:

http://www.sebaslab.com/svelto-ecs-2-5-and-allocation-0-code/

and this example:

https://github.com/sebas77/Svelto.ECS.Examples.CacheFriendlyECSWithEntityStructs
