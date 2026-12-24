---
item_ids: [logisticsnetworks:recipe_card]
navigation:
  title: Recipe Card
  parent: filters/index.md
  position: 1
---

# Recipe Card

A Recipe Card makes a channel send whole recipe sets instead of loose resources. A card can mix items, fluids and Mekanism chemicals. With a card for 2 iron + 1000 mB water, receivers only ever get 2 iron and 1000 mB water together, never the iron on its own.

## Writing a recipe

Craft paper, redstone and an iron nugget for a blank card. Right-click a card to open it. With JEI or EMI, open any recipe and press **+** to copy its ingredients onto the card, fluids and chemicals included. You can also click a cell while holding an item, type the amount, and press **#** to switch between the exact item and its tags. Hold **Modifier Key 1** (Shift by default) while clicking with a bucket or tank to add what's inside instead of the container itself. Fluid and chemical amounts are in mB. Right-click a cell to remove it. A card holds up to 12 different ingredients.

With AE2 or Refined Storage installed, hold an encoded pattern and click the pattern slot next to **Output** to copy the pattern's items, fluids and chemicals onto the card. This replaces the card's ingredients and output and keeps Blocking. The pattern stays in your hand.

Craft a written card on its own to wipe it, or together with blank cards to copy it onto them.

## Ingredient settings

Press the **pencil** next to an ingredient to open the same advanced entry page normal filter entries use. The pencil turns green when a setting differs from the default. Press the back button or Esc to return to the card.

- **Side**: which face of the receiving block the ingredient goes in through. This works for items, fluids and chemicals. **Same as node** uses the face the node sits on. Right-click to cycle back. A vanilla Furnace takes raw iron on **Up** and coal on **North**, all from one node.
- **NBT** (items only): **Strict** (the default) only sends items with exactly this NBT, like damage, enchantments and custom names. Turn Strict off to send any item of this type, or press **Edit** to add NBT rules or raw SNBT, just like a filter entry. Tag ingredients never need exact NBT, but they can use rules.
- **Slots** (items only): the receiver slots it goes into, like `0-2, 5`. Slots start at 0, and `!3` means every slot but 3. Leave it empty for any slot. Press Enter to save. The button next to it switches between:
  - **Allowed**: the ingredient may go into any listed slot and fills them like normal.
  - **Split**: the count is shared evenly over the listed slots, leftovers to the first ones. 3 iron on `0-2` puts 1 in each.

The same resource can sit in several rows with different settings. For a vanilla Crafter making an iron pickaxe, use 3 iron ingots on `0-2` with Split and 2 sticks on `4, 7` with Split. A receiver that lacks a listed slot or side, or can't take its full share, gets nothing.

## Using it in a filter

A card is an entry in a filter, like any other entry, and it works on any channel that carries the card's kinds. Hold it and click a cell in the filter, or click a node's filter slot to add it to that slot's filter. The filter gets a copy and you keep the card. The cell cycles through the card's ingredients, and its name shows what the recipe makes.

Hold **Modifier Key 2** (Ctrl by default) and click the cell to edit that copy. Close the editor to go back to the filter. Click the cell with an empty hand to clear it. Cards work in whitelist and blacklist filters, in the wrench clipboard, and they copy with labels. A card in an import channel's filter does nothing. Cards can't be edited from the computer graph or from a filter item held in your hand.

## Sending sets

A channel with a card sends whole sets: items, fluids and chemicals together. The card's kinds must be switched on in **Resources** on the sender and on each receiver. A receiver only gets the kinds it accepts, and a card that needs a kind the sender has off sends nothing. The receivers are the import channels with the same number. A receiver must accept every resource in the card through its side, and its own filter only restricts its own resource type. Chemicals need a Mekanism Chemical Upgrade on the sending node; without it, a card that contains chemicals sends nothing.

Set how many whole sets move per operation on the **Recipe sets** line of the Resources popover (Max by default, at least one). The node's upgrade limits still cap each resource, so a set bigger than one operation's limit goes out one set at a time. The distribution mode decides who gets them:

- **Priority / Nearest / Farthest**: fill the first receiver, then the next.
- **Priority Robin**: one receiver per operation, rotating.
- **Equal Distribution**: sets are split evenly; leftovers go to the first receivers.

If a receiver can't fit a whole set, it gets nothing. Each ingredient goes in through the side set on its pencil, or the node's side by default, so one node can feed a machine that takes its inputs on different faces.

## Blocking

Turn on **Blocking** to send only to receivers that hold none of this channel's recipe ingredients, in any slot or tank on the sides the card uses. Machines that take several recipes then never get two recipes mixed.

## Mixing with normal filters

A filter can hold cards and normal entries together. Recipe sets go first, then the normal entries move loose resources of their own kind. With a card, the channel sends only whole sets plus loose filter entries, so other kinds, including Energy and Source, don't move. Recipe sets and loose entries use separate budgets: the Recipe sets line for the cards, and the kind's Batch for the loose entries. In Match Any, a card channel with a loose whitelist plus a blacklist sends every item the blacklist doesn't list through the loose lane, not just whitelisted items; Match All keeps the loose lane to whitelisted items only.
