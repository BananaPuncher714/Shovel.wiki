# GunBase
This module deals with the actual weapons and their firing mechanics. This module required BulletBase to work.

### Required Settings:
```YAML
item:
    material: [Bukkit material name] - Must be a valid Material name, such as GOLD_SPADE or IRON_HOE
    data: [the data value] - Can be used to get stuff like colored wool
bullet:
    type: [The identifier of a BulletBase instance] - Must be a valid BulletBase in order for this gun to get loaded!
```
## Bases:
### AutomaticWeapon
This is the base for creation of all shotguns, semi automatics, and automatic weapons. The name may be misleading, but it is what this base is intended to make.
```YAML
bullet:
    amount: [the amount of bullets to shoot] - This should not be too high(10e51)!
recoil: [the amount of recoil the player receives] - 1 means a very large amount of recoil(20+ blocks) so keep it small like .1
shoot-delay: [The delay in ms before they can shoot again] - The fastest a player can shoot is 50ms because that's how long a tick is, so 0 means they will shoot every tick
display-name: [The name of the item they can receive] - This is the name of the item that is given with the /weapon get command. Note that renaming an item to have the same name does NOT turn it into a gun!
spray:
    degree: [The degree of spray] - This is the maximum amount of deviation in degrees from the direction the player is looking. Unlike CrackShot, shooting in small bursts is FAR more effective than shooting continuously
    delay: [The amount in ms until the spray reaches max] - This is the delay in ms before the spray from the weapon gets to the peak of inaccuracy. This is what makes shooting in small bursts better.
    bullet-recoil-degree: [Amount of bullet recoil in degrees] - This is the amount of recoil the bullets receive after firing too long. Bullets will start shooting higher than the direction the player is looking to simulate "recoil" because moving the player's cursor up is resource intensive.
    bullet-recoil-delay: [Time in ms for the recoil to reach max] - This is the delay in ms until the bullet reaches the maximum degree of recoil. It does not suddenly "jump" to the recoil degree, but gradually moves upwards and stops.
```