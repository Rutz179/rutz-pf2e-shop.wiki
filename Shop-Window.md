# Shop window

The window players and the GM trade in. On the left the merchant: portrait, name, a speech bubble, and the **Customer** — the character who pays and receives. On the right the tabs.

## Opening it
- the **Enter** button on a chat invitation or in the [shops list](Shops-List)
- double-clicking the shop's token or actor
- opening the shop's [shopkeeper](Shop-Editor#shopkeeper) NPC (players)
- the macro `game.rutzShop.open("shop name")`

A closed shop doesn't open for players: they get a line from the door. Open and close it in the [shop editor](Shop-Editor#business) or the [shops list](Shops-List).

## Customer
- Players pick from their own characters (and the PF2e party). The selected token, or the user's assigned character, comes first.
- The coins under it are what that character has.

## Buy
- **Categories** across the top, a sub-kind list and **Search by name (or 'rune')**.
- Each row: level, picture, name, **Stock** (∞ = unlimited), **Price each**. A small arrow by the price means it is below or above the list price; hover it to see by how much.
- ★ marks goods the GM **featured**; they come first. *Staple* marks goods that are always kept in stock.
- Pick a row to see its description. **Details** opens the item sheet (double-clicking the row does too).
- Set the amount with − / + and press **Buy**. The button is greyed out with the reason underneath: *Sold out*, *… short*, *No character to trade with*.
- Payment is taken from the character's coins and change is given back.

## Sell
- Lists what the customer carries. Rows the shop won't take say **Not buying**.
- The row shows **Sells for** — what the shop pays for one.
- Selling an equipped item asks first.
- What a shop buys, and at what rate, is set in the [shop editor](Shop-Editor#prices).

## Repair
Only in PF2e, and only when the shop offers repairs ([Services](Shop-Editor#services)).
- Lists the customer's damaged and broken items with their HP bar and the cost.
- **Repair** brings an item back to full HP. A destroyed item can't be repaired.

## Keys
- ↑ / ↓ move through the list, **Enter** buys or sells the chosen item.

## For the GM
In the tab bar the GM also sees:
- **Closed** while players can't come in,
- the sun button: restock once now,
- **Edit**: the [shop editor](Shop-Editor).

Drop an actor on the merchant's side to make it the merchant (its picture and name).

## In chat
Every trade posts a short line: who bought or sold what, and the money. Who sees it is the **Trade log in chat** setting ([Settings](Settings)).

Next: [Shops list](Shops-List)
