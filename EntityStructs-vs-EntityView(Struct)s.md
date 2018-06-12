The EntityView is a very unique feature of Svelto which allows you to write modular and abstracted code, but the reasoning behind their use is [[fundamentally different than the use of EntityStructs|How to design an Engine]].

EntityView(Struct)s are how Engines see Entities and different Entity Views can re-interpret the same data through the use of implementors. EntityStruct are instead just pure data that cannot be re intepreted according the engine and must be used as it is. The engine will forget the concept of entity and just handle data. This is why EntityStruct are dangerous under the code design point of view. The risk is to design procedural code (as opposite of OO code) with global accessible data.

However EntityStructs allow cache friendly code and 0 allocation code, so if performance is critical, EntityStructs are desirable. More about it in my latest article:

http://www.sebaslab.com/svelto-ecs-2-5-and-allocation-0-code/

and this example:

https://github.com/sebas77/Svelto.ECS.Examples.CacheFriendlyECSWithEntityStructs
