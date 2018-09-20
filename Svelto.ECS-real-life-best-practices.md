### Case 1:

We have a very specific engine that is executed on entities that needs this special behaviour. These entities are called "Resources" and these resources may or may not be "spawnable". if they are spawnable, they must spawn with a special animation.

The best way to handle this case in Svelto.ECS is to use a **StaticEntityDescriptor** to describe the base resource entity then use a **DynamicEntityDescriptor** to add the "SpawnableResourceEntityView" to the base resource entity.

Only the Resource with the extra SpawnableResourceEntityView will be handled by the SpawningResourcesEngine

### Case 2:

I have multiple engines that can destroy entities, I want the entities to be destroyed (or pooled) by a single engine and not all over the place:

in this case the best thing is to a) move the entity between groups or b) set a component flag. The engine that is responsible of doing the real destruction, will iterate all over the entities in the entities to destroy group or all the entities with the flag on. This engine alone will decide what to do with the entity to destroy. A similar case is already happening in the Survival example.
