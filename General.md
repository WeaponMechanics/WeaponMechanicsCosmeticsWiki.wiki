```yaml
  Cosmetics:
    Muzzle_Flash: <true/false>
    Hit_Marker: <message>
    Splash_Mechanics: <Mechanics>
    Bullet_Zip:
      Maximum_Distance: <distance>
      Sounds:
        - <sound*> <volume*> <pitch*> <delay> <randomness>
    Block_Damage:
      Ticks_Before_Regenerate: <ticks>
      Drop_Broken_Block_Chance: <Chance>
      Damage_Per_Hit: <Integer>
      Default_Block_Durability: <Integer>
      Default_Mode: <CANCEL/BREAK/CRACK>
      Default_Mask: <Material>
      Blocks:
        - <Material*> <CANCEL/BREAK/CRACK*> <ShotsToBreakBlock> <Mask>
``` 

#### `Muzzle_Flash`: \<true/false\>
When set to `true`, the weapon will spawn and instantly destroy a fake torch. Players who use
[Optifine](https://optifine.net/downloads) will see a brief flash of light from the gun. *PLAYERS WITHOUT OPTIFINE CAN NOT SEE THIS EFFECT!*

Note that if the shooter looks at their feet while shooting, they will probably see this torch for 50 milliseconds.
If this bothers you or your users, I recommend setting this to `false`. 

#### `Hit_Marker`: \<message\>
Spawns a temporary fake armorstand which shows how much damage was dealt by a hit. You can use the `%damage%` variable
for the amount of damage rounded to 2 decimal places. You can use [color codes](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#Message-Color-Codes). 

Example: `<red>%damage%`

#### `Splash_Mechanics`: \<Mechanics\>
These [mechanics](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#mechanics) are played whenever
a projectile from this weapon enters the water. It's nice to have a quick splash sound and splash particle. 

```yaml
    Splash_Mechanics:
      Sounds:
        - entity_generic_splash 1 1.85 0 0.15
      Particles:
        Particle_1:
          Type: WATER_SPLASH
          Count: 20
          Noise: 0.2-0.2-0.2
```

#### `Bullet_Zip`:
When a bullet flies past your ear, since it is moving so fast, you hear a ["zip" sound](https://youtu.be/ZpCu4bEUuQM?t=163).
This adds an important layer of immersion to your guns... It allows players to "feel" the bullets flying past them. 

* `Maximum_Distance`: \<distance\>
  * Defines how far away can the player hear the "zip" from. 
  * This **MUST** be a small number... Less than 8 blocks for best results. 
* `Sounds`: \<Mechanics\>
  * The [Sounds](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#sounds-string-list) to play.
  * The resource pack comes with a custom sound for this: `custom:fx.whiz`

```yaml
    Bullet_Zip:
      Maximum_Distance: 4.0
      Sounds:
        - custom:fx.whiz 1 1 0 0.02
```

#### `Block_Damage`:
`Block_Damage` allows control over how damage applies to blocks. For example, if you only
want blocks to crack instead of break, or if you want blocks like stone/concrete/bricks/etc to take
more damage before breaking.

You can change block damage particles/sounds for all weapons in the `config.yml` section. 

* `Ticks_Before_Regenerate`:
  * The time, in ticks, before the broken block will regenerate. 
  * Delete this line if you don't want blocks to regenerate (This causes permanent damage!).
  * 1 minute = 60 * 20 = 1200 ticks. 
* `Drop_Broken_Block_Chance`:
  * The chance of spawning an item from breaking a block. 
  * This probably shouldn't be used with block regeneration (Since the block might regenerate AND drop).
  * Set this to a number between 0% and 100% (**make sure to include the %**)
* `Damage_Per_Hit`: 
  * How much damage to deal to the block. Defaults to 1.
* `Default_Block_Durability`:
  * Defines how many hits it takes to break blocks. 
  * This can be overridden per block in the `Blocks` list.
* `Default_Mode`:
  * Defines how blocks should be damaged.
  * `CANCEL`: Don't apply any damage to blocks.
  * `CRACK`: Show block cracking animation, but don't break the blocks.
  * `BREAK`: Show block cracking animation, then break the blocks. 
  * This can be overridden per block in the `Blocks` list.
* `Default_Mask`:
  * Defines the [material](References#materials) used to replace the block.
  * Default value is `AIR`, which just breaks the blocks.
  * For paintball-style guns, you could set this to `RED_CONCRETE`.
  * This can be overridden per block in the `Blocks` list.
* `Block_List`:
  * Format is: `<Material> <CANCEL/CRACK/BREAK> <Integer>~<Material>`
  * See [Materials for your version](References#materials).
  * Examples:
    * `- BEDROCK CANCEL` Stops bedrock from being broken
    * `- DIRT BREAK` Destroys dirt with one shot.
    * `- OBSIDIAN CRACK 5` Shows the full crack animation after 5 shots but doesn't break.
    * `- GRAY_STAINED_GLASS_PANE BREAK 1 DIRT` Destroys gray stained-glass panes and replaces it with dirt with 1 shot (`1.13` and higher).
    * `- $glass BREAK 2` breaks all glass block types in 2 shots.

In this example, bedrock, obsidian, and netherite cannot be damaged. Any material that has "glass"
in the name is broken in 2 shots, except for any material with "glass_pane" in the name, which can
be broken in 1 shot. Any material with "wood" in the name can be broken in 6 shots, and dirt can be
broken in 4 shots. All other materials cannot be broken, but they appear to take 12 shots of damage
and show the crack animation. 10 seconds after a block is broken, it is regenerated.
```yaml
    Block_Damage: 
      Ticks_Before_Regenerate: 200  # 10 seconds
      Default_Block_Durability: 12
      Default_Mode: CRACK
      Blocks:
        - bedrock CANCEL
        - obsidian CANCEL
        - netherite_block CANCEL
        - $glass BREAK 2
        - $glass_pane BREAK 1
        - $wood BREAK 6
        - dirt BREAK 4
```