_Note: this is an on-going article, I will keep on writing it when I have some spare time._

As I state clearly on many of my articles, I approached the ECS design under a software engineering perspective, to the point where I now see using it as shifting the coding paradigm. 

Since my software engineering reasonings are always based on the application of the SOLID principles, it's interesting to analyze how these are actually applied as result of using Svelto.ECS.

* Single Responsibility Principle

* Open/Closed principle

* Liskov substitution principle

* Inversion of Creation Control

This is simple, the Engine code must never use the _new_ keyword explicitly. All the data you need to use must come from the Entities that are built through BuildEntity. If you need to build objects coming from libraries outside Svelto, they should be created through factory injected by constructor to the Engine.

* Inversion of Flow Control

* Dependency Injection

