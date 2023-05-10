# The level

The level is a randomly generated collection of rooms and corridors. Everytime a new session is loaded, so is the level generated completly new with different amount of enemies, their location and composition. 
Each level has a portal to the boss room, which is located furthest from the player spawn point. Since the level layout is quite chaotic, this usually means that the player will have to traverse quite a bit of the level in order to find it.

![image](https://github.com/Medvegalis/ProjectP/assets/98412351/b7ccc7e8-a5a3-454b-8dc3-38cf64fefb90)

***

## The mechanics of how does level generation work

In order to generate the level, multiple algorithms are being used in cojunction to achieve it. Firstly, the Random Walk algorithm, which, given a starting point will walk in any direction for a total sum of movement. Secondly, Corridor first algorithm, which is a modified Random walk algorithm that walks in single direction for more than a single movement. Room binary space partitioning is what allows the rooms to be generated and lastly, the Dijksta algorithm, used to indicate different room color in Gizmo view by selecting the starting vertex the player spawn point

![image](https://github.com/Medvegalis/ProjectP/assets/98412351/02f7fcfa-20f8-410f-a323-2a092aa6dd4a)

The culmination of all these algorithms is a result - a generated level layout that is traversable by the player and that has potential for room systems, different implementations and prefab placement

***

## Prefab placement

There are items scattered along the entire level layout: tables, barrels, torches. This is achieved by calculating all neighbour positions and corridors, in order to make the level traversable and not blocked by the item.

![image](https://github.com/Medvegalis/ProjectP/assets/98412351/5b5d6c14-3fd9-41b9-b9f7-26f6eff471f9)


