# Google Summer of Code 2026 — Final Work Report

**Contributor:** Steve Chen

**Organization:** Python Software Foundation (pocketpy)

**Project:** Build a Vibe Coding Agent in Python for Creating Games

**Mentor:** blueloveTH

**Project page:** https://summerofcode.withgoogle.com/myprojects/details/Vx6Qs9IE

---

## 1. Project goals

Build a Godot editor plugin that turns a natural-language prompt into a game-ready
pixel-art asset — icon, tile, block, character, spritesheet, scene — generated,
post-processed into clean pixels, and saved into the project, **without leaving the
editor**. A secondary goal was to evaluate which image-generation provider is
actually suitable for small pixel-art assets, and to make the backend easy to
extend with new providers, asset types, and game styles.

## 2. What I built

- **The plugin, end to end.** A GDScript `EditorPlugin` frontend
  (`addons/vibe_agent/`) talks over local HTTP to a Python FastAPI backend that
  interprets the prompt, calls an image provider, post-processes the result, and
  writes PNG(s) into the chosen `res://` folder. Endpoints: `/vibe/generate`,
  `/vibe/modify`, `/vibe/automate`, `/vibe/options`.
- **Two image providers behind one interface:** **PixelLab** (pixel-art native)
  and **OpenAI GPT Image** (`gpt-image-1`).
- **A data-driven style system** — per-game style packs, reference images, and
  material/layout tables — so a new game style or block material is a data edit,
  not a code change.
- **A modular backend (`server_2/`).** The whole generate path is one small
  pipeline; every extension point (asset type, provider, workflow, composer, edit
  action) is a class selected from a registry by a string key, with no `if/elif`
  type-branching. Each module has a focused test.
- **Two technical write-ups** — a workflow/architecture paper and an empirical
  four-provider comparison (included as sub-pages of this wiki).

## 3. The plugin in the Godot editor

> 📷 **Screenshots to add.** These are the in-editor "live" shots. Capture each in
> Godot, then either **drag the image straight into the wiki editor** (it uploads
> and inserts a URL for you), or drop the files into the repo under
> `md/images/editor/` and replace each placeholder below with
> `![caption](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/editor/<name>.png)`.

**3.1 Right-click → Vibe menu**

> 📷 *[Screenshot: FileSystem dock, right-click a folder → `Vibe: Generate Asset`
> menu item visible.]*

The plugin lives in the editor's own context menus — no external window, no copy-
paste. Generate from a folder, Modify from an image, Automation from a scene node.

**3.2 The Generate dialog**

> 📷 *[Screenshot: the Generate dialog open — the **style** dropdown and **provider**
> dropdown, and the prompt field with something like `a 32x32 pixel pickaxe icon`.]*

One dialog: pick a style pack and a provider, type a prompt, hit generate. Style
and provider lists come from the backend's `/vibe/options`, so they stay in sync
with what's installed.

**3.3 Result written into `res://`**

> 📷 *[Screenshot: the FileSystem dock after generation — the new PNG(s) sitting in
> the chosen folder, ideally with the image preview visible.]*

The finished PNG lands directly in the project folder you invoked it from, already
post-processed (palette-snapped, transparent background), ready to drop into a
scene.

**3.4 Modify / Automate (optional shots)**

> 📷 *[Optional: the Modify dialog resizing an image (e.g. `resize into 16:9`), and
> the Automation dialog acting on selected scene nodes.]*

## 4. Results — what it generates

All images below are **real outputs of the plugin**, straight from the pipeline.

**4.1 Assets from a single prompt**

An item, a consumable, and a character — each generated from one line of text and
post-processed into clean pixels:

| `a golden axe` | `a healing potion` | `an armored knight` |
|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/axe.png" width="150"> | <img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/pixellab%20potion%2024_x8.png" width="150"> | <img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/_sources/gpt%20knight%20400x400.png" width="150"> |

**4.2 Scenes**

Larger multi-element scenes generate up to each provider's resolution ceiling:

<img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/pixellab_scene_400x224.png" width="440">

## 5. Key finding — native vs. downscale

The core empirical result of the project. A **pixel-art-native** model (PixelLab)
places pixels directly on the target grid; a **general** model (OpenAI GPT Image)
only emits ~1024 px and must be downscaled and palette-snapped, which cannot stay
pixel-clean at small sizes. Same prompt, same size, two providers:

**24×24 icon** (shown enlarged)

| PixelLab (native) | OpenAI (1024 → downscaled) |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/pixellab_icon_24.png" width="180"> | <img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/openai_icon_24.png" width="180"> |

**24×24 tile** (shown enlarged)

| PixelLab (native) | OpenAI (1024 → downscaled) |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/pixellab_tile_24.png" width="180"> | <img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/openai_tile_24.png" width="180"> |

At 16–32 px the native model wins clearly; the gap closes as the target size grows.
This is what drives the "route by size" recommendation in the papers. The full
four-provider comparison (adding Meowa and FrameRonin, across tiles, characters,
icons, and scenes) is in the **Provider Comparison** sub-page.

