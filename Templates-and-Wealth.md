# Templates & wealth

PF2e only. A template fills a shop with goods that fit its kind and the party's level; the shop's wealth decides how much, how rare, and what it pays.

## The party
Templates and wealth use the **Party level** and **Party size**:
- from the PF2e Party actor (*Party actor 'Party': level 5 · 4 PC(s)*),
- else the average of the player characters,
- else the numbers you typed. What you type is remembered until the Party actor's own numbers change. **From party** reads them again.

## Built-in templates
| Template | |
|---|---|
| Arms & armor | weapons, armor, shields, ammunition, a few magic ones |
| Alchemist & apothecary | potions, alchemy, consumables |
| General store | adventuring gear |

- Choose one in **New shop** (*Type*), or with **Fill from a template** in the editor's **Add goods** tab.
- Each template also has **staples**: everyday things that are always on the shelf (backpack, rope, torches, rations …; armor and common weapons at the arms shop; a minor elixir of life at the alchemist). A pin and the word *Staple* on the shelf mark them; click it to add or take away any item.
- A template only uses the compendiums you chose ([Settings](Settings#compendiums)); missing items are skipped.

## Wealth
| Wealth | Goods | Sells | Pays |
|---|---|---|---|
| Poor | few common goods, a level lower | 110% | 40% |
| **Modest** (default) | common goods | 100% | 50% |
| Rich | 1.5× goods, uncommon too, a level higher | 100% | 50% |
| Lavish | 2.5× goods up to rare, level +2 | 105% | 50% |

- Change a shop's wealth in **Settings → Prices**, then **Apply this wealth's defaults** to set its selling and buying rates.

## Editing templates
The editor's **Templates** tab. The built-in ones can be changed (*modified*) and reset; your own are *custom*.
- **New template** — an empty one. Click its name to rename it.
- **Shop defaults** (*Open* / *Close*) — what the template turns on in a shop: repairs, what it buys.
- **Shelf steps** — picked and shelved top to bottom. Each step: **Kind**, **Magic**, **Rarity**, **Level** (relative to the party), **max Lv**, **Kinds** (how many; 0 = all found), **each**, **Restock**, **Endless stock**, **Follow the party's level**, **Legacy too**, **Name contains**, sub-kinds. **Add step**, **Copy**, **Remove**. *Show alike steps together* folds similar steps into one card.
- **Preview** — what the template would put on the shelf now (party level, size and wealth), with a sample list. **Draw again** for a new sample.
- **Save**, **Save copy**, **Reset** (back to the module's version), **Delete**, **Fill this shop**.

Next: [Durability](Durability)
