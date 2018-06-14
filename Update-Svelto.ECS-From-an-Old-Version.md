This applies to the newest Svelto 2.5 version. It's a collection of tips, may not be comprehensive:

* Old versions of Svelto used to get the implementors from the EntityDescriptor. This is quite old, it's a while that the implementors are now passed directly in the BuildEntity function.

* There is no difference anymore between BuildEntity and BuildEntityInGroup. It's just BuildEntity with an optional group ID parameter.

* Entity ID as integers are no more. They are now EGID. EGID it's a structure that includes the Entity ID for a specific group and the ID of that group. Two entities cannot have the same ID in the same group, so while two entities can have the same ID while belonging to different groups, it must paid attention to use functions like SwapEntityGroup in these scenario.

* Engines Root cannot be used as IEntityFactory or IEntityFunctions directly, those must always be generated through the EnginesRoot GenerateEntityFactory() and GenerateEntityFunctions() methods.



