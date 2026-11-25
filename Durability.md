# Durability

PF2e only. Weapons, armor and shields have Hardness, Hit Points and a Broken Threshold (BT). The shop keeps them in view and lets the GM change them.

When **Rutz's PF2e Forge** is on, Forge handles all of this: the **Durability** button opens Forge's window and the shop adds no penalty of its own.

## The durability window (GM)
Open it with **Durability** in the [shops list](Shops-List), or `game.rutzShop.durability()`.
- Pick a character (or NPC). **Everything with HP** shows more than weapons, armor and shields. The line on top shows the character's Crafting rank.
- Each item shows its HP bar, BT, Hardness and state (*Intact · Damaged · Broken · Destroyed*). At BT or below it is broken, at 0 destroyed.
- **Material…** — give an item the GM Core values of a material (paper, cloth, leather, wood, stone, iron or steel …). ★ marks the suggested one; an item without HP gets a ★ button for it.
- Type an amount and press the burst button: **damage, reduced by Hardness**.
- Repair buttons, by the character's Crafting rank: **+N** (success), **+N** (critical success), **2d6** (critical failure: damage, Hardness applies), the hammer (full repair, left with a smith).
- Every change is whispered to the GM in chat.

## At the counter
A shop with repairs on has a **Repair** tab: see [Shop window](Shop-Window#repair). It brings an item back to full HP for a price set in the shop's [Services](Shop-Editor#services).

## On the sheets
- **Automatic broken armor penalty** (on): worn armor that is broken gets its status penalty to AC (light −1, medium −2, heavy −3); repairing it takes the penalty away.
- In **More settings** ([Settings](Settings)):
  - **Mark damaged gear on character sheets** (on) — a small mark by the name of an item that has lost Hit Points.
  - **Notify when gear takes damage** (on) — whispers the character's players and the GM when an item loses HP.

Next: [Settings](Settings)
