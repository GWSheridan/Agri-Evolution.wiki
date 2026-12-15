# Connected Farms

Agri Evolution 1.8.0 adds shared stock, workstation supplies and field projects to farms managed with a Farm Ledger.

## Build a Produce Depot

Use four planks, two copper ingots and a barrel. Put a plank in each corner, copper in the top and bottom middle slots, and the barrel in the centre.

The depot holds 54 stacks. Open it like a chest or use hoppers to load and unload it. Select a field in the Farm Ledger and use the ledger on the depot. It takes one of the field's eight machine links, and its contents count toward your stock targets.

## Supply a workstation

1. Link a Resource Workshop or Batch Cooking Station to the same field as the depot.
2. Select a saved output target for the Workshop, or queue a meal in Batch Cooking.
3. Open **Production → Ingredient requests**, choose the station and click **Supply next job**.

The Ledger fills the missing input slots for one job at a time, checking depots in link order. A shortage, blocked slot or changed recipe leaves the stock where it was. Stay within 64 blocks of the field and the machines, in the same dimension. The field owner and invited editors can supply jobs.

## Automate supply (1.9.0)

Only the field owner can turn on **Auto** in **Production → Ingredient requests**. Choose the machine and, for a Workshop, select a saved output target first. The Workshop keeps supplying jobs for that product. To change it, switch Auto off, select the new target and switch Auto on. A kitchen always uses the first queued meal. Saved target amounts are stock goals. Use **Auto: on** to pause a machine once you have enough.

The machine checks for one job about once a second while the owner is online and within 64 blocks of the field, machine and depots. You can close or put away the Ledger after switching Auto on. The request shows why a job is waiting, such as a missing ingredient, reserved stock or full output. Only loaded machines and depots are used.

## Keep stock in a depot (1.9.0)

In **Production → Reserves**, choose a linked depot. Enter an item ID or hold the item in your offhand and click **Offhand**, then set the minimum stock and click **Save**. Each depot can keep reserves for up to eight item types. Enter **0** to clear one. Reserves are counted across all stacks of the item in that depot, including named stacks.

Manual and automatic Ledger transfers both respect depot reserves, even when two fields share the same depot. Taking stock by hand or using hoppers works as usual.

## Set stock limits and deliver finished goods (1.10.0)

Save a target in **Production → Targets**, then open the linked machine in **Ingredient requests**. Turn on automatic supply, click **Setup**, choose **Stop at stock target** and save. If your target is 32 Copper Couplings, the Workshop tops up the field when its stock falls below 32. The last batch can take stock over the target. A kitchen uses the target for the first queued meal and keeps the rest of the queue until it can cook again.

The Ledger counts completed goods in linked machines and depots. Machine inputs and cooking container returns stay out of the count. Machines with a stock limit wait while the field owner is away or any linked stock inventory is unavailable. When the owner returns and the whole field can be counted, production resumes if there is a shortage.

Use the output button in **Setup** to choose a linked Produce Depot, then save. Finished goods go there when space is available. The machine keeps any remainder in its normal output slots. You can return to **Output stays in machine** whenever you want to collect from the machine or use hoppers.

## Complete shared projects

Open **Production → Projects** and bring the requested goods in your main inventory. Owners and invited editors can contribute to the same field. Each click contributes up to the remaining amounts. The page keeps the field's progress between visits.

| Project | Supplies | Display |
| --- | --- | --- |
| Harvest Share | 32 Wheat, 24 Carrots, 16 Barley | Green banner |
| Irrigation Fund | 12 Copper Couplings, 8 Soil Conditioner, 4 Reinforced Brackets | Orange banner |
| Community Supper | 12 Rosemary Chicken Trays, 12 Mint & Pea Soups, 12 Harvest Trifles | Purple banner |

The owner can claim one banner when a project is complete. Leave an empty main-inventory slot for it. The banner carries the field and project names and can be placed on a wall or stood on the ground.

[Farm Production](Farm-Production) · [Resource Workshop](Resource-Workshop) · [Batch Cooking](Food-and-Garden-Orders#batch-cooking-station)
