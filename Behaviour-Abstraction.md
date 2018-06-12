With ECS in general behaviours are specialized through the specialization of entity data. In order to write modular engines, it's necessary to identify the abstract behaviour from the specialized ones. Several entities could generated abstract entity views or entity struct, while specialized entities can add on top specialized entity views and entity struct.

AbstractBehaviourEngine -> AbstractEntityView. Abstract engines can use only abstract entity views and entity structs, like health entity struct for all the entities that have health

SpecializedBehaviourEngine -> SpecializedEntityView, AbstractEntityView. Specialized engines can use Specialized entity views AND abstracted entity views. A specialized engine can add the behaviour for specific entities to react or modify the health in a specialized way while still using the abstract health entity struct

