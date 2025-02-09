# Objectives

This mod is used to move a set of entities to a new location.
Can move belt.

# To use it:

- For a single entity, select an entity and use CONTROL+ARROWS to move the selection to a new location, CONTROL+ENTER to do real move.

- Use the move selection tools to select entities (SHIFT to unselect)
- Use CONTROL+ARROWS to move the selection to a location (or move your character)
- CONTROL+ENTER to do real move

# Interface

For modded entities, by default, the mod will move all entities inside the selected one.

For more complex processing, the interface "factory_organizer" expose those methods:

- add_forbidden(entity_name : string) : register entity name that will cancel the operation
- add_not_moveable(entity_name : string) : register entity name that will not be moved
- add_collect_method(entity_name : string, interface : string, method : string) : register an interface and a method to collect object for a move
   * collect( entity:LuaEntity) : LuaEntity[]
- add_preteleport_method(entity_name : string, interface : string, method : string) : register an interface and a method called just before teleportation
- add_teleport_method(entity_name : string, interface : string, method : string) : register an interface and a method called just after teleportation                      







