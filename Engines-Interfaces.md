
***

**SingleNodeEngine<T>:**

Engines inheriting from this interface will receive [injected only one node](https://github.com/sebas77/Svelto-ECS-Example/blob/master/Assets/Svelto-ECS-Example/Scripts/ECS/Engines/OtherEngines/DamageSoundEngine.cs). When related Entity is added or removed the proper methods will be called to notify the Engine about that.

    Add(T node);

    Remove(T node);

***

**INodesEngine:**

Similiar to SingleNode but, Engines inheriting from this interface will be [injected with one of declared nodes](https://github.com/sebas77/Svelto-ECS-Example/blob/master/Assets/Svelto-ECS-Example/Scripts/ECS/Engines/EnemyEngines/EnemyAnimationEngine.cs), hence we should check *which* type has been injected. If we provide just [one type](https://github.com/sebas77/Svelto-ECS-Example/blob/b035aea864dd7a1c2783accf2f54ab8ea6ef33d0/Assets/Svelto-ECS-Example/Scripts/ECS/Engines/OtherEngines/ScoreEngine.cs) we could have used SingleNodeEngine as well (but If we plan on adding later more nodes this can be handy).

    public Type[] AcceptedNodes()
    {
        return _acceptedNodes;
    }

    readonly Type[] _acceptedNodes = { typeof(Node1), typeof(Node2) }; // <----- type declaration.

    public void Add(INode node)
    {
            if (node is Node1) // <----------- typecheck!!
            {
                //do some stuff
            }

            if (node is Node2)
            {
                //do some other stuff
            }
    }

    public void Remove(INode node)
    {
            if (node is Node1) // typecheck
            {
                //do some stuff
            }

            if (node is Node2)
            {
                //do some other stuff
            }
    }

***

**IQueryableNodeEngine:** 

Engines inheriting from this interface will have a 

    IEngineNodeDB nodesDB { set; }

property exposed so that the Engine can perform queries to [find Nodes](https://github.com/sebas77/Svelto-ECS-Example/blob/master/Assets/Svelto-ECS-Example/Scripts/ECS/Engines/PlayerEngines/PlayerShootingFXsEngine.cs) to perform operations to react on events. We should query only Nodes that are responsibility of the Engine querying them. 

* Engine1 setup a event on Node1 (entity K)
* Engine2 fire the event on Node2 (entity K), it send ID = K
* Engine1 handles the event, it finds Node1 from its ID and using the nodesDB.