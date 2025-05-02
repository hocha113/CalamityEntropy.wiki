Here's the English translation of your mod's GitHub Wiki for registering bookmarks:

---

# How to Register an Item as a Bookmark and Assign Effects Using Mod.Call

Calamity Entropy version 1.569 added ModCall functionality for registering bookmarks and bookmark projectile effects, allowing you to turn any item into a bookmark!

## RegisterBookMark
You can mark an item as a bookmark using CalamityEntropy's Call method:
```csharp
Call("RegisterBookMark", objects)
```
objects is a Dictionary<string, object>.

The `Dictionary<string, object>` contains bookmark information and effects:

| Parameter Name         | Type                 | Required | Description                              
|-----------------------|----------------------|----------|---------------------------------|
| ItemType              | int                  | Yes      | The ID of the item to be registered as a bookmark |
| Texture               | Asset<Texture2D>     | Yes      | The bookmark's UI texture (typically 16x26) |
| EffectName            | string               | No       | Custom name for the projectile effect (optional) |
| ModifyStat_Damage     | Func<float, float>   | No       | Adjusts projectile damage multiplier (input current value, return modified value). Default 1. |
| ModifyStat_Knockback  | Func<float, float>   | No       | Adjusts knockback multiplier (same as above) |
| ModifyStat_ShootSpeed | Func<float, float>   | No       | Adjusts projectile speed multiplier |
| ModifyStat_Homing     | Func<float, float>   | No       | Adjusts homing speed (default 0) |
| ModifyStat_Crit       | Func<float, float>   | No       | Adjusts critical strike chance (default 0, where 1 = 100% crit). Stacks with player's crit chance. |
| ModifyStat_HomingRange| Func<float, float>   | No       | Adjusts homing detection range |
| ModifyStat_PenetrateAddition | Func<int, int> | No | Additional projectile penetrations (default 0) |
| ModifyStat_AttackSpeed | Func<float, float>  | No | Adjusts fire rate |
| ModifyStat_ArmorPenetration| Func<int, int?> | No | Adjusts armor penetration (default 0) |
| ModifyStat_LifeSteal | Func<int, int>  | No | Adjusts life steal (default 0) |
| ModifyProjectileType | Func<int, int> | No | Changes projectile type (default -1 = no change) |
| ModifyBaseProjectileType | Func<int> | No | Changes base projectile type (default -1 = no change). Differs from above as some bookmark attacks (like Stellar Bookmarks) use this for their primary attack pattern, while Terra Bookmarks modify this entry. |
| ModifyShootCooldown | Func<int, int> | No | Adjusts shoot cooldown (in frames). Unlike fire rate, some bookmarks don't scale with attack speed bonuses. Input current cooldown, return modified value. |

## RegisterBookMarkEffect
Use this to register custom projectile effects for bookmarks:

| Parameter Name         | Type                 | Required | Description                              
|-----------------------|----------------------|----------|---------------------------------|
| Name                  | string               | Yes      | Unique effect name (matches EffectName in RegisterBookMark) |
| OnShoot               | Action<ModProjectile>| No       | Executed once per shot (even with multiple projectiles). Parameter: the book's held projectile. |
| OnActive              | Action<ModProjectile>| No       | Executed once when the book is activated |
| OnProjectileSpawn     | Action<Projectile, bool> | No | Called when an EBookBaseProjectile-subclass projectile (all effect-compatible projectiles inherit this, including lasers) is fired. Param 1: spawned projectile. Param 2: whether this is the shooter's client (check this for spawning additional projectiles, similar to `Projectile.owner == Main.myPlayer`). |
| UpdateProjectile      | Action<Projectile, bool> | No | Executed every frame by affected projectiles (same parameters as above) |
| OnHitNPC              | Action<Projectile, NPC, int> | No | Triggered when projectile hits an NPC. Param 1: projectile, Param 2: target NPC, Param 3: actual damage dealt. |
| ModifyHitNPC          | Action<Projectile, NPC, NPC.HitModifiers> | No | Functions identically to ModProjectile.ModifyHitNPC. Param 1: projectile, Param 2: target NPC, Param 3: hit modifiers. |

Additionally, you can use:
```csharp
Call("IsBookMark", item)
```
to check if an item is registered as a bookmark.