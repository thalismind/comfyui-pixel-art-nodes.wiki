# Known limitations

## The model

- **32×32 only.** Larger canvases come from the Region Grid Sampler, Outpaint (both stitch 32 px windows) or the experimental [[64 px Head]].
- **One centred subject.** Whole scenes, negations ("without a lid") and brand or character names work poorly; see [[Prompting Tips]].
- **Counts of four or more** (dice pips, rows of windows) are often off by one.
- **Open palms facing the viewer** usually get marks on them. On the Regular model a negative prompt ("palm lines, markings, symbol on the palm") helps on about half the seeds.
- **Front-view dominoes** often lose their dividing line; the Symmetry Guide helps.
- **Turbo 5-step and 2-step are rougher**: more stray colours and damaged outlines than Turbo 10 and 20. Use them for previews.
- **The Turbo models take no negative prompt** (guidance is built in).
- **Text:** only single letters, digits and short numbers in quotes are readable.

## The nodes

| Node | Limit |
|---|---|
| Tileset Sampler | Turbo tiles go mushy: use Regular |
| Idle Animation | no silhouette changes (wing flaps); visor helmets barely blink; Turbo 2-step blinks weakly |
| Walk Cycle | contacts differ mainly in which leg is on top; arms don't swing; robes swing at the hem |
| Turnaround | size not held between views; backs can get a face; Turbo 2-step ≈ same seed only |
| Expression Sheet | full-body faces too small for most expressions; untested on Turbo and on side busts |
| NPC Crowd | front views only; check the picked crowd by eye |
| Item Mask / Inpaint | headgear swaps and additions weak; held weapons can't be removed; thin items extract poorly |
| Enemy Tiers | frost faint; refine tested on Regular only; effects need empty pixels |
| Palette lock | tone matching spreads all-dark sprites; image-cut palettes drop small accents |
| Item Set Sampler | not for turnarounds (views become identical) |
| Symmetry Guide | characters holding something grow a second item at strength 1: use 0.5 |
| Autoguidance | Regular model only; can drift on rare prompts: use 0.5 there |
| Reranker | scores agree with the eye only partly; most of the gain is dropping the worst ~10%, so pick the winner yourself |

**PyTorch only** (no ONNX): Turnaround, Walk Cycle, Expression Sheet, NPC Crowd, Item Set Sampler, Prompt Blend, Autoguidance, LoRAs.
