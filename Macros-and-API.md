# Macros & API

Everything is on `game.rutzShop` once the world is ready.

## Opening windows
```js
game.rutzShop.open("Blacksmith");   // a shop by name or id (or an actor); nothing found: the shops list
game.rutzShop.manager();            // the shops list
game.rutzShop.edit(actor);          // a shop's editor (GM)
game.rutzShop.durability();         // the durability window (PF2e, GM)
game.rutzShop.packs();              // Choose compendiums (GM)
```

## Shops
```js
game.rutzShop.shops();                            // every shop actor
game.rutzShop.invite(shop);                       // post the chat invitation card
await game.rutzShop.setOpen(shop, false);         // close (true: open)
await game.rutzShop.restock(shop, 1);             // restock N times
await game.rutzShop.restockAll(1);                // every shop
const shop = await game.rutzShop.create({ name: "Blacksmith" });
await game.rutzShop.fill(shop, "arms", 5);        // fill from a template at party level 5 (PF2e)
```
Template keys: `general`, `arms`, `alchemist`, and your own. `game.rutzShop.templates()` lists them.

## Files
```js
const data = game.rutzShop.exportShop(shop);      // one shop as an object
await game.rutzShop.importShop(data);             // → the new shop actors
```

## Other
- `game.rutzShop.party()` — the party level and size the shop uses.
- `game.rutzShop.config(shop)` — a shop's settings as an object.
