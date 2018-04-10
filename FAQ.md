_Q. how can I create an EntityDescriptor with more than 6 EntityViews?_

A. it's simple. GenericEntityDescriptor and MixedEntityDescriptor are just shortcuts, you can do this instead:

```csharp 
namespace Simulation.Hardware.Modules
{
    sealed class ShieldModuleEntityDescriptor : EntityDescriptor
    {
        static readonly IEntityViewBuilder[] _nodesToBuild;

        static ShieldModuleEntityDescriptor()
        {
            _nodesToBuild = new IEntityViewBuilder[]
            {
                
                new EntityViewBuilder<ModuleSelectionNode>(),
                new EntityViewBuilder<ModuleActivationNode>(),
                new EntityViewBuilder<ShieldModuleActivationNode>(),
                new EntityViewBuilder<ModuleGUINode>(),
                new EntityViewBuilder<LoadModuleStatsNode>(),
                new EntityViewBuilder<HardwareHealthStatusNode>(),
                new EntityViewBuilder<ModuleReadyEffectNode>(),
                new EntityViewBuilder<ModulePowerConsumptionNode>(),
                new EntityViewBuilder<ModuleCooldownNode>(),
                new EntityViewBuilder<AchievementModuleActivationNode>()
            };
        }

        public ShieldModuleEntityDescriptor()
            : base((_nodesToBuild))
        { }
    }
}
```

_Q. Should I create datastructures to hold entity IDs?_

A. with the current ECS design, no, you shouldn't. If I change my mind, I will let the BuildEntity return the entity ID, but as the things stand right now, letting the user handle entities with external datastructures is very dangerous. All the game play related problems should be solved through groups. This doesn't mean you cannot ever create your own data structures, but I see them to be used inside special libraries for special purposes, like path finding or space subdivision, but not for handling game play problems. Still you can't hold EGID as they are structs and their value can change un run time!

_Q. why do I need to identify an entity before to build it, why can't I just see entity views as entities?_

If you can globally access data without any design constraints, you are not writing anymore ECS code, you are writing C code with global data access. The difference is huge and the result would be pretty bad. You would start to write engines without any purpose, just to apply logic to random data. You must always see engines as defining a specific entity behaviour and thus the entity must be really clear in your mind.

