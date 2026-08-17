**Contributor:** Steve Chen

**Organization:** Python Software Foundation (pocketpy)

**Project:** Build a Vibe Coding Agent in Python for Creating Games

**Mentor:** blueloveTH

**Project page:** https://summerofcode.withgoogle.com/myprojects/details/Vx6Qs9IE

---

## About me

I'm **Steve Chen**, a computer science
student at The Ohio State University with a strong interest in developer tools. I
spent Google Summer of Code 2026 with **pocketpy**, mentored by **blueloveTH**,
building this text-to-pixel-art plugin for the Godot editor. The project drew me in
because it sits at the intersection of two things I enjoy: building editor tooling
that developers actually reach for, and pushing generative models to produce
something as constrained and unforgiving as clean, game-ready pixel art.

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

Everything happens inside the editor's own right-click menus: describe the asset in
plain language, and a finished PNG lands in your `res://` folder.

**1 · Where it lives** — the plugin adds its actions to the editor's context menus:
**Generate** / **Modify** on a folder or image (FileSystem dock), and **Automation**
on a scene node (Scene dock, e.g. `rename all children as "child_%d"`):

| FileSystem menu | Scene-dock menu |
|:---:|:---:|
| <img alt="Vibe Generate / Modify in the FileSystem menu" src="https://github.com/user-attachments/assets/5302f37e-84f4-459c-94e6-df80ff2fd7e5" width="300"> | <img alt="Vibe Automation in the Scene-dock menu" src="https://github.com/user-attachments/assets/beb2714e-e1c2-4a79-8099-400a960ed0ff" width="300"> |

**2 · Pick a Style Target and a Provider** — both lists come from the backend (`/vibe/options`):

| Style Target | Provider |
|:---:|:---:|
| <img alt="Style Target dropdown" src="https://github.com/user-attachments/assets/8594464b-0f51-4378-a2d6-c3e9443991b6" width="300"> | <img alt="Provider dropdown" src="https://github.com/user-attachments/assets/8442a351-bb9e-4511-bc9d-4bc188e677f0" width="300"> |

**3 · Type a prompt → Generate → the asset lands in `res://`**

`a magic book icon`, Core Keeper style, PixelLab → a clean 32×32 sprite with a
transparent background:

| Generate dialog | | Result |
|:---:|:---:|:---:|
| <img alt="Generate dialog with prompt filled in" src="https://github.com/user-attachments/assets/d3f3e875-e60e-4ed1-a4b0-05e169515009" width="300"> | ➡️ | <img alt="Generated magic book, 32×32" src="https://github.com/user-attachments/assets/d39cff1d-6623-46af-a963-c386e0e445b6" width="170"> |

**4 · Modify** — right-click any generated PNG → `Vibe: Modify Asset` (e.g. `resize the image into 16:9`):

| Generated asset | | Modify dialog |
|:---:|:---:|:---:|
| <img alt="the generated magic book" src="https://github.com/user-attachments/assets/d39cff1d-6623-46af-a963-c386e0e445b6" width="150"> | ➡️ | <img alt="Vibe Modify dialog" src="https://github.com/user-attachments/assets/028ffe80-8234-4cd2-809d-012b11c9dcd7" width="280"> |

## 4. Results — what it generates

All images below are **real outputs of the plugin**, straight from the pipeline.

**4.1 Assets from a single prompt**

A consumable and a character — each generated from one line of text and
post-processed into clean pixels:

| `a healing potion` — PixelLab, 24px (×8) | `a knight character` — GPT Image, 1024px |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/pixellab%20potion%2024_x8.png" width="170"> | <img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/openai_character_source_1024.png" width="170"> |

**4.2 Scenes**

Larger multi-element scenes generate up to each provider's resolution ceiling —
PixelLab caps at 400 px, OpenAI renders the full target:

| PixelLab — 400×224 (max) | OpenAI GPT Image — 640×360 |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/pixellab_scene_400x224.png" width="320"> | <img src="https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/openai_scene_640x360.png" width="320"> |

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
- **#6** — [fix guard vibe client http nodes against null on startup](https://github.com/pocketpy/godot-vibe-plugin/pull/6) — merged 2026-08-17 (4 commits; hardens plugin startup).

**Where the work lives in `v2`, for a fast read:**

- `server_2/generate/pipeline.py` — the entire generate path.
- `server_2/generate/router.py`, `asset.py`, `plan.py` — routing and the Plan contract.
- `server_2/generate/provider.py` — PixelLab + GPT Image behind one `generate(plan)`.
- `server_2/generate/composer.py`, `workflow.py` — block/isometric composition, slicing.

## 8. Full write-ups

The two technical papers are included as companion pages in this wiki (full text
and images):

- [[GSoC 2026: Workflow, Architecture & Provider Comparison]] — end-to-end
  workflow, the v2 code architecture with excerpts, and the native-vs-downscale
  analysis.
- [[GSoC 2026: Provider Comparison — Multi‐Tool Survey]] — same-prompt quality
  survey across four providers (PixelLab, OpenAI, Meowa, FrameRonin) over tiles,
  characters, icons, and scenes.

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
