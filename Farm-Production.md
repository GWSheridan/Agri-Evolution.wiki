# Farm Production

Agri Evolution 1.7.0 adds a **Production** tab to the Farm Ledger. Use it to check how much a field's machines have produced and see what they need for their next job.

## Set a stock target

1. Select a field in the Farm Ledger.
2. Use the ledger on a Botanical Greenhouse, Vertical Greenhouse, Resource Workshop or Batch Cooking Station. Each field has room for eight machine links.
3. Open **Production → Targets**. Enter the item's ID, or hold the item in your offhand and click **Offhand**. Enter a quantity from 1 to 4,096 and click **Save**. A field can keep eight targets.

The target is the amount you want on hand. The count covers finished items still in the linked machines. Workstation inputs, container returns and the player's inventory are separate. Collecting a stack lowers the current count. The Ledger shows how many linked machines it could check so you can spot a partial count. It checks loaded machines within 64 blocks of you while you're near the field in the same dimension.

Anyone invited to view the field can inspect targets. Editors and the owner can set or clear them.

## Check ingredient requests

Select an item in **Targets**, then open **Ingredient requests**.

- To make **Copper Couplings**, select them as the target and cycle to a linked **Resource Workshop**. The Ledger shows the tier and any missing copper or clay. Use the left slot for material and the middle slot for binder.
- For a **Batch Cooking Station**, the request is for the next serving in the queue. An empty queue uses the selected meal target to show what you'd need to start. A request with alternatives accepts any of the listed items.
- When a linked machine already holds a requested ingredient in its finished stock, the request shows the available quantity. Transfer the ingredients by hand or use hoppers.

Copper Couplings can go straight into irrigation recipes once collected. The same approach works for greenhouse harvests going into a kitchen and Workshop parts going into machine upgrades.

In 1.8.0, a linked Produce Depot can supply the next job directly from this screen. Open **Production → Projects** to work on shared field goals. [Connected Farms](Connected-Farms)

In 1.9.0, field owners can turn on automatic supply per Workshop or kitchen and reserve stock in each linked depot. The ingredient request shows which ingredient or machine slot is holding up a job. [Automatic supply and reserves](Connected-Farms#automate-supply-190)

In 1.10.0, open a machine's **Setup** to stop at a saved target or route finished goods to a depot. [Stock limits and delivery](Connected-Farms#set-stock-limits-and-deliver-finished-goods-1100)

[Resource Workshop](Resource-Workshop) · [Batch Cooking](Food-and-Garden-Orders#batch-cooking-station) · [New meals and ingredient alternatives](Crafting-and-Cooking-Recipes#meals-added-in-170)
