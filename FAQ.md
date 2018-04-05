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