# Developer guide

Read [[Architecture]] first. Contributions go through pull requests on [GitHub](https://github.com/thalismind/comfyui-pixel-art-nodes).

## Layout

| Path | What |
|---|---|
| `__init__.py` | exports `NODE_CLASS_MAPPINGS` / `NODE_DISPLAY_NAME_MAPPINGS`, `WEB_DIRECTORY` |
| `pixelart/nodes.py` | core nodes, the model picker, registration of every feature module |
| `pixelart/<feature>.py` + `<feature>_nodes.py` | logic (testable without ComfyUI) and the node wrapper |
| `pixelart/catalog.json` | every release file with its default steps and solver |
| `pixelart/configs/` | model constructor configs, picked by a weight file's `config` metadata |
| `web/` | frontend extensions: the model picker, and the 0.1.x `shift` migration |
| `example_workflows/` | canvas JSON, API JSON (`api/`) and PNGs with embedded workflows |
| `tests/` | the weight-free CPU suite |
| `.github/scripts/` | `scan_package.py` (the registry package scan) and its allowlist, `github_release.sh` (release pages) |
| `scripts/` | weight checks (`check_matrix`, `check_reference`, `check_adapters`), `game_jam_kit.py`, `tileset_parity.py` |

## Adding a node

1. Put the logic in its own module with plain tensor inputs, so tests can call it without ComfyUI.
2. Write the node class (`CATEGORY = "Pixel Art"`, `INPUT_TYPES`, `RETURN_TYPES`, `FUNCTION`) in a `*_nodes.py` and register it in `pixelart/nodes.py` with `NODE_CLASS_MAPPINGS.update(...)`.
3. Get the model through the shared backend helper so it reuses the cached generator and checks `core_loops` / `cuda_graph` / ONNX, and call `sampling.sample()` (or `backend.call()`) rather than writing a new integrator.
4. Draw noise per row from `seed + i` (the `seed_noise` helper), so any sprite of a batch can be redrawn alone.
5. Return `IMAGE` as BHWC RGBA and a transparency `MASK`; accept RGB + Load Image's MASK as well as RGBA.
6. **Add new inputs at the end or as optional inputs.** Saved canvases store widget values by position: inserting a widget in the middle shifts every later value in old workflows (that is what broke 0.1.x workflows when `shift` was added). If you must, add a migration in `web/` like `migrate.js`.
7. Raise clear `ValueError`s for unsupported combinations (ONNX, Nyx, the wrong model type) instead of silently substituting.
8. Add a test, an example workflow (canvas JSON, API JSON, PNG), a section in `docs/nodes.md` and a CHANGELOG line.

## Metadata the loaders read

| File | Key | Meaning |
|---|---|---|
| Solstice weights (`.safetensors`) | `config` | which constructor config to use (`configs/d62-1211.json`, ...) |
| | `guidance_distilled` | `"true"` for Guidance and Turbo models: `w` input, Euler, no CFG |
| | `sampling_steps` | default steps (`steps` 0) |
| | `sampler` | default solver (`euler` / `heun`) |
| LoRA (`.safetensors`) | `alpha` | scale = strength × alpha / rank (default alpha = rank) |
| Prism encoder folder | `config.json` `"model_type": "solstice_prism"` | listed as a Prism encoder |
| ONNX | path `<release>/<variant>/<precision>.onnx` | looked up in `catalog.json` for steps and solver; inputs `w` and `sc` mark guided and self-conditioned graphs |

LoRA keys are exact linear module names with `.A`/`.B` or `.lora_A.weight`/`.lora_B.weight`; unknown keys, duplicates and shape mismatches are errors. Slider LoRAs also carry `slider`, `slider_minus`, `slider_plus` and `slider_range`, which the loader ignores.

## Tests

```sh
HF_HUB_OFFLINE=1 PYTHONPATH=/path/to/ComfyUI python -m unittest discover -s tests -v
```

- CI (GitHub and Forgejo Actions) runs this on every push and pull request against a **pinned ComfyUI checkout**, with no model weights.
- **Package scan:** before the tests, CI runs `.github/scripts/scan_package.py` over the files the Comfy registry receives (`git ls-files` minus `.comfyignore`) and fails on network, process, environment, pickle and `torch.load` calls outside `.github/scripts/scan_allowlist.txt` (empty). The registry's own scanner hides a flagged version from ComfyUI Manager, which is why the Lospec node (the one network fetch) moved to [its own pack](https://github.com/thalismind/comfyui-pixel-art-lospec) in 0.3.1. Code that needs the network belongs in a separate pack.
- It covers node sockets, solver guidance and self-conditioning, LoRA isolation, mask polarity, the Prism conditioning contract, pinned downloads (with a tiny random Prism), and each feature module.
- **`tests/test_workflows.py`** checks every example canvas's `widgets_values` against the nodes' current inputs, and that each example PNG's embedded workflow equals its JSON. Run it after changing any input list.
- Real Prism weights: set `PIXEL_ART_PRISM_60M` and `PIXEL_ART_PRISM_140M` to clones of the Hub repos; otherwise those tests are skipped.
- Weight checks need local release files: `python -m scripts.check_matrix /path/to/solstice-62m-pixel-art cuda` gives every file a two-step real forward (a smoke test, not a quality score).

## End-to-end check before a release

The unit suite cannot see what the frontend does with a saved canvas, so before a release run every example through a real ComfyUI at the CI-pinned revision:

1. **API run:** POST each `example_workflows/api/*.api.json` to `/prompt`, one at a time with bounded waits, and compare each output with the shipped example PNG (by eye, plus a pixel diff; a few pixels of colour drift between GPUs is normal).
2. **Canvas run:** load each canvas JSON in the pinned frontend (a headless browser works), convert it with `graphToPrompt`, and queue that. This is the step that catches shifted widget values; the converted prompt should give the same image as the API JSON.
3. **Turbo pass:** switch the picker to Turbo 20 and 5-step and run again; note what degrades (it caught the tileset and 5-step edit notes).
4. Run it twice to confirm the results are deterministic.

For the 0.3.0 release the end-to-end check ran all 27 examples through the API and all 27 canvases through the frontend (identical images, pixel for pixel), plus a Turbo pass over the 25 examples that existed before the two new nodes (44 runs). The pack has 26 examples since 0.3.1; the Lospec example moved to the Lospec pack.

## Releasing

1. Bump `version` in `pyproject.toml`, add the CHANGELOG section (and optionally `RELEASE_NOTES_<version>.md`), merge to `main`.
2. Push the tag `v<version>`. [publish.yml](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/.github/workflows/publish.yml) checks that the tag matches `pyproject.toml`, runs the package scan and the test suite, publishes to the Comfy registry, then creates the GitHub release page from a root `RELEASE_NOTES_<version>.md` or else the CHANGELOG section.
3. The manual **GitHub release** workflow ([github-release.yml](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/.github/workflows/github-release.yml)) creates or updates the page for an existing tag.
4. Check that ComfyUI Manager offers the new version (the registry can hold a version as pending or flagged).
