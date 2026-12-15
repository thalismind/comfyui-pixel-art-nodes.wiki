# 64 px head (experimental)

Solstice draws at 32×32. The [64 px head](https://huggingface.co/ThalisAI/solstice-62m-head64-experimental) is a small add-on (2.5M parameters) that redraws a 32 px sprite at 64×64 on top of the frozen 32 px model. **It is not a ComfyUI node yet**; it runs from the command line with `cascade64.py`.

![32 px sprites, nearest 2× enlargements and the 64 px cascade](images/head64-examples.png)

## How to use it

```bash
python cascade64.py --solstice path/to/solstice-62m --prompt "red potion bottle with a cork, front view" \
    --seed 11 --output potion64.png --save-32 potion32.png
# or an existing 32 px sprite (describe it)
python cascade64.py --solstice path/to/solstice-62m --init-32 my_sprite32.png --prompt "..." --output sprite64.png
```

To use a sprite from ComfyUI, save it with Save Image and pass it as `--init-32` with its prompt.

## What to expect

- **Always use the cascade** (32 px first, then the head anchored to it until t = 0.25, then a palette snap). Sampled freely at 64 px, the head changes poses, props and views.
- **The design is kept exactly**; curves and diagonals get 1 px steps where a 2× enlargement leaves 2×2 stairs.
- **Little new interior detail**: most fills still read as 2×2 blocks. It was trained on enlarged 32 px art.
- **The palette snap is required**: without it the output has about 1,500 colours and looks speckled.
- Settings: `--guidance` 3 (2-4 only change smoothness), `--anchor-until` 0.25 (0.5 lets small details change).
- **Regular model only** (Turbo untested and refused), CUDA only, about 15 s per sprite including loading.

A version trained on real 64 px detail adds texture (fur, feathers) but is still speckly on flat areas and thins outlines; it is not released.
