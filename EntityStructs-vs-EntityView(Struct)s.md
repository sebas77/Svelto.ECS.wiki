With Svelto, when a new engine is designed, you must always ask yourself what entity the engine is managing. Managing is not the right word either, please don't design engines that manage entities, engines are not managers!
Engines are entities behaviors applied to a system of entities. After this first step you must always create a new entityview for each engine. If you are using an existing entityview you are doing it wrong.
Entityviews can be reused only if the engines are part of the same context and level of abstraction (which you can formalise with the use of specialized namespaces).

[[remember that in Svelto is very important to abstract behaviors. | behaviour abstraction]]

The EntityView is a very unique feature of Svelto which allows you to write modular and abstracted code, but the reasoning behind their use is fundamentally different than the use of EntityStructs.

EntityView(Struct)s are how Engines see Entities and different Entity Views can re-interpret the same data through the use of implementors. EntityStruct are instead just pure data that cannot be re intepreted according the engine and must be used as it is. The engine will forget the concept of entity and just handle data. This is why EntityStruct are dangerous under the code design point of view. The risk is to design procedural code (as opposite of OO code) with global accessible data.

However EntityStructs allow cache friendly code and 0 allocation code, so if performance is critical, EntityStructs are desirable. More about it in my latest article:

http://www.sebaslab.com/svelto-ecs-2-5-and-allocation-0-code/

and this example:

https://github.com/sebas77/Svelto.ECS.Examples.CacheFriendlyECSWithEntityStructs
