The EntityView is a very unique feature of Svelto which allows you to write modular and abstracted code, but [[the reasoning behind their use|How to design an Engine]] is fundamentally different than the use of EntityStructs.

EntityView(Struct)s are how Engines see Entities. Different Entity Views can re-interpret the same data through the use of implementors. EntityStructs are instead just pure data that cannot be re-intepreted according the engine and must be used as it is. The engine will forget the concept of entity and just handle data. This is why EntityStruct may become dangerous under the code design point of view. The risk is to design procedural code (as opposite of OO code) with global accessible data. However EntityStructs allow cache friendly code and 0 allocation code, so if performance is critical, EntityStructs are desirable. EntityStructs are optimal when data must be presented as it is and doesn't need to change its meaning or accessibility. EntityStructs also involve way less boilerplate code to be used. More about it in my latest article:

http://www.sebaslab.com/svelto-ecs-2-5-and-allocation-0-code/

and this example:

https://github.com/sebas77/Svelto.ECS.Examples.CacheFriendlyECSWithEntityStructs
