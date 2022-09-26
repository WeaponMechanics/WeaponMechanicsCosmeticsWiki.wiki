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
      Break_Blocks: <true/false>
      Ticks_Before_Regenerate: <ticks>
      Damage_Per_Hit: <amount>
      Default_Block_Durability: <amount>
      Blacklist: <true/false>
      Drop_Broken_Block_Chance: 50%
      Block_List:
        - <material*> <durability>
      Shots_To_Break_Blocks:
        - <material*> <durability*>
``` 

#### `Muzzle_Flash`: \<true/false\>
When set to `true`, the weapon will spawn and instantly destroy a fake torch. Player's who use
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
This allows you to control how bullets damage blocks. If you want blocks to appear cracked after being shot,
you can use this feature. Additionally, you can use this feature to break blocks. For example, you may want
to let bullets break glass in 1 shot, but only break bricks after 100 shots. 

* `Break_Blocks`: 
  * `true` if you want blocks to break.
  * `false` will only show the block crack effect.
* `Ticks_Before_Regenerate`:
  * The time, in ticks, before the blocks may regenerate.
  * Only use this when `Break_Blocks: true`
  * Use `-1` for the blocks to never regenerate (This will cause griefing!)
  * Consider using [world guard flags](https://github.com/WeaponMechanics/MechanicsMain/wiki/Addons#worldguard) to prevent damage in regions.
* `Drop_Broken_Block_Chance`:
  * The chance of spawning an item from breaking a block. 
  * This probably shouldn't be used with `Ticks_Before_Regenerate`, since the block will be duplicated.
  * Set this to a number between 0.0 and 1.0.
* `Damage_Per_Hit`: 
  * How much damage to deal to the block. Defaults to 1.
* `Default_Block_Durability`:
  * Default durability of each block that isn't defined in `Block_List`. Defaults to 1.
* `Blacklist`:
  * If true, blocks in `Block_List` cannot be broken (and `Shots_To_Break_Blocks` will be
  used for block durability since they can't be added to the `Block_List`).
  * If false, only blocks in `Block_List` can be broken.
* `Block_List`:
  * List follows format: `<Material>:<Data>~<Integer>`.
  * See [Materials for your version](https://github.com/WeaponMechanics/MechanicsMain/wiki/References#materials).
  * Examples:
    * `- DIRT` Destroys dirt with one shot.
    * `- OBSIDIAN~5` Destroys obsidian with 5 shots.
    * `- STAINED_GLASS_PANE~1` Destroys all stained-glass panes with 1 shot (`1.12` and lower).
    * `- STAINED_GLASS_PANE:7~2` Overrides ^, destroys gray stained-glass panes with 2 shots (`1.12` and lower).
    * `- GRAY_STAINED_GLASS_PANE` Destroys gray stained-glass panes with 1 shot (`1.13` and higher).
* `Shots_To_Break_Blocks`:
  * Same thing as `Block_List`, but is only used if `Blacklist: true`.

In this example, bedrock, obsidian, and netherite cannot be damaged. Any material that has "glass"
in the name is broken in 2 shots, except for any material with "glass_pane" in the name, which can
be broken in 1 shot. Any material with "wood" in the name can be broken in 6 shots, and dirt can be
broken in 4 shots. All other materials can be broken in 12 shots. 10 seconds after a block is broken,
it is regenerated.
```yaml
    Block_Damage: 
      Break_Blocks: true
      Ticks_Before_Regenerate: 200 # 10 seconds
      Blacklist: true
      Default_Block_Durability: 12
      Block_List:
        - bedrock
        - obsidian
        - netherite_block
      Shots_To_Break_Blocks:
        - $glass 2
        - $glass_pane 1
        - $wood 6
        - dirt 4
```