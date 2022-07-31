```yaml
  Cosmetics:
    Muzzle_Flash: <true/false>
    Explosion_Effects: <true/false>
    Splash_Mechanics: <Mechanics>
    Bullet_Zip:
      Maximum_Distance: <distance>
      Mechanics: <Mechanics>
```

#### `Muzzle_Flash`: \<true/false\>
When set to `true`, the weapon will spawn and instantly destroy a fake torch. For player's who use
optifine, they will see a brief flash of light from the gun. *PLAYERS WITHOUT OPTIFINE CANNOT SEE THIS EFFECT!*


#### `Explosion_Effects`: \<true/false\>
When set to `true`, any explosion caused by this gun will have particle/sound effects added. To better
control this feature, configure it in `server > plugins > WeaponMechanicsCosmetics > config.yml`, or check
the [config.yml wiki](main-config). 

#### `Splash_Mechanics`: \<Mechanics\>
These [mechanics](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#mechanics) are played whenever
a projectile from this weapon enters water. It's nice to have a quick splash sound and splash particle. 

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
  * How far away can the player hear the "zip" from. 
  * This **MUST** be a small number... Less then 8 blocks for best results. 
* `Mechanics`: \<Mechanics\>
  * The [Mechanics](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#mechanics) to play.
  * You probably only want to use the `Sounds` mechanic, but you can use the rest.
  * The resource pack comes with a custom sound for this: `custom:fx.whiz`