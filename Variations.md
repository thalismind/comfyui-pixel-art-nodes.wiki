# Variations

"More like this": 8-16 new sprites at a chosen distance from one you like. There is no dedicated node yet; these are the settings that worked with the existing nodes.

| Distance | Sprite drawn by you (seed known) | Any sprite (uploaded or edited) |
|---|---|---|
| **Subtle**: same design, small detail and colour changes | Pixel Art Edit `sdedit` at **0.5** from the sprite, new seeds | the same |
| **Medium**: same concept and palette, new pose and details | Edit `sdedit` at **0.7-0.8** | the same |
| **Far**: same concept, new design | the same prompt with `batch_size` 8 (new seeds) | describe the sprite and draw new seeds |

- **Below 0.5** the variations are near-copies of each other (wasted batch); **above 0.8** colours drift before poses change.
- **Keep the palette by eye, not by lock.** Locking variations to a palette cut from the source (16 or 32 colours) lost small accents (corks, gold hilts) every time, while the variations already kept the source's colours well.
- **Embedding tricks don't help:** jittering the prompt embedding is a slower version of a new seed and breaks sprites when larger; blending toward a neighbouring caption changes the subject (a knight becomes a mage).
- On Turbo, add about 0.15 to the strengths ([[Turbo Settings]]).
- Pick the best of a large batch with **Pixel Art Reranker**, then look at the `ranked` output yourself.

Research also found two methods the nodes do not expose yet: blending the starting noise toward a new seed (0.10 subtle, 0.20 medium; needs the source's seed), and reference attention to the source at every step for "same look, new design". They may become a node later.