## 6. Current state & what's left

**Working end to end:** generate, modify (resize / aspect / rotate), and automate
all run from the Godot editor against the local backend. Icons, tiles (16/24/32),
characters (32/36), blocks, isometric blocks, spritesheets, and ground atlases
generate at their target sizes; scenes generate up to each provider's ceiling. The
v2 backend has module-level tests.

**What's left:**

- **LLM semantic routing.** Asset type is decided by a keyword table today, with
  `icon` as fallback; the planned LLM layer that infers type from ambiguous content
  words ("a cozy tavern" → scene) has a defined insertion point but is not built yet.
- **Adopt a native batch provider (Meowa).** The survey found it native at small
  sizes and batch-productive; it fits the existing `Provider` interface and would be
  a one-class addition.
- **Size-aware provider routing, batch/atlas output, and scenes above PixelLab's
  400 px ceiling** — described in the papers' future-work sections.

## 7. Code — branch history & contributions

**Repository:** https://github.com/Steve5829/godot-vibe-plugin

Developed as three stage branches — `v0`, `v1`, `v2` — each a self-contained,
runnable stage with its own README, plus `review-fixes`, which is `v2` with the
deployment and startup fixes from PRs #5–#6. **`review-fixes` is the final,
deployable version** to actually run.

| Branch | Stage | What it added | Backend |
|--------|-------|---------------|---------|
| `v0` | Prototype | generate / modify / automate; structured (non-code) planning; PixelLab | `server/server.py` |
| `v1` | Style modeling | per-game style packs, reference images, GPT Image provider, block composition, evaluation cases + tests | `server/server.py` |
| `v2` | Modular rewrite | same behavior re-expressed as a small polymorphic pipeline — registry dispatch instead of `if/else`, data resolved at load, per-module tests | `server_2/` |
| `review-fixes` | Deployable (current) | `v2` + deployment/config fixes (host binding, `env.example`, project settings) and a startup null-guard on the client HTTP nodes | `server_2/` |

**Upstream contributions** (merged into `pocketpy/godot-vibe-plugin`):

- **#2** — [init: initialize official vibe agent plugin repository](https://github.com/pocketpy/godot-vibe-plugin/pull/2) — merged 2026-03-26.
- **#3** — [Vibe agent](https://github.com/pocketpy/godot-vibe-plugin/pull/3) — merged 2026-07-02 (53 commits; mid-term deliverable).
- **#4** — [v2](https://github.com/pocketpy/godot-vibe-plugin/pull/4) — merged 2026-08-12 (91 commits; the modular v2 rewrite — main final deliverable).
- **#5** — [small fixes](https://github.com/pocketpy/godot-vibe-plugin/pull/5) — merged 2026-08-17 (deployment/config fixes: host binding, `env.example`, project settings).
- **#6** — [fix guard vibe client http nodes against null on startup](https://github.com/pocketpy/godot-vibe-plugin/pull/6) — open (4 commits; hardens plugin startup).

**Where the work lives in `v2`, for a fast read:**

- `server_2/generate/pipeline.py` — the entire generate path.
- `server_2/generate/router.py`, `asset.py`, `plan.py` — routing and the Plan contract.
- `server_2/generate/provider.py` — PixelLab + GPT Image behind one `generate(plan)`.
- `server_2/generate/composer.py`, `workflow.py` — block/isometric composition, slicing.

## 8. Full write-ups

The two technical papers are included as sub-pages of this wiki (full text and
images):

- **Godot Asset Generator — Workflow, Architecture, and Provider Comparison
  (PixelLab vs OpenAI)** — end-to-end workflow, the v2 code architecture with
  excerpts, and the native-vs-downscale analysis.
- **Provider Comparison — Multi-Tool Survey** — same-prompt quality survey across
  four providers (PixelLab, OpenAI, Meowa, FrameRonin) over tiles, characters,
  icons, and scenes.

## 9. Challenges & what I learned

- **Native low-res vs. high-res-then-downscale is the dominant quality factor at
  16–32 px.** A pixel-art-native model places pixels on the grid; a general model
  renders at 1024 and must be downscaled and palette-snapped, which loses detail at
  24 px. This finding, validated across four tools, shaped the provider
  recommendation and the "route by size" direction.
- **Designing for extension pays off.** Registry dispatch over type branching meant
  that acting on the survey's finding — adopting a native provider — becomes a
  one-class change, not a rewrite. Measurement and architecture reinforce each other.
- **Post-processing is where small pixel art is won or lost** — alpha-preserving
  palette snapping, outline handling, and honest downscaling matter as much as the
  model choice.

---

*Google Summer of Code 2026 final work submission. The main deliverable is the v2
rewrite (PR #4); the deployable build is the `review-fixes` branch (§7). Work may
continue on the repository afterward.*
