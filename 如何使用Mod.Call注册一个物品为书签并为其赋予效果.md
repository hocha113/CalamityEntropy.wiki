# 📖 灾熵书签系统注册指南 (v1.569)

灾熵1.569版本新增了通过ModCall注册书签和书签射弹效果的功能，让你可以将任何物品转化为书签！

---

## 📌 RegisterBookMark - 注册书签物品

使用以下方法将物品注册为书签：

```csharp
Call("RegisterBookMark", Dictionary<string, object> objects)
```

### 📋 参数说明表

| 参数名称                  | 类型                 | 必填 | 详细说明                                                                 |
|--------------------------|----------------------|------|--------------------------------------------------------------------------|
| **ItemType**             | `int`                | ✔️   | 要设为书签的物品ID                                                      |
| **Texture**              | `Asset<Texture2D>`   | ✔️   | UI中显示的书签贴图                                                      |
| EffectName               | `string`             | ❌   | 自定义书签射弹效果名称                                                  |
| ModifyStat_Damage        | `Func<float, float>` | ❌   | 调整射弹伤害倍率(输入当前值，返回修改后值，默认1.0)                      |
| ModifyStat_Knockback     | `Func<float, float>` | ❌   | 调整击退力倍率                                                          |
| ModifyStat_ShootSpeed    | `Func<float, float>` | ❌   | 调整射弹速度倍率                                                        |
| ModifyStat_Homing        | `Func<float, float>` | ❌   | 调整追踪速度(默认0)                                                     |
| ModifyStat_Crit          | `Func<float, float>` | ❌   | 调整暴击率(0-1范围，1=100%，会与玩家暴击率叠加)                          |
| ModifyStat_HomingRange   | `Func<float, float>` | ❌   | 调整追踪范围                                                            |
| ModifyStat_PenetrateAddition | `Func<int, int>` | ❌ | 增加穿透次数(默认0)                                                    |
| ModifyStat_AttackSpeed   | `Func<float, float>` | ❌   | 调整攻击速度                                                            |
| ModifyStat_ArmorPenetration | `Func<int, int?>` | ❌ | 调整护甲穿透值(默认0)                                                  |
| ModifyStat_LifeSteal     | `Func<int, int>`     | ❌   | 调整吸血量                                                              |
| ModifyProjectileType     | `Func<int, int>`     | ❌   | 修改射弹类型(默认-1不修改)                                              |
| ModifyBaseProjectileType | `Func<int>`          | ❌   | 修改基础射弹类型(影响特殊攻击方式，如星辉/泰拉书签)                      |
| ModifyShootCooldown      | `Func<int, int>`     | ❌   | 调整射击冷却时间(帧数，不受攻速加成影响)                                 |

---

## ✨ RegisterBookMarkEffect - 注册射弹效果

为书签注册自定义射弹效果：

### 📋 效果参数表

| 参数名称            | 类型                                  | 必填 | 详细说明                                                                 |
|---------------------|---------------------------------------|------|--------------------------------------------------------------------------|
| **Name**            | `string`                              | ✔️   | 唯一效果标识名(需与RegisterBookMark中的EffectName对应)                   |
| OnShoot             | `Action<ModProjectile>`               | ❌   | 发射时调用一次(即使产生多个射弹)                                         |
| OnActive            | `Action<ModProjectile>`               | ❌   | 书签激活时调用                                                           |
| OnProjectileSpawn   | `Action<Projectile, bool>`            | ❌   | 当EBookBaseProjectile子类射弹生成时调用<br>参数1: 射弹实例<br>参数2: 是否在发射者客户端 |
| UpdateProjectile    | `Action<Projectile, bool>`            | ❌   | 每帧更新射弹状态(参数同上)                                               |
| OnHitNPC            | `Action<Projectile, NPC, int>`        | ❌   | 击中NPC时调用<br>参数1: 射弹<br>参数2: 目标NPC<br>参数3: 实际伤害值       |
| ModifyHitNPC        | `Action<Projectile, NPC, HitModifiers>` | ❌ | 修改命中效果(与ModProjectile.ModifyHitNPC行为一致)                       |

---

## 🔍 实用方法

检查物品是否为书签：
```csharp
bool isBookmark = Call("IsBookMark", Item item);
```

---

> 💡 **提示**：所有委托参数都是可选参数，只需设置你需要自定义的效果即可。效果名称(Name)必须唯一且不能重复使用。