# FAQ

**Players can't open the shop.**
- Is it open? *Open* in the editor's **Business** section. A closed shop answers from the door.
- A shop is open to players while it is open (their default permission on the shop actor is then Observer; while it is closed, none). If you changed the actor's permissions by hand, tick *Open* off and on once.

**"A GM must be online to trade."**
Every trade is carried out on the GM's side, so a GM has to be logged in. The GM can trade for an absent player by picking that character as the **Customer**.

**The shop won't buy something.**
- The category isn't ticked in **Buys from players** (none ticked means everything).
- Infused items (an alchemist's daily items) are never bought.

**Why is treasure bought at full price?**
That's the **Treasure sells at full price** setting (on). Turn it off to use the shop's buying rate for treasure too.

**How do shops restock?**
- By hand: **Pass a day** on the editor's **Shelf** tab, the sun button in the shop window, or **Pass a day** in the shops list for every shop. Game time passing does not restock.
- Each line comes back by its *Restock* amount. A line set to *no restock* never comes back. Staples always come back to max.

**A template or random fill left some items out.**
- Items without a price are never stocked automatically; add them by hand if you want them.

**I want one item at a set price.**
Use the pen by its price on the **Shelf** tab. Rates and wealth then leave it alone.

**The goods are too strong / too weak for the party now.**
**Settings → Business → Rescale to the party level** chooses the template goods again at the new level.

**Item names are in English in my Korean game.**
Install a PF2e Korean translation module, then check that its packs are on in **Choose compendiums**.

**Can I move shops to another world?**
Yes: **Export** (one shop) or **Export all** in the shops list, then **Import** in the other world. Items are taken from that world's compendiums when it has them.

**Does it work in D&D 5e?**
The basics do: buying, selling, restocking, the shopkeeper and the trade log. See [Getting started](Getting-Started#in-dd-5e).

**The window is too small.**
Drag its bottom-right corner; the shop window, the editor and the shops list all resize, and their lists scroll.

**Bugs and questions:** [Issues](https://github.com/Rutz179/rutz-pf2e-shop/issues) · [Discord](https://discord.gg/bB7Ca666Bv)
