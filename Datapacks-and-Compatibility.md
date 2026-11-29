# Datapacks and compatibility

Put custom files in an enabled world datapack and run `/reload` on the server. Use full item IDs, including the namespace. Other mods supplying items must be installed on the server.

Machine settings such as irrigation schedules, water reserves and greenhouse tray choices are set in game and saved with the world. Use datapacks for server-wide seed compatibility, tray harvests and custom orders. JEI is optional on all three loaders and lists Agri Evolution recipes when installed.

## Crop rotation tags

Add compatible crop blocks to the block tags under `agri_evolution:rotation/`. The families are `grain`, `legume`, `root`, `leafy`, `fruit`, `herb`, `flower` and `resource`. A tagged crop using Minecraft's standard crop behaviour can receive the natural-growth bonus. [Crop rotation](Soil-and-Crop-Care)

## External seeds

The Seed Breeding Station can use supported vanilla crops and compatible modded planting items. Each native pair must match both the item and its variant data. Add eligible items to the `agri_evolution:external_breeding_seeds` item tag with a datapack. For example, save this as `data/agri_evolution/tags/item/external_breeding_seeds.json` and replace the example item ID with a real one.

```json
{
  "replace": false,
  "values": ["examplemod:radish_seeds"]
}
```

A tag can allow the seed into a breeding pair. To grow it in a Vertical Greenhouse tray, add a harvest rule as well.

## Vertical Greenhouse harvest rules

Save a rule as `data/<namespace>/vertical_greenhouse_harvests/<name>.json`. Replace both example IDs with items from the installed mod.

```json
{
  "seed": "examplemod:radish_seeds",
  "product": "examplemod:radish",
  "count": 2,
  "seconds": 75
}
```

The count must be at least one and fit in one product stack. The time in seconds must be between 1 and 3,600. Omitting these fields gives one item after 90 seconds. Keep a single rule per seed to avoid ambiguity. The built-in rules cover the following vanilla crops.

<!-- BUILTIN_HARVESTS_BEGIN -->
| Tray seed | Harvest | Count | Seconds |
| --- | --- | --- | --- |
| Beetroot Seeds | Beetroot | 1 | 65 |
| Carrot | Carrot | 2 | 70 |
| Cocoa Beans | Cocoa Beans | 2 | 75 |
| Glow Berries | Glow Berries | 2 | 80 |
| Melon Seeds | Melon Slice | 4 | 90 |
| Nether Wart | Nether Wart | 2 | 90 |
| Pitcher Pod | Pitcher Plant | 1 | 100 |
| Potato | Potato | 2 | 70 |
| Pumpkin Seeds | Pumpkin | 1 | 90 |
| Sweet Berries | Sweet Berries | 2 | 70 |
| Torchflower Seeds | Torchflower | 1 | 90 |
| Wheat Seeds | Wheat | 1 | 65 |
<!-- BUILTIN_HARVESTS_END -->

## Custom Garden Order Board deliveries

Save an order as `data/<namespace>/garden_orders/<name>.json`. After a reload, reopen the board and pick the **Custom** tab. This example trades three Beetroot for two Emeralds.

```json
{
  "title": "Beet Delivery",
  "ingredients": [
    { "item": "minecraft:beetroot", "count": 3 }
  ],
  "reward": { "item": "minecraft:emerald", "count": 2 }
}
```

Use a single-line title of up to 48 characters, one to four distinct ingredients and one reward. Each count must fit in one stack. The board shows up to 24 orders, sorted by namespace and filename. If an order or tray rule fails to load, check the server log for its path and the validation message. [Garden Order Board details](https://github.com/GWSheridan/Agri-Evolution/blob/main/docs/GARDEN_ORDERS.md)

## KubeJS scripts

Agri Evolution 1.6.2 adds optional KubeJS support for NeoForge on Minecraft 1.21.1. The examples show how to script a farming tool, irrigation basin upgrades, abilities and block interactions. Install KubeJS and Rhino alongside Agri Evolution, then put the item and hook registrations in startup scripts. [Setup and example scripts](https://github.com/GWSheridan/Agri-Evolution/blob/main/docs/KUBEJS.md)

Forge and Fabric users on Minecraft 1.21.1 can use the Java Developer API through an add-on mod. [Developer API guide](https://github.com/GWSheridan/Agri-Evolution/blob/main/docs/DEVELOPER_API.md)
