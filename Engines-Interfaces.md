# Outdated, soon will be changed.

***

**SingleNodeEngine<T>:**

Engines inheriting from this interface will receive [injected only one node](https://github.com/sebas77/Svelto-ECS-Example/blob/master/Assets/Svelto-ECS-Example/Scripts/ECS/Engines/OtherEngines/DamageSoundEngine.cs). When related Entity is added or removed the proper methods will be called to notify the Engine about that.

    Add(T node);

    Remove(T node);

***
**IQueryableNodeEngine:** 

Engines inheriting from this interface will have a 

    IEngineNodeDB nodesDB { set; }

property exposed so that the Engine can perform queries to [find Nodes](https://github.com/sebas77/Svelto-ECS-Example/blob/master/Assets/Svelto-ECS-Example/Scripts/ECS/Engines/PlayerEngines/PlayerShootingFXsEngine.cs) to perform operations to react on events. We should query only Nodes that are responsibility of the Engine querying them. 

* Engine1 setup a event on Node1 (entity K)
* Engine2 fire the event on Node2 (entity K), it send ID = K
* Engine1 handles the event, it finds Node1 from its ID and using the nodesDB.