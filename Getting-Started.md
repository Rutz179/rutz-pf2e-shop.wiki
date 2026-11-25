# Getting started

## Install
1. Foundry → **Add-on Modules** → **Install Module**.
2. Paste the manifest URL and install:
   ```
   https://github.com/Rutz179/rutz-pf2e-shop/releases/latest/download/module.json
   ```
3. In your world → **Manage Modules** → enable **Rutz's PF2e Shop Lite**.

Requirements: Foundry VTT v13–v14, with Pathfinder 2e (7.0.0 or newer) or D&D 5e (6.1.1 or newer).
- The interface follows Foundry's language (English or Korean).
- Goods come from the item compendiums you choose (PF2e). Item names are Korean when a PF2e Korean translation module provides its own copy of the compendiums.

## Your first shop
1. Open the **Actors** tab. Above the list the GM has a **Shops** button. It opens the [shops list](Shops-List).
2. Press **New shop**: give it a name, pick a **Type** (a template such as *General store*), check the party level and size, pick a **Wealth** and press **Create**.
3. The [shop editor](Shop-Editor) opens with the shelf already filled. Change what you like; changes are saved as you make them.
4. Let the players in:
   - post an invitation: the bullhorn button (*Post a shop invitation to chat*) on the shop's row in the shops list puts a card with an **Enter** button in chat,
   - or put the shop's token on a scene (players double-click it),
   - or link an NPC as the [shopkeeper](Shop-Editor#shopkeeper).

A shop is an ordinary actor (a PF2e loot actor). Players can open it while it is open; while it is closed they get a sign on the door instead.

**A GM must be online for players to trade**: every trade is carried out on the GM's side.

## In D&D 5e
The basics work; the PF2e-only parts are simply not there.
- A shop is a **group** actor. It sells weapons, equipment, consumables, tools, loot and containers, priced from the item's own price.
- Coins are the 5e coins (electrum too); change is given in gold, silver and copper.
- Works: the [shop window](Shop-Window) (Buy and Sell), the [shops list](Shops-List), chat invitations, the trade log, the shopkeeper, restocking by hand, prices and what the shop buys.
- The shop editor has the **Shelf** and **Settings** tabs. Stock a shop by dropping items (or a roll table) on the editor.
- Not in 5e: templates, wealth levels, the **Add goods** tab, repairs, durability, the compendium chooser, item levels.

## Working with other Rutz modules
- **Rutz's PF2e Forge**: the durability window and the broken-armor penalty are left to Forge while it is on.
- **Rutz's Camp Cooking**: the editor's **Ingredients** section can stock its ingredients.
- **Rutz's PF2e Settlements**: a shop can belong to a settlement and stock by its level.

Next: [Shop window](Shop-Window)
