# Shops list

The GM's front desk: every shop at a glance.

## Opening it
- the **Shops** button above the Actors list (GM)
- the macro `game.rutzShop.manager()`

Players who open it (with the macro) see only the shops that are open now, with **Enter**.

## The top rows (GM)
- **New shop** — see below.
- **Import** — reads a shop file (one shop or a whole list).
- **Export all** — saves every shop to one file. Use it to move shops to another world.
- **Pass a day** — restocks every shop once. Game time doesn't change.
- **Durability** (PF2e) — the [durability](Durability) window.
- **World** (PF2e): **Choose compendiums** — where goods come from ([Settings](Settings#compendiums)).
- **Party wealth** (PF2e) — a bar comparing what the party carries (coins and the value of their things, the party stash too) with GM Core Table 10-10. The middle is 100%; the text says, for example, *82% of guideline · −310 gp*.

## Each shop
Picture, name, settlement, merchant and number of items, then:
- **Enter** — the [shop window](Shop-Window)
- the lock — **Open** / **Close** the shop
- the gear — the [shop editor](Shop-Editor)
- **Export** — this shop to a file
- the bullhorn — *Post a shop invitation to chat*: a card with the merchant's greeting and an **Enter** button

A closed shop's row is dimmed.

## New shop
| Field | |
|---|---|
| Name | the shop's name |
| Settlement | only with Rutz's PF2e Settlements: the shop stocks by that settlement's level |
| Type | a [template](Templates-and-Wealth), or *— empty shop —* |
| Party level · Party size | read from the Party actor (or the player characters); you can change them |
| Wealth | Poor · **Modest** · Rich · Lavish ([what they mean](Templates-and-Wealth#wealth)) |

**Create** makes the shop, fills it from the template and opens the editor.

In D&D 5e the dialog asks only for the name; you stock the shop by hand.

Next: [Shop editor](Shop-Editor)
