A game world is referred to as a "Map", to avoid confusion with the [ECS world of Bevy](https://docs.rs/bevy/0.15.1/bevy/ecs/prelude/struct.World.html).

A world consists of three different types of [Entity](https://docs.rs/bevy/0.15.1/bevy/ecs/entity/index.html): Wanderers, Structures, and Terrain.

# Wanderers
Wanderers are entities that are fully mobile. They must have a [Transform](https://docs.rs/bevy/0.15.1/bevy/prelude/struct.Transform.html) so that they can have a location in the world. No other components are required.

Wanderers are typically used for things like Players and Mobs.

# Terrain
Terrain is a solid surface made up of blocks. Individual blocks are not individual entities, but instead are grouped up into chunks of blocks. These chunks are entities.

# Structures
Structures are entities that have a position in space but are locked to the terrain coordinate system. They can be multiple blocks in size, but each axis of their size must be a multiple of 1 block. Their axis of their position must also be a multiple of 1 block.

While not mobile, structures can have complex state and behavior, making them ideal for things like storage crates and interactive machines.

# Terrain Space
Terrain is typically thought of as being locked to Cartesian coordinates, but the most unique feature of this engine is for clusters of terrain (and the structures attached to it) to be able to break from the Cartesian coordinate system. A cluster of blocks that are all on the same Cartesian system is called a Terrain Space. The global terrain is one terrain space, and all other clusters of mobile blocks are also terrain spaces.