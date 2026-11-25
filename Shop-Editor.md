# Shop editor

The GM's window for one shop. Open it with **Edit** in the [shop window](Shop-Window), the gear in the [shops list](Shops-List), or `game.rutzShop.edit(actor)`.

Changes are saved as you make them (*Saved · 14:02* at the bottom). **Save** and **Save & close** also finish the field you are typing in. At the top: **Shop window** opens the shop, **Export** saves it to a file.

**Drop things on the editor:** items go on the shelf, a roll table is rolled (it asks how many times) and the results go on the shelf, an actor becomes the merchant.

## Shelf
What the shop sells now.

| Column | |
|---|---|
| List price | the item's own Price |
| Sells at · Buys at | what players pay, and what the shop pays, after the shop's rates |
| Qty · Max | in stock now, and the most it holds |
| Restock | how many come back each time you restock, in words: *+1 on restock*, *full on restock*, *no restock* |
| ∞ | unlimited stock |
| Price | a % on this item's price |
| ★ | featured: listed first with a star |
| pin · Staple | **staple**: always on the shelf, back to max every restock (marked *Staple*) |

- The pen by a price: **Set the price yourself** for one item. A price you set ignores rates. Leave it blank to go back to the usual price.
- Buttons: **Fill all to max**, **Pass a day** (restock once: each line gets its *Restock* amount), **Clear sold-out**, **Clear all**.

## Add goods
PF2e only. Search the chosen compendiums and put things on the shelf. Kits are not offered: PF2e does not keep a kit on a shop.
- Filters: category, sub-kind, search (*Name · 'rune' · trait*), level range, rarity, *Magic: any / Magic only / Mundane only*, **Include legacy**. The book button chooses the compendiums.
- Tick rows and press **Stock N selected**, or **Stock** on a single row. **Random** + **Stock random from results** picks for you.
- **Qty**, **Restock** and **Unlimited** below apply to what you add.
- **Fill from a template** — the party level and size and one button per [template](Templates-and-Wealth).
- **Ingredients** — with Rutz's Camp Cooking on: **Random ingredients** for its current region (pick another region in the list), or **Pick one by one**.

## Templates
Edit the shop templates, or make your own. See [Templates & wealth](Templates-and-Wealth#editing-templates).

## Settings
Four sections.

### Basics
- **Merchant**: **Shop name**, **Merchant name**, **Greeting**.
- **Pictures**: **Shop picture**, **Token picture** (with **Also placed tokens**), **Portrait** (with **Show portrait in the shop**). Click a picture to choose one, or drop an actor to take its face and name.
- **Shopkeeper**: see below.
- **Shop**: **Delete shop** (its goods go too).

### Business
- **Status**: **Open (players can see and enter)**.
- **Settlement** (with Rutz's PF2e Settlements): which settlement the shop belongs to. Templates and rescaling then stock only up to its level.
- **Level** (PF2e): **Rescale to the party level** — a small window: the new party level and size, **Choose the level-matched goods again at the new level** and **Remove unmarked gear below new level −** N. Featured, staple, unlimited and hand-priced goods stay.

### Prices
- **Wealth** (PF2e) — pick one, then **Apply this wealth's defaults** to set the selling and buying rates. See [Wealth](Templates-and-Wealth#wealth).
- **Prices**: **Selling price (% of list)** (100%) and **Buying price (% of list)** (50%). Items usually sell for half their Price (GM Core).
- **Buys from players**: tick the categories the shop buys (none ticked: everything). **Put what players sell on the shelf** (on) lets them buy it back later.

### Services
PF2e only.
- **Repair**: **On**, priced as a % **of the item's Price** (10%; Price × rate × share of HP lost) or **per HP** (10 cp). Turns on the **Repair** tab of the [shop window](Shop-Window#repair).

## Shopkeeper
Drop an NPC from the world on **Drop an NPC here**:
- The merchant's name and portrait become the NPC's too.
- Players who open that NPC (sidebar or token) get the shop instead. While the shop is closed they get the closed sign.
- The GM still gets the NPC's sheet, with an **Open shop** button in its header.
- While the shop is open the NPC's default permission is raised to Limited (players don't see its statistics); unlinking puts it back.
- **Unlink** cuts the link. Only an NPC actor in this world can keep a shop.

Next: [Templates & wealth](Templates-and-Wealth)
