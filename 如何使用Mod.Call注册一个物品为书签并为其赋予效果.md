灾熵1.569版本添加了注册书签和书签射弹效果的ModCall，你可以使用它们来使任何物品变为书签！

·RegisterBookMark
你可以使用CalamityEntropy的Call方法标注一个物品为书签：
```csharp
Call("RegisterBookMark", objects)
```
objects是一个Dictionary<string, object>
Dictionary<string, object>是一个可以包含书签信息和效果的字典

| 名称                     | 类型                 | 必填 | 描述                              
|------------------------|--------------------|----|---------------------------------|
| ItemType               | int                | 是  | 设为书签物品的ID  |
| Texture                | Asset<Texture2D>   | 是  | UI中的书签贴图，通常大小为16x26   |
| EffectName             | string             | 否  | 书签射弹效果名，你可以自定义一个效果        |
| ModifyStat_Damage      | Func<float, float> | 否  | 调整射弹伤害倍率，初始为1，传入当前的倍率，需返回调整后的值    |   
| ModifyStat_Knockback   | Func<float, float> | 否  | 同上，但调整击退倍率            |
| ModifyStat_ShootSpeed  | Func<float, float> | 否  | 同上，但调整射弹速度倍率         |
| ModifyStat_Homing      | Func<float, float> | 否  | 调整射弹追踪速度，默认为0          |
| ModifyStat_Crit        | Func<float, float> | 否  | 调整射弹暴击率，默认为0，1为100%暴击，会加上玩家的暴击率 |
| ModifyStat_HomingRange | Func<float, float> | 否  | 调整射弹追踪范围|
| ModifyStat_PenetrateAddition | Func<int, int> | 否  | 调整射弹穿透加成，默认为0，这个值会加在射弹的穿透上|
|ModifyStat_AttackSpeed | Func<float, float>  | 否 | 调整射速 |
|ModifyStat_ArmorPenetration| Func<int, int?> | 否 | 调整护甲穿透，默认为0 |
| ModifyStat_LifeSteal | Func<int, int>  | 否 | 调整射弹吸血，默认为0 |
| ModifyProjectileType | Func<int, int> | 否 | 改变射弹类型，默认为-1，即不变 |
| ModifyBaseProjectileType | Func<int> | 否 | 改变原始射弹类型，默认为-1，即不变，与上面的区别为部分改变攻击方式的书签会发射此射弹，如星辉书签，而泰拉书签则是更改此条目|
| ModifyShootCooldown | Func<int, int> | 否 | 调整射击冷却，和射速的区别是部分接受攻速加成的书签不接受此加成，传入当前射击冷却（帧为单位），返回调整后的值 |

你可以用RegisterBookMarkEffect来注册书签的射弹效果：
| 名称                     | 类型                 | 必填 | 描述                              
|------------------------|--------------------|----|---------------------------------|
| Name  | string | 是 | 该效果的名称，不可重复，可填入RegisterBookMark的EffectName |
| OnShoot | Action<ModProjectile> | 否 | 每次发射调用一次，可能有多个射弹，但此方法只会被执行一次，参数为书的手持射弹 |
| OnActive | Action<ModProjectile> | 否| 当激活书的时候调用一次此方法 |
| OnProjectileSpawn | Action<Projectile, bool> | 否 | 当一个带有此效果的EBookBaseProjectile子类射弹被射出调用此方法（可接受书签效果的射弹都是这个类的子类，包括激光类型射弹），参数1为被发射的射弹， 参数2为是否是射弹发射者的客户端（如果需要生成衍生弹幕，需要判断是否为发射者客户端，类似Projectile.owner = Main.myPlayer） |
| UpdateProjectile | Action<Projectile, bool> | 否 | 参数同上，为射弹和是否为发射者客户端，此方法每帧被带有此效果的射弹执行 |
| OnHitNPC | Action<Projectile, NPC, int> | 否 | 带有此效果的射弹击中NPC后执行一次，参数1为此射弹，参数2为击中的目标，参数3为实际造成的伤害 |
| ModifyHitNPC | Action<Projectile, NPC, NPC.HitModifiers> | 否 | 和ModProjectile的ModifyHitNPC效果一致， 参数1为此射弹 |

另外，你可以用
```csharp
Call("IsBookMark", item)
```
来检查Item是否为一个书签
