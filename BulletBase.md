# Module: BulletBase
BulletBase is a module for other modules such as GunBase to shoot bullets.
Note that Fireball type projectiles may not conform to speed restraints as well as snowballs, arrows, and eggs!
### Required Settings:  
```YAML
projectile-type: [projectile type] - ex. Snowball, Arrow, WitherSkull, SmallFireball. Note that this is CaSeSeNSiTiVe!  
max-ticks: [maximum ticks a bullet can live]  
gravity: [true or false]  
damage: [amount of damage] - Currently this bypasses armor, only resistance can provide protection  
explosive:
    enabled: [true or false]  
    power: [power of the explosion] - This is based off Minecraft's explosion power, 4.9 would be the equivalent of tnt
```

# Bases
## StandardBullet:
The standard bullet that shoots in straight lines. This works well with just about any projectile
```YAML
speed: [the speed of the projectile] - values over 4.5 may not appear to shoot in the right direction, this is a minecraft bug and cannot be fixed.  
```
## BouncingBullet:
Bouncing bullets?! What is this!?! This may NOT work with Fireball type projectiles!
```YAML
max-bounces: [amount of bounces] - Each bullet will bounce this amount of times until dying. This may not work so well with explosions.  
bounce-reduction: [a percentage] - Specifies how high the projectile will bounce back after hitting something. .5 is half as high, and 2 is twice as high.  
```
## HomingBullet:
What you've always dreamed of... 360 no scoping like a pro.
```YAML
speed: [the speed of the projectile] - values over 4.5 may not appear to shoot in the right direction, this is a minecraft bug and cannot be fixed.
homing:
    accuracy: [percentage] - A value of 1 means it will home very accurately. A smaller value of .15 means it will hardly home.
    degree: [degree] - The maximum amount of degrees that you can be looking away from, so 360 means you can shoot mobs behind you
    max-range: [range] - The maximum distance for your bullets to find a homing target
```