The **IEntityDescriptor** interface is fundamental in the development of Svelto code as it represent the Entity to build. More specifically, it represents the set of entity views (EntityViewStructs and EntityStructs) to generate and add in the entity database.

In theory you are supposed to implement the IEntityDescriptor interface using this pattern:

```csharp
namespace GameServer.ItemStorage.ServerPlayerInventory
{
    class ServerCharacterEntityDescriptor : IEntityDescriptor
    {
        static ServerCharacterEntityDescriptor()
        {
            EntityBuilders = new IEntityBuilder[]
            {
                new EntityBuilder<ServerInventoryEntityViewStruct>(),
                new EntityBuilder<ServerInventoryMoveEntityViewStruct>(),
                new EntityBuilder<ServerInventorySavingEntityViewStruct>(),
                new EntityBuilder<ServerInventorySplitEntityViewStruct>(),
                new EntityBuilder<ServerInventoryMergeEntityViewStruct>(),
                new EntityBuilder<ServerInventoryCollectAllEntityViewStruct>(),
                new EntityBuilder<ServerEquipmentMoveEntityViewStruct>(),
				new EntityBuilder<PlayerQuestEntityViewStruct>(),
				new EntityBuilder<CollectQuestRewardServerInventoryEntityViewStruct>(),
                new EntityBuilder<ServerInventoryLoadingEntityViewStruct>(),
                new EntityBuilder<ServerEnchantmentLoadingInventoryEntityView>(),
                new EntityBuilder<ServerPlayerDeathDropEntityView>(),
                new EntityBuilder<ServerCharacterItemDropEntityView>(),
                new EntityBuilder<ServerInventoryUpdateEntityView>(),
                new EntityBuilder<ServerInventoryDropCrateCraftingEntityView>(),
                new EntityBuilder<InterestManagementTargetDispatcherEntityView>(),
                new EntityBuilder<ServerCharacterPositionEntityViewStruct>(),
                new EntityBuilder<CharacterWorldPositionEntityView>(),
        		new EntityBuilder<ServerCharacterSpawnedEntityViewStruct>(),
                new EntityBuilder<InterestManagementPlayerEntityView>(),
                new EntityBuilder<InterestManagementTargetEntityViewServer>(),
                new EntityBuilder<CharacterAnimationSyncEntityViewServer>()
            };
        }

        public IEntityBuilder[] entitiesToBuild { get { return EntityBuilders; } }

        static readonly IEntityBuilder[] EntityBuilders;
    }
}
```

however most of the times is enough to use the **GenericEntityDescriptor**:

```csharp
class ClientAIAgentEntityDescriptor : GenericEntityDescriptor<ConditionKillClientAgentEntityViewStruct, InterestManagementTargetEntityViewClient>
	{ }
```

EntityDescriptors are explicitly used when _BuildEntity<>, RemoveEntity<>_ and _SwapEntity<>_ functions are used.

This would force to know the entity to remove and swap inside the engines, meaning that theoretically it's not possible to write generic engines to remove or swap entities. This is not strictly true. The tool to use to write generic engines that can use _RemoveEntity_ and _SwapEntity_ is the _DynamicEntityDescriptorInfoRef_, it's used like this:

```csharp
class BaseHandEntityDescriptor : GenericEntityDescriptor<HandheldRemovalEntityView>
    {
    }

 class ToolEntityDescriptor : DynamicEntityDescriptorInfoRef<BaseHandEntityDescriptor>
    {
        public ToolEntityDescriptor() : base(new IEntityBuilder[]
        {
            new EntityBuilder<DurabilityThirdPersonItemNode>()
        })
        {
        }
    }
    
    class AnimatedToolEntityDescriptor : DynamicEntityDescriptorInfoRef<BaseHandEntityDescriptor>
    {
        public AnimatedToolEntityDescriptor() : base(new IEntityBuilder[]
        {
            new EntityBuilder<ThirdPersonToolAnimationNode>(),
            new EntityBuilder<DurabilityThirdPersonItemNode>()
        })
        {}
    }
```

and then write a generic engines like this:

```csharp
namespace Game.Handhelds
{
    class RemoteHandheldRemovalEngine :
        SingleEntityViewEngine<HandheldRemovalEntityView>,
        IQueryingEntitiesEngine
    {
        public IEntitiesDB entitiesDB { private get; set; }

        public RemoteHandheldRemovalEngine(IEntityFunctions entityFunctions)
        {
            _entityFunctions = entityFunctions;

        }

        public void Ready()
        {}

        protected override void Add(HandheldRemovalEntityView characterEVS)
        {}

        protected override void Remove(HandheldRemovalEntityView entityView)
        {
            int ownerId = entityView.ownerComponent.ownerId;
            int count;
            var EVSs = entitiesDB.QueryEntities<HandheldRemovalEntityView>(DEPRECATED_SveltoExtensions.DEPRECATED_GROUP, out count);
            for (int i = 0; i < count; i++)
            {
                var EVS = EVSs[i];
                if (EVS.ownerComponent.ownerId == ownerId)
                {
                    _entityFunctions.RemoveEntity<BaseHandEntityDescriptor>(EVS.ID);
                }
            }
        }

        readonly IEntityFunctions _entityFunctions;
    }
}
```
There is also a struct version called **DynamicEntityDescriptorInfo** this version is instead used to build new entities, through the BuildEntity() function (version without generics), that can have entity views added dynamically.

