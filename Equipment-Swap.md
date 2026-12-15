# Equipment swap

Change one piece of equipment on a 32×32 character, or lift it off as its own sprite, with every other pixel unchanged.

**Nodes:** Pixel Art Item Mask → Pixel Art Inpaint (swap or recolour) · Item Extract (inventory icon) · Paper Doll (layer back on). Reference: [nodes.md#equipment](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/docs/nodes.md#equipment-item-mask-inpaint-item-extract-paper-doll), example: [example README#equipment-swap](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/example_workflows/README.md#equipment-swap).

![A knight with a sword; with an axe; his helmet alone; bareheaded; helmet layered back on](images/ex-equipment-swap.png)

## What works

| Task | How | Reliability |
|---|---|---|
| Weapon swap (sword → axe, axe → spear, whip → torch) | Item Mask query = caption with only the item changed; Inpaint with that caption | reliable |
| Recolour (robe, shield, jacket) | Item Mask `colour` = the old colour; Inpaint `strength` 0.85 + `keep_silhouette` | reliable |
| Extract a weapon, hat, helmet, shield, tiara, gown | Item Mask with a **colour** query ("holding a golden sword"), `room` 0 → Item Extract | good |
| Remove a hat or helmet | Inpaint the helmet mask with "bare head with short brown hair" | works |
| Swap headgear (helmet → wizard hat) | as a weapon swap | weak: the old hat often stays |
| Add something new (a hat on a bare head) | | weak |
| Remove a held weapon | | fails: the hand implies it and Inpaint redraws it |

- **`room` 3** (default) is what lets a new item take another shape. Guidance 6 instead of 4 changed nothing.
- **Extraction queries must recolour, not remove** the item: a query without the item changes the whole figure and the mask lands on the body.

![Item extraction sheet: base, DiffEdit map, mask, cut, extracted, palette-locked, composite](images/research-equip.png)

*Extraction for ten characters: base, DiffEdit relevance map, item mask, cut, extracted, extracted + palette lock, the item drawn alone, base without the item, composite, and the composite's difference from the base.*

## Failure modes

- **Thin items** (staffs, whips) extract as fragments.
- **A robe worn on the whole body** can extract as a whole figure: check by eye.
- **Masks can take neighbours** (the helmet mask took the top of the shoulder plates, so the helmet came out wide).
- **Worn clothing is never removed**; extraction lifts the item off and the character stays clothed.

**Turbo:** same settings on Turbo 20/10/5 with the same results; Turbo 2-step leaves stray blobs more often.
