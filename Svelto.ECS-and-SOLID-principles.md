_Note: this is an on-going article, I will keep on writing it when I have some spare time._

As I state clearly on many of my articles, I approached the ECS design under a software engineering perspective, to the point where I now see using it as a shift of code paradigm. ECS is, in fact, the antithesis of object oriented programming. Inheritance, but even composition, are things of the past. Classes that mixes data and logic are things of the past. While in my framework I still use interfaces and similar OO patterns, they should be seen more as tools that must be used for very specific intents directed by the framework, as if they were keywords of a new ECS oriented language. Since my software engineering reasonings are always based on the application of the SOLID principles, it's interesting to analyze how these are actually applied as result of using Svelto.ECS even though these principles are actually born for Object Oriented languages. So, let's see if everything makes sense. These are the SOLID principles:

* **Single Responsibility Principle**

* **Open/Closed principle**

* **Liskov substitution principle**

[[Liskov Substitution Principle|https://github.com/sebas77/Svelto.ECS/wiki/Behaviour-Abstraction]]

* **Inversion of Creation Control**

This is simple, the Engine code must never use the _new_ keyword explicitly. All the data you need to use must come from the Entities that are built through BuildEntity. If you need to build objects coming from libraries outside Svelto, they should be created through factory injected by constructor to the Engine.

* **Inversion of Flow Control**

* **Dependency Injection**

