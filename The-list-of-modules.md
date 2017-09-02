# Modules
This is the list of all modules currently working with Shovel. They may or may not be included with the default installation of Shovel. If you are a developer and you do not see your module listed, you may contact BananaPuncher714#8467 on discord to add your module/bases.
### Required Settings:
This is the list of required settings that an instance needs to have to be loaded properly without errors.
```YAML
identifier: [A name] - This is the name that other modules and Shovel will reference this as
base-name: [The super base] - This is the name of the base(NOT MODULE) that this instance is a copy of.
```
## An example before we start...
Here is a great example of a working configuration file(BulletBase.BouncingBullet.RICOCHET):
```YAML
# START OF REQUIRED UNIVERSAL MODULE SETTINGS
# These settings are required with ALL instances no matter the module
identifier: "ricochet"
base-name: "BouncingBullet"
# END OF REQUIRED UNIVERSAL MODULE SETTINGS

# START OF REQUIRED MODULE(BulletBase) SETTINGS
# These settings are module specific, in this case, for the BulletBase module.
projectile-type: Snowball
max-ticks: 60
gravity: true
damage: 2
explosive:
    enabled: false
    power: 0
# END OF REQUIRED MODULE(BulletBase) SETTINGS

# START OF REQUIRED BASE(BouncingBullet) SETTINGS
# These settings are required for the base which this instance is a copy of.
max-bounces: 5
bounce-reduction: .7
# END OF REQUIRED BASE(BouncingBullet) SETTINGS
```
## The Modules
### Default Modules:
- [BulletBase](https://github.com/BananaPuncher714/Shovel/wiki/BulletBase)
- [GunBase](https://github.com/BananaPuncher714/Shovel/wiki/GunBase)