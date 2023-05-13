This page will give a brief view of the player. Visually, the player sprite is a cook. The player can wield 2 weapons and change them.
The default weapon is the _bow_, the player has infinite arrows. After defeating enemies the player gains experience, that is demonstrated in this little picture:  

![image](https://github.com/Medvegalis/ProjectP/assets/98412351/d12120fa-71b3-4d97-a806-0143b478ab99)

After gaining enough experience points, a prompt is shown to the player with skill choices. At the moment of this writing, 2 skills are available:
* Multishot - with this skill, the player shoots multiple arrows at the same time
* Projectile speed - with this skill, the projectiles emitted from the player are faster

By default, the player has 2 health points that can be upgraded permanently in the hub via _upgrade table_

![image](https://github.com/Medvegalis/ProjectP/assets/98412351/07142eb9-1e8f-4935-9dff-5c7f5228f95e)

## Movement

***

The player has two modes of traversing the level: _walking_ and _dashing_. Walking is the standard way of moving by user input _WASD_, dash is more special in that it introduces invincibility frames. Dash is initiated by user input _Shift_. Dash is used to gain invincibility frames and to move across one axis in flash motion.

