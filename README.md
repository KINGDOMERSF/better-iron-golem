# Better Iron Golem（更好的铁傀儡）

![logo](logo.png)

Two staffs for **Minecraft 1.20.1 / Forge 47.4.10**: one builds iron golems out of your inventory, one keeps them alive.

两把铁傀儡法杖（Minecraft 1.20.1 + Forge 47.4.10）：一把用背包里的材料"组装"铁傀儡，一把给它们治伤。

---

## Download / 下载

Grab the jar from the [Releases](../../releases/latest) page.
请到 [Releases](../../releases/latest) 页面下载 jar。

## Install / 安装

1. Install Minecraft 1.20.1 and Forge 47.4.10.
2. Put `better_iron_golem-1.0.5.jar` into `.minecraft/mods/`.
3. Launch the `forge-1.20.1-47.4.10` profile.

For a server, put the same jar into the server's `mods/` folder. Clients also need it.

---

## Iron Golem Summon Staff / 铁傀儡召唤法杖

Right-click to build a golem from **4 Iron Blocks + 1 Carved Pumpkin** taken from your inventory. It spawns **2 blocks in front of you**, belongs to you, and will not attack you.

**Nothing is consumed if the materials or the space are missing** — you only get a message telling you what is short. 1 second cooldown.

右键使用，消耗 **4 个铁块 + 1 个雕刻南瓜**，在身前 2 格召唤铁傀儡。材料不足或空间不足时**一个材料都不扣**。冷却 1 秒。

## Iron Golem Heal Staff / 铁傀儡治愈法杖

Right-click to heal damaged iron golems within **10 blocks**. **1 iron ingot per golem**, +**20 health** each. **Iron blocks work too** (1 block = 9 ingots). The golems with the lowest health are healed first; if you cannot afford all of them, only as many as you can pay for are healed.

右键使用，治疗半径 10 格内受伤的铁傀儡：**每只消耗 1 个铁锭、回复 20 血**，也可以用**铁块**付账（1 块 = 9 锭）。血量最低的优先治，材料不够时能治几只治几只。冷却 0.5 秒。

---

## Recipes / 合成配方

![recipes](合成配方.png)

**Summon Staff / 召唤法杖**

```
Poppy     Carved Pumpkin   Poppy
          Diamond Block
Iron Block  Iron Block     Iron Block
```

**Heal Staff / 治愈法杖**

```
Poppy     Carved Pumpkin   Poppy
          Poppy
          Poppy
```

## Compatibility / 兼容性

- ✅ Single player and multiplayer (server-side logic; install on both sides)
- ✅ Backpack mods exposing the Forge `IItemHandler` capability — Sophisticated Backpacks, Traveler's Backpack, etc. Works whether the backpack is in your inventory, worn in the chest slot, or equipped in a Curios slot.
- ⚠️ **Curios** is an optional dependency (only needed for backpack-in-curio-slot support)
- ❌ Shulker boxes and regular chests do not count

- ✅ 单人 / 多人（逻辑在服务端，两边都要装）
- ✅ 背包模组（精妙背包、旅行者背包等）：放物品栏、穿胸甲槽、装 Curios 槽都算
- ⚠️ Curios 是可选前置
- ❌ 潜影盒、箱子里的材料不算

## Screenshots / 截图

![staff](法杖贴图.png)

---

## License / 许可

**All Rights Reserved.** The source code is **not** published in this repository — only the built jar and documentation are provided. Redistribution or reuse of the jar, assets, or code requires the author's permission.

**保留所有权利。** 本仓库不包含源代码，仅提供已构建的 jar 与文档；转载、二次分发或复用需要作者授权。
