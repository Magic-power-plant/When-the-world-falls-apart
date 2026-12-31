---
navigation:
  title: 余烬晶体开采机
  icon: embers:ember_bore
  parent: index.md
  position: 10
item_ids:
  - embers:ember_bore
categories:
  - Embers
---

# 余烬晶体开采机

<ItemLink id="embers:ember_bore" /> 是 Embers 的基础采掘机器，用来从地底挖出余烬晶体、余烬晶体碎片和余烬砂粒。放入燃料并处理好物品输入输出后，它不需要玩家操作就能持续运行。

## 放置与结构

* 开采机本体只占 1 个方块，但放下时会自动在四周生成 **8 个边框方块**，组成 3×3 的底座。边框没有单独的物品，也不能单独合成。放置时 3×3 范围内必须是可以替换的方块。
* 开采机本体的 Y 坐标要求：主世界 **不高于 -57**，下界 **不高于 7**。高于这些高度时，所有开采配方都不会匹配。
* 钻头需要接触基岩：开采机正下方 **3×3×2** 的空间内至少要 **3 块基岩**。最常见的做法是直接贴着基岩层放置。
* 开采机不会真正挖掉基岩。破坏开采机本体时，它的 8 个边框方块也会自动消失。

## 燃料与产出

* 任何熔炉燃料都可以使用（煤、木炭、木板、岩浆桶等）。燃料放入 **第 9 格（槽位索引 8）**。
* 产物进入另外 8 格（槽位索引 0–7），需要用管道、漏斗或其他物品传输方式取出。
* 默认情况下，开采机运行时每 **200 刻（10 秒）** 尝试开采一次，并且运行时每刻消耗 **3 点燃烧值**。这两个数值可以在配置中调整（`emberBore.processTime` 与 `emberBore.fuelCost`）。
* 当前版本中的开采配方：

| 产物 | 权重 |
| --- | --- |
| <ItemLink id="embers:ember_shard" /> | 60 |
| <ItemLink id="embers:ember_crystal" /> | 20 |
| <ItemLink id="embers:ember_grit" /> | 20 |

每次尝试都会先按开采机 X/Z 坐标处的余烬能量密度判定是否成功，再在匹配的配方中按权重抽取一个产物。<ItemLink id="embers:atmospheric_gauge" /> 可以查看当前位置的能量密度，<ItemLink id="embers:field_chart" /> 可以扫描周围区域。

## 结构示例

<GameScene zoom="2.5" interactive={true}>
  <ImportStructure src="assets/ember_bore.nbt" />
</GameScene>

## 开掘铲斗组件

把 <ItemLink id="embers:excavation_buckets" /> 贴在开采机顶部。如果开采机上方已经放了 <ItemLink id="embers:mechanical_core" />，就把组件贴在机械核心上，机械核心会把升级转交给开采机。安装后，开采机除了原有的余烬开采配方，还会执行 Embers 的**开掘配方**。一个组件就够用，组件本身不会被消耗。

开掘配方需要的方块必须位于开采机正下方 **3×3×2** 的刀片范围内，这些方块不会被消耗。开掘配方不限制高度和维度，在任何 Y 坐标都能生效，也不会替代原有的余烬开采配方。

### 新增配方

| 产物 | 刀片范围内需要的方块 | 触发概率 | 权重 |
| --- | --- | --- | --- |
| <ItemLink id="minecraft:gravel" /> | 至少 5 个 `#forge:gravel` | 0.9 | 50 |
| <ItemLink id="minecraft:flint" /> | 至少 5 个 `#forge:gravel` | 1.0 | 5 |
| <ItemLink id="minecraft:snowball" /> | 至少 5 个 `#embers:snow`（雪块） | 0.9 | 50 |

对应的配方 ID 是 `minecraft:boring/gravel`、`minecraft:boring/flint` 和 `minecraft:boring/snowball`。

### 开掘铲斗组件配方

<RecipeFor id="embers:excavation_buckets" />

## 配方

### 余烬晶体开采机

<RecipeFor id="embers:ember_bore" />

### 方镁矾材料

<RecipeFor id="embers:caminite_blend" />

<RecipeFor id="embers:caminite_brick" />

<RecipeFor id="embers:caminite_bricks" />

带有 `#forge:ingots/copper`、`#forge:plates/lead` 这类标签的材料，可以由整合包内任意提供对应标签的模组物品来满足。
