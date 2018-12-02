The new version of Svelto forces the use of groups when entities are built and queries, plus now is mandatory to use ExclusiveGroups when an entity must be set in a group.
Exclusive groups are best to be declared inside public static classes following this pattern:

```csharp
public static class CharactersExclusiveGroups
{
public static ExclusiveGroup AISoldierGroup = new ExclusiveGroup();
public static ExclusiveGroup AIMonsterGroup = new ExclusiveGroup();
public static ExclusiveGroup PlayerSoldierGroup = new ExclusiveGroup();
public static ExclusiveGroup PlayerMonsterGroup = new ExclusiveGroup();

public static readonly ExclusiveGroup[] Soldiers = { PlayerSoldierGroup, AISoldierGroup};
public static readonly ExclusiveGroup[] Monsters = { PlayerMonsterGroup, AIMonsterGroup};
public static readonly ExclusiveGroup[] AI = { AISoldierGroup, AIMonsterGroup};
public static readonly ExclusiveGroup[] Players = { PlayerSoldierGroup, PlayerMonsterGroup};
}
```

this example is actually quite advanced already and it shows how you can use ExclusiveGroups to manage entities states too. Having an engine for each "leaf" state (soldier managed by AI, soldier managed by Player, monster managed by AI and monster managed by player) you can switch the entity between these groups to change their behavior using the **SwapEntityGroup** method. The very nice pattern is that through the arrays _Soldiers_, _Monsters_, _AI_ and _Players_ you can iterate over the entities regardless their current state. 

you can iterate using:
```csharp
void ExecuteOnAllEntities<T>(ExclusiveGroup[] groups, EntitiesAction<T> action) where T : IEntityStruct;
```
or simply:
```csharp
foreach (ExclusiveGroup agentsGroup in ServerAIExclusiveGroups.MovingAgentGroups)
{
     int numEntities = 0;
     var entities = entitiesDB.QueryEntities<ServerAgentSteeringEntityViewStruct>(agentsGroup, out numEntities);
     
     for (int i = 0; i < numEntities; i++)
     {
         ServerAgentSteeringEntityViewStruct serverAgentSteeringEntityViewStruct = entities[i];
     }
}
```

It's possible to push the concept of groups as state up to the point to use them as FSM states. Using the Add and Remove callbacks would be possible to decide what behaviours to trigger when an entity is added in a specific group and when an entity is removed from a specific group.

https://github.com/sebas77/Svelto.ECS/wiki/Why-engines-can-support-callbacks-on-entity-added-and-removed