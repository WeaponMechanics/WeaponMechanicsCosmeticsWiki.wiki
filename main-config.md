This wiki page gives information for the main `config.yml` file. While this page may be helpful for you, you can
also find comments in the `config.yml` which include good enough information to explain each feature. 

## Explosion Effects
Explosion Effects are used whenever a weapon triggers an [explosion](https://github.com/WeaponMechanics/MechanicsMain/wiki/Explosion). 
These are mostly just simple particle effects that enhances the explosion and makes it look better.

```yaml
Explosion_Effects:
  Explosion_Particle_Density: <percentage>
  Explosion_Particle_Spread: <decimal>
  Smoke_Particle_Density: <percentage>
  Weapon_Blacklist:
    - <weapon>
  Falling_Block_Break:
    Spread: <decimal>
    Amount: <int>
    Play_Break_Sound: <true/false>
  Falling_Block_Dust:
    Spread: <decimal>
    Amount: <int>
```

* `Explosion_Particle_Density`: A number `0..1` that determines how often to spawn an explosion particle. Default is `0.25`.
* `Explosion_Particle_Spread`: The distance, in blocks, to randomly move the particle. Default is `1.0`. 
* `Smoke_Particle_Density`: A number `0..1` that determines how often to spawn a smoke particle. Default is `0.45`.
* `Weapon_Blacklist`: A list of weapons that shouldn't have these effects applied to their explosions. 

#### `Falling_Block_Break`:
Explosions can spawn [falling blocks](https://github.com/WeaponMechanics/MechanicsMain/wiki/Explosion#block_damage). These
are effects that are applied to the falling blocks breaking. 

* `Spread`: The distance, in blocks, to randomly move the particles. Default is `0.35`.
* `Amount`: The amount of particles to spawn. Default is `20`.
* `Play_Break_Sound`: Use `true` to play the block breaking sound when the falling blocks hit the ground.

#### `Falling_Block_Dust`:
Explosions can spawn [falling blocks](https://github.com/WeaponMechanics/MechanicsMain/wiki/Explosion#block_damage). These
are effects that are applied to as those blocks are falling. Personally, I do not like how these particles look (the color
of the dust doesn't always match up nicely), so I like to disable this feature. 

* `Spread`: The distance, in blocks, to randomly move the particles. Default is `0.3`.
* `Amount`: The amount of particles to spawn. Default is `1`. Set to `0` to disable. 


## Block Sounds
These are sounds played whenever a projectile hits a block. This is very nice "feedback" to the player. If a bullet
hits nearby them, they can be alerted through a natural sound.

```yaml
Block_Sounds:
  Type: <BREAK, STEP, PLACE, HIT, FALL>
  Default_Randomness: <decimal>    # should be very small... 0.02 for example
  Activate_Warden: <true/false>
  Overrides:
    - <material> <sound> <volume> <pitch> <randomness>
  Material_Blacklist:
    - <material>
  Weapon_Blacklist:
    - <weapon>
```

* `Type`: The default sound type for each block. I personally like `BREAK` and `PLACE`. Default is `BREAK`. 
* `Default_Randomness`: A small number that varies the pitch of the sound. Default is `0.02`.
* `Activate_Warden`: An experimental feature that alerts the warden to those block sounds. Default is `true`.

#### `Overrides`
This is a list of materials that should have their sound replaced with a custom sound. Sometimes, a sound
isn't "good enough" by default, so we like to override the sound with something more impactful. You may
also use custom sounds here. We included `custom:fx.ricochet` in the texture pack for you to use!

The format is: `<material> <sound> <volume> <pitch> <randomness>`
Default is:
```yaml
  Overrides:
    - "diamond_block custom:fx.ricochet 1 1 0.01"
    - "iron_block custom:fx.ricochet 1 1 0.01"
    - "$glass block_glass_break 1 1.3 0.01"
```

#### `Material_Blacklist`
This is a list of materials that should have NO sound. For example, for the 1.19 warden, I recommend using `$wool`
since players can walk on wool and carpets without making any sounds.

The format is: `<material>`
Default is:
```yaml
  Material_Blacklist:
    - $wool
```

#### `Weapon_Blacklist`
This is a list of weapons that should completely ignore this feature. For example, grenades probably shouldn't make such
impactful sounds when they hit something. 

The format is: `<weapon>`
Default is:
```yaml
  Weapon_Blacklist:
    - Airstrike
    - Cluster_Grenade
    - Flashbang
    - Grenade
    - Semtex
```
