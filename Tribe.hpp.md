Tribes are objects which are spawned when the world is created.

# Implements

* [[WorldObjectGlobal.hpp]]
   * Must have an x,y coordinate.
   * Must return a texture to display.
* [[TableInterface.hpp]]
   * Must return strings in response to queries.

# Contains

* Name - The name of the tribe.
* A unique colour to identify it.
* A race enum (DWARVEN/HUMAN/ELVEN).
* A pointer to the World.
* A list of all tile coordinates claimed by the tribe.

# Virtual functions

## Wander
A function called when the Tribe has no other useful action to perform. The Tribe will move to another tile.

# Child classes

* [[Tribe_Human.hpp]]
* [[Tribe_Dwarven.hpp]]
* [[Tribe_Elven.hpp]]