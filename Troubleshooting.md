# Troubleshooting

| What you see | What to check |
| --- | --- |
| The mod is missing on startup | Confirm the JAR matches the loader and is in the profile or server's `mods` folder. Check the Minecraft and Java versions. Fabric also requires Fabric API. [Installation](Getting-Started) |
| A client can't join a server | Confirm the server and clients use the same loader and Agri Evolution version. Check both logs for missing dependencies or a mod version mismatch. |
| Panel extends beyond the screen | Hold Ctrl and scroll or press the arrow keys to move around the journal or machine panel. Ctrl+Shift+scroll moves sideways. Lowering Minecraft's GUI Scale also gives more room. |
| Refill held in reserve | The controller is protecting stored supply water. A sprinkler can still use its own tank during its watering time. Add water, lower the reserve or use Run for a temporary override. |
| No Wild Wheat Seeds | Break short or tall Overworld grass. The drop is random, so try several patches. |
| Seedling grows slowly | Check light, soil hydration, weeds and nutrition with the Soil Sampler. For a resource crop, check the catalyst block under the farmland. |
| Journal won't cross two plants | Both must be mature Agri crops within eight blocks. Sneak-use on the first, then right-click the second. Replant after a previous cross. |
| Breeding gives a parent seed | Mutations have a base chance. Check the parent pair and use the Tier 3 lab if the recipe is a lab hybrid. Save offspring with better genes even when the species stays the same. |
| Native seeds won't breed | Check that both items and their variants match, the item is supported, and the station has Nutrient Compost. |
| Reservoir won't form | Check all 26 blocks are fresh, unwaxed Blocks of Copper, with a source water block in the middle. Use a Spanner and make sure every shell chunk is loaded. |
| Pipe shows a gap or no water flows | Connect at a valid port, check for capped faces and shut valves, and make sure the route is loaded. Sneak-left-click a fitting with the Spanner for a trace. |
| Water is in the network, but the sprinkler reports none | A single accessible source must have at least one full bucket. Smaller amounts spread across tanks cannot fill the head. Test with a manual bucket to check the head independently. |
| Sprinkler is full and inactive | Check redstone, the adjacent valve and Dry Soil Only mode. Preview downward coverage with the Spanner to find a roof, water or other obstruction. |
| Glass greenhouse reads unsealed | Check the controller faces out, confirm both wall layers, fit the two-block door in the front wall and use full glass or sprinklers across the roof. Verify at least nine interior farmland plots. |
| Greenhouse won't plant | Check Tier 3, Auto-Plant, crop category, empty plots and each Seed Bank slot's lock, reserve and gene limits. Hover the slot to see its blocking reasons. |
| Vertical Greenhouse has no output | Check Grow or Breed is turned on, the tank has water, the correct trays are selected, and output storage has space. For native crops, check the harvest rule. |
| Lunch Box won't feed | Close menus, make sure automatic feeding is on, check your hunger and leave at least one edible stack in an unprotected slot. |

For a repeatable problem, include the mod version, Minecraft version, loader and loader version, steps to reproduce, and any relevant screenshot or log excerpt. For pipe problems, include the Spanner report and a picture of the source, fittings and head. [Report an issue](https://github.com/GWSheridan/Agri-Evolution/issues)
