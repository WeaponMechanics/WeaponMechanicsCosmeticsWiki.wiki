[![video](https://user-images.githubusercontent.com/43940682/184519185-6b1576b2-2055-4c64-a98d-c0544b56df1b.png)](https://www.youtube.com/watch?v=7ahIFxiihd0)

```yaml
  Trail:
    Distance_Between_Particles: <distance>
    Hide_Trail_For: <distance>
    Shape: <LINE/SPIRAL/POLAR>
    Shape_Data:
      Radius: <distance>
      Points: <amount>
      Loops: <amount>
      Function: <String>
      Cache: <true/false>
    Particle_Chooser: <STOP/RANDOM/LOOP>
    Particles:
      Particle_1: <Particle>
      Particle_2: <Particle>
      etc: ...
```
#### `Distance_Between_Particles`: \<distance\>
This is the distance, in blocks, between each particle spawn. Usually you wan this number to be less then `1.0`.
Using a very small number, like `0.001`, may allow you to create a "perfect line", but it may cause both server/player
lag. 

#### `Hide_Trail_For`: \<distance\>
This is the distance, in blocks, before the trail starts showing particles. This creates a small gap between the
shooter and the trail, so it doesn't cover the player's screen. Defaults to `0.5` blocks. I recommend a value between
`0.5` and `1.5`, but you can set this number as high as you want. 

#### `Shape`: \<LINE/SPIRAL/POLAR\>
Defines the shape of the trail. For most use cases, you would only ever want to use `LINE`. However,
the other options are great for magic/energy type weapons.

* `LINE`: 
  * Straight line of particles, perfectly following the path of the projectile.
  * Takes no arguments.
* `SPIRAL`: 
  * A circle of particles traveling around the path of the projectile. 
  * Takes the arguments: `Radius`, `Points`, and `Loops`.
* `POLAR`: 
  * A custom spiral function... Good for flowers or other effects. 
  * Takes the arguments: `Radius`, `Points`, `Function`, and `Cache`.

#### `Shape_Data`:

* `Radius`: How far away from the projectile to spawn the spiral particles
* `Points`: How many points will the circle have. Bigger numbers = more detail. Recommend 16 or higher. 
* `Loops`: How many spirals to have. 
* `Function`: A polar equation, supports math operations. Try `"2 * cos(4 * theta)"`.
* `Cache`: Use true to calculate the values once and store them. 99% of the time, you want this to be true.

#### `Particle_Chooser`: \<STOP/RANDOM/LOOP\>
Defines how to choose particles from the following list.

* `STOP`: After we reach the last particle in the list, just repeat that last particle over and over.
* `RANDOM`: Always choose a random particle from the list.
* `LOOP`: After we reach the last particle in the list, restart at the beginning. 

#### `Particles`:
This is a list of particles that will be spawned to visualize the trail. Check out the 
[Particle Serializer (below)](#Particle-Serializer) to learn how to create particles. 

## Particle Serializer
Particles in Minecraft are *very extensive*, and unfortunately, *very confusing*. We've coded a system that
automatically checks for potential mistakes that you've made. 

I want to thank [Esophose and his Particle Guide](https://www.spigotmc.org/threads/.343001/) for compiling
all of the information on the different kinds of particles! I could not have coded this without it. 

```yaml
Particle:
  Type: <String>
  Color: <ColorSerializer> # Can be used with REDSTONE, MOB_SPELL, DUST_COLOR_TRANSITION
  Fade_Color: <ColorSerializer> # Can only be used with DUST_COLOR_TRANSITION particles
  Size: <Decimal> # Can be used with REDSTONE, or DUST_COLOR_TRANSITION
  Count: <Integer> # usually the player should not define this
  Noise: <x-y-z>
  Velocity: <x-y-z>
  Material_Data: <ItemSerializer>
  Always_Show: <true/false>
```
#### `Type:` \<String\>
Which particle would you like to use? [Click here](https://github.com/WeaponMechanics/MechanicsMain/wiki/References#particles) 
for a full reference (Make sure to click on *YOUR* version). 

#### `Color`: \<Color\>
Some particles have the ability to be colored. Specifically, the `DUST_COLOR_TRANSITION`, `REDSTONE`, and `SPELL_MOB`
particles can be colored. For more information on colors, check out the [wiki on colors](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#color-serializer). No, fireworks and notes can
not be recolored, they're very 'weird'.

#### `Fade_Color`: \<Color\>
The `DUST_COLOR_TRANSITION` particle can additionally fade into a new color. It will start as `Color`, then gradually 
change into `Fade_Color`. For more information on colors, check out the [wiki on colors](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#color-serializer).

#### `Size`: \<Decimal\>
The `DUST_COLOR_TRANSITION`, and `REDSTONE` particles can be resized. `1.0` is the default size. A value between
`0.0` and `1.0` is recommended, and it will make the particle smaller.

#### `Count`: \<Integer\>
Defines the number of particles to spawn. Due to nonsense in Minecraft code, when you only want to spawn 1 particle, simply
don't include this option. Delete the line. It will save you many headaches. If you want to spawn more then 1 
particle at a time, **WARNING**, you will **NOT** be able to use `Velocity`, or `Color` (For the `SPELL_MOB` particle *only*).
If this sounds confusing, I understand. I'll gladly help you out in [our Discord](https://discord.gg/ERVgpfg).

To re-iterate, if you only want 1 particle, just delete this line.

#### `Noise`: \<x-y-z\>
Defines how randomly to spread out the particles. Should be positive numbers. For example, `Noise: 1-2-1` will spread the 
particles out 1 block horizontally, and 2 blocks vertically. This feature should probably only be used when `Count > 1`.
This feature cannot be used along with `Velocity`.

#### `Velocity`: \<x-y-z\>
Defines the motion of the particles after they spawn.
This feature cannot be used along with `Noise`. This feature can NOT be used when spawning multiple particles.

#### `Always_Show`: \<true/false\>
If set to `true`, the player will always see this particle, regardless of distance. `false` will let spigot not show the particle
if it gets too far away from the player. `true` is the default and recommended value. 
