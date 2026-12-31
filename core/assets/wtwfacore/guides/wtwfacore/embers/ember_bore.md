---
navigation:
  title: Ember Bore
  icon: embers:ember_bore
  parent: index.md
  position: 10
item_ids:
  - embers:ember_bore
categories:
  - Embers
---

# Ember Bore

The <ItemLink id="embers:ember_bore" /> is the basic Ember-generating machine of Embers. It digs Ember Crystals, Ember Shards and Ember Grit out of the ground from a position near bedrock. Once it has fuel and its items are being moved, it runs without any player interaction.

## Placement and structure

* The bore itself occupies one block, but placing it automatically creates the **eight Ember Bore Edge blocks** around it, forming a 3×3 footprint. The edge blocks cannot be obtained or crafted separately. The 3×3 area must be replaceable when the bore is placed.
* The bore's Y coordinate must be **-57 or lower in the Overworld**, and **7 or lower in the Nether**. Above those heights none of the boring recipes match.
* The drill needs bedrock: at least **3 bedrock blocks** must be inside the **3×3×2** space directly below the bore. Placing the bore right on top of the bedrock layer is the usual setup.
* The bore does not actually break the bedrock. Breaking the bore removes its eight edge blocks automatically.

## Fuel and output

* Any furnace fuel works (coal, charcoal, planks, lava buckets, etc.). Fuel goes into **slot 9 (slot index 8)**.
* Products go into the other eight slots (indexes 0–7) and have to be pulled out with pipes, hoppers or similar.
* By default the bore tries to dig once every **200 ticks (10 seconds)** while it is running, and consumes **3 burn units per tick**. Both values are configurable (`emberBore.processTime` and `emberBore.fuelCost`).
* Boring recipes available in this version:

| Output | Weight |
| --- | --- |
| <ItemLink id="embers:ember_shard" /> | 60 |
| <ItemLink id="embers:ember_crystal" /> | 20 |
| <ItemLink id="embers:ember_grit" /> | 20 |

Every attempt checks the Ember density at the bore's X/Z position, then picks one of the matching recipes by weight. The <ItemLink id="embers:atmospheric_gauge" /> shows the density at one spot, and the <ItemLink id="embers:field_chart" /> scans the surrounding area.

## Structure example

<GameScene zoom="2.5" interactive={true}>
  <ImportStructure src="assets/ember_bore.nbt" />
</GameScene>

## Excavation Buckets

Place an <ItemLink id="embers:excavation_buckets" /> block against the top of the bore. If a <ItemLink id="embers:mechanical_core" /> sits on top of the bore, attach the component to that core instead; the core forwards the upgrade to the bore. This lets the bore use Embers' excavation recipes in addition to its normal boring recipes. One component is enough, and the component itself is not consumed.

The required blocks must be inside the bore's **3×3×2** blade area. They are not consumed. Excavation recipes have no height or dimension restriction, so they work at any Y level, and they do not replace the Ember recipes.

### New recipes

| Output | Required blocks in the blade area | Chance | Weight |
| --- | --- | --- | --- |
| <ItemLink id="minecraft:gravel" /> | 5× `#forge:gravel` | 0.9 | 50 |
| <ItemLink id="minecraft:flint" /> | 5× `#forge:gravel` | 1.0 | 5 |
| <ItemLink id="minecraft:snowball" /> | 5× `#embers:snow` (snow blocks) | 0.9 | 50 |

The recipe IDs are `minecraft:boring/gravel`, `minecraft:boring/flint` and `minecraft:boring/snowball`.

### Excavation Buckets recipe

<RecipeFor id="embers:excavation_buckets" />

## Recipes

### Ember Bore

<RecipeFor id="embers:ember_bore" />

### Caminite materials

<RecipeFor id="embers:caminite_blend" />

<RecipeFor id="embers:caminite_brick" />

<RecipeFor id="embers:caminite_bricks" />

Ingredients that use a tag such as `#forge:ingots/copper` or `#forge:plates/lead` can be supplied by any mod in the pack that provides that tag.
