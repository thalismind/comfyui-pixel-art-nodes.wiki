# Turbo settings

Most recipes were tuned on the **Regular** model (30 Heun steps, guidance 4). The Turbo models (20-, 10-, 5- and 2-step) run all of them, but a few settings need to change. Each row below was checked by eye on the same prompts and seeds across Regular and every Turbo model.

| Feature | Regular | Turbo 20 / 10 / 5 | Turbo 2 |
|---|---|---|---|
| Text to image | defaults | defaults | defaults (rougher) |
| [[Palette Lock]] (`guide+snap`) | defaults | defaults | acts like `snap` (its pull has no weight at the one mid-run step) |
| Palette `guide` (soft lean) | defaults | defaults | barely visible: `t_max` 1.0, `strength` 0.5 |
| Img2img: Edit `sdedit` (+ Image To Sprite Grid) | strength 0.7 | **strength 0.85** (about +0.15) | 0.85 |
| [[Doodle and Image to Sprite]] with the Doodle LoRA | LoRA 0.6, strength 0.7 | LoRA 0.6, **strength 0.85** | same |
| Edit `flowedit` | defaults | defaults | additions (a hat) come out faint |
| Edit `rf_inversion` | `eta_steps` 3 | 20-step: 2-3 · 10-step: 1-3 · **5-step: 1** | does nothing or oversaturates: use `flowedit` |
| [[Idle Animation]] squash, float, flame, liquid, sway | defaults | defaults | defaults |
| Idle blink | defaults | auto: blink at guidance 8 plus a by-hand eye close | weak (eyes often only dim): use 5-step or more |
| [[Turnaround]] | defaults | defaults | about the same as "same seed only" (one step inside the reference window) |
| [[Equipment Swap]] (Item Mask, Inpaint, Extract) | defaults | same settings, same results | works, more stray blobs |
| [[Tilesets]] | **use Regular** | degraded: mushy texture, weak mortar lines | degraded |
| Light slider | ±1.5 | +1.5 fades on 5-step: keep ≤ +1.25 | keep ≤ +1.0 (washes out, loses outlines) |
| Warm slider | ±1.5 | ±1.5 | ±1.0 is calmer |
| Style LoRAs ([[LoRAs]]) | card strength | often stronger: lower it if it overshoots | same |
| Postage Stamp LoRA | 0.75-1.0 | **0.75** (at 1.0 the perforated edge fades) | 0.75 |
| Doodle LoRA | 0.6-1.0 | **0.6** (1.0 below strength 0.85 smears) | 0.6 |
| Structure / Symmetry guides | defaults | defaults | defaults |
| Autoguidance | Regular only | not available | not available |

![Idle blink on the Regular model and Turbo 2, 5, 10 and 20-step: the blink frame before and after the Turbo fix, with pixel differences in pink](images/research-blink-turbo.png)

*The blink frame on every model, before ("before") and after ("after") the guidance-8 and by-hand eye-close fix. Pink marks the pixels that changed from the base frame.*

## Why img2img needs more strength on Turbo

At the same `strength` the Turbo models keep more of the input picture than the Regular model. Turbo 0.85 looks like Regular 0.7, and Turbo 0.95 like Regular 0.85. The strength does not need to land on a Turbo model's step grid: off-grid starts render as well as on-grid ones (snapping the start to the grid was tested and was worse on 2-step).

![Doodles redrawn by every model at strengths 0.6 to 0.95 with the Doodle LoRA at 0.6](images/research-turbo-doodle.png)

*Matted doodles (top row) redrawn with the Doodle LoRA at 0.6 by the Regular model and each Turbo model at strengths 0.6, 0.7, 0.85 and 0.95. Turbo 0.85 matches Regular 0.7. (Drawn with the command-line img2img; Edit `sdedit` gives near-identical sprites.)*

## Other Turbo notes

- Turbo models are distilled for **Euler on the uniform grid at shift 1**. Other solvers, schedulers and shifts are there for comparison and can degrade the output.
- Turbo models have guidance built in, so they take **no negative prompt**.
- Some colours come out a little darker on Turbo, so a dark red can lock to a brown palette entry where the Regular model's stays red. That is the model's own colour, not the lock.
