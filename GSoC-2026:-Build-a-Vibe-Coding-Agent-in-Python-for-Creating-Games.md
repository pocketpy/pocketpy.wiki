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
  four-provider comparison (included as **Appendix A** and **Appendix B** below).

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
icons, and scenes) is in **Appendix B**.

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

The two technical papers are included in full below (all text and images):

- **Appendix A — Workflow & Code Architecture** — end-to-end workflow, the v2 code
  architecture with excerpts, and the native-vs-downscale analysis (PixelLab vs
  OpenAI).
- **Appendix B — Provider Comparison (Multi-Tool Survey)** — same-prompt quality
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
continue on the repository afterward. The two technical papers follow as
Appendix A and Appendix B.*

---
---

# Appendix A — Workflow & Code Architecture

*Godot Asset Generator Plugin — Workflow and Provider Comparison (PixelLab vs OpenAI)*

### 1. Project overview

A Godot editor plugin that turns a text prompt into a game-ready pixel-art asset without leaving the editor. The user types "a healing potion" (optionally with a size and a target game style); the asset is generated, post-processed into clean pixels, and saved into the project's asset folder.

Two halves:

* **Frontend** — a Godot `EditorPlugin` in GDScript (`addons/vibe_agent/vibe_plugin.gd`, registered via `plugin.cfg`). Draws the editor panel, collects the prompt and parameters, and calls the backend over local HTTP.
* **Backend** — a Python FastAPI service that does the work: interpret the prompt, call an image-generation provider, post-process the result. Runs at `127.0.0.1:8000`.

The project has grown in three stages, kept as branches: **v0** a single-file prototype (generate / modify / automate, PixelLab only, no style system), **v1** a full style layer (per-game style packs, reference images, tests), and **v2** the current branch — a modular rewrite of the backend as `server_2/`, where each step is a small module with a single responsibility. The workflow below describes the v2 logic.

Every design decision in v2 follows one creed, stated in the backend README and visible throughout §4: **one pipeline with single-responsibility steps; polymorphism and dict dispatch instead of `if/else`; data resolved once at load; new capability added alongside the old, never replacing it in place.**

---

### 2. Workflow

#### 2.1 End-to-end path

```
Artist in Godot editor
   │  types prompt (+ size, style, provider)
   ▼
GDScript plugin ──HTTP──► FastAPI backend (127.0.0.1:8000)
                              │
                              ▼
     Request        raw user input (prompt, size, folder, style, provider)
                              │
                              ▼
     route()        infer the asset type from the prompt → pick an Asset class
                              │
                              ▼
     build_plan()   the Asset turns the Request into a Plan
                              │
                              ▼
     Plan           data contract: size, output folder, flags (compose_mode, reference_mode, …)
                              │
                              ▼
     generate()     the chosen Provider calls its image API with the Plan
                              │
                              ▼
     compose + post-process   stitch (if needed), downscale, palette snap
                              │
                              ▼
     save           write PNG to the project's asset folder
                              │
                   ◄──── response ────┘
   │
   ▼
Asset appears in Godot, ready to use
```

#### 2.2 Step by step (v2)

1. **Request** — the plugin's HTTP payload becomes a `Request`: prompt, size, output folder, style, provider. It only stores the input, it does not interpret it.
2. **route()** — decides the asset type by **deterministic keyword matching**: the prompt is checked against a keyword table (`icon`, `block`, `isometric`, `composite`, `spritesheet`, `atlas`) and the corresponding `Asset` class is returned. Selection happens once here through a lookup, so no other step branches on type. When nothing matches, it defaults to `icon` — this is also the path a plain "scene" prompt takes, since a scene is generated as a single image at the requested size rather than a dedicated asset type. An LLM layer for inferring type from ambiguous content words is planned but not built (§5).
3. **build_plan()** — the selected `Asset` converts the `Request` into a `Plan`. It reads the Asset's own class attributes (workflow, compose mode, palette-snap count, …) and freezes them into the contract. The LLM can enter *here*, but only for **reference-trait extraction**: when an asset is generated against a target style, a vision model summarizes transferable traits (palette, outline, shading) from a chosen reference image and appends them to the description. It never decides the asset type, and it is fail-safe — an empty or failed reply just leaves the description unchanged (see §4.6).
4. **Plan** — the single data contract every downstream step reads: refined description, target size, output folder, and flags such as `compose_mode`, `reference_mode`, and `snap_colors`.
5. **generate()** — the `Provider` named in the request (PixelLab, GPT Image) is looked up in a table and called with the `Plan`. Every provider exposes the same `generate(plan)` signature, so the caller never branches on which provider it is.
6. **compose + post-process** — multi-part assets (block faces, isometric cubes) are stitched by a `Composer`; sheet assets are sliced into cells. The result is brought to the target size and its palette is snapped.

   Example of the compose step — a block generated as a grass top and a dirt front, stitched into one 32×48 texture:

   ![composed block](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/forest_grass_dirt_32x48.png " =196x294")
7. **save** — optional per-asset cleanup (outline removal, palette snap) runs, then the finished PNG is written to the asset folder and the path is returned to the plugin.

#### 2.3 Endpoints

The backend exposes `/vibe/generate` (new asset), `/vibe/modify` (geometric edit of an existing image — resize / aspect / rotate), `/vibe/automate` (prompt + selected nodes → structured editor actions), and `/vibe/options` (styles and providers the plugin queries at startup for its dropdowns).

---

### 3. Provider comparison

#### *(see the full four-provider study in **Appendix B**)*

#### 3.1 The core divide

The single fact that organizes everything below: **native low-resolution generation** (PixelLab) versus **high-resolution generation followed by downscaling** (OpenAI GPT Image).

In the first family the model decides where each pixel sits. In the second, pixel placement is reconstructed by a post-processing pipeline that has to collapse soft, anti-aliased AI color onto a clean grid. At 16–24 px this divide dominates every other consideration, because a 24×24 tile is only 576 pixels — any smear or leftover in-between color has nowhere to hide.

#### 3.2 Providers under test

| Provider | Kind | Native size capability | Status |
|----------|------|------------------------|--------|
| **PixelLab** | Pixel-art-specific API | Renders directly at small target sizes (16/32, etc.) | Integrated |
| **OpenAI GPT Image** (`gpt-image-1`) | General-purpose | Emits only 1024×1024 / 1024×1536 / 1536×1024; must be downscaled | Integrated |

#### 3.3 Per-provider analysis

For each provider: what it does well and, argued from evidence, where it falls short. The recommendations follow from these limitations, not from a single score.

##### PixelLab

**Strengths.** Renders natively at the target resolution, so pixel placement is decided by the model, not by downscaling. Edges land on-grid and the palette is already tight, which means minimal post-processing and the most predictable behavior at 16–24 px.

**Limitations.**

* *Low texture information density.* In the forest-ground example (see 3.5) the PixelLab tile is dark, low-frequency, and blobby — clean pixels but little material detail. Fine for a hero prop; flat for a ground texture that must tile and carry surface interest.
* *Narrow stylistic range.* Pixel-specialization is a double edge: outputs converge on one "correct" pixel look and are harder to push toward a specific game's art direction (Terraria's high-contrast dithering vs Core Keeper's soft internal glow). Style must be coaxed through prompt wording.
* *Weakest where general models are strongest.* At scene scale (640×360), where composition and palette richness matter more than per-pixel grid discipline, the small-size specialization stops being an advantage.
* *Hard 400 px resolution ceiling.* The PixelLab API rejects any dimension above 400 px (a 640-wide request returns HTTP 422). It therefore **cannot render the 640×360 scene target at all** — the largest same-aspect scene it can produce is 400×224. This is a firm capability gap at scene scale, not a quality judgement: for a full 640×360 concept scene PixelLab is simply out of range, and the comparison in that row is between a true 640×360 (OpenAI) and PixelLab's 400×224 ceiling.

**Takeaway:** default for small icons/characters where grid-clean edges dominate; suspect for high-detail textures, and unavailable above 400 px, which rules it out for full-resolution scenes.

##### OpenAI GPT Image (`gpt-image-1`)

**Strengths.** Strong prompt understanding and rich, varied output; the forest-ground example (3.5) shows denser grass grain and a brighter, more materially convincing surface than PixelLab. Good stylistic range for scenes and references.

**Limitations.**

* *No native small size — everything is a downscale.* The model only emits 1024-class images (sizes forced to 1024×1024 / 1024×1536 / 1536×1024). Every 16/24/32 asset is a large image squeezed down.
* *Soft intermediate colors.* An anti-aliased source carries AI in-between colors that must be quantized away (`MEDIANCUT`). Without that step the palette is not pixel-clean; with it, fine detail is the first thing lost. This is the central weakness at 24 px.
* *Aspect-ratio coarseness.* Only three coarse aspect ratios, so non-matching targets are cropped or stretched before downscaling — extra edge damage for characters and odd tile shapes.
* *Cost and latency.* A full 1024 render per 24×24 tile is expensive and slow versus a native small-size call — a real concern for batch atlas generation.

**Takeaway:** strong for scenes and style references at 640×360; structurally handicapped at 16–24 px.

#### 3.4 Result grid — `provider × asset type × size`

Same prompt per row, only the size and provider change. Images are shown **upscaled ×8 (nearest-neighbor)** for legibility — the true asset sizes are as labeled (16/24/32 px, etc.); scenes are at native size.

**Tile — 16×16**

| PixelLab | OpenAI GPT Image |
|----------|------------------|
|  ![PixelLab tile 16](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/pixellab_tile_16.png) |  ![OpenAI tile 16](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/openai_tile_16.png) |

**Tile — 24×24 (tentative tile size)**

| PixelLab | OpenAI GPT Image |
|----------|------------------|
|  ![PixelLab tile 24](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/pixellab_tile_24.png " =192x") |  ![OpenAI tile 24](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/openai_tile_24.png) |

**Tile — 32×32**

| PixelLab | OpenAI GPT Image |
|----------|------------------|
|  ![PixelLab tile 32](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/pixellab_tile_32.png) |  ![OpenAI tile 32](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/openai_tile_32.png) |

**Character — 32×32**

| PixelLab | OpenAI GPT Image |
|----------|------------------|
|  ![PixelLab char 32](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/pixellab_character_32.png) |  ![OpenAI char 32](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/openai_character_32.png) |

**Character — 36×36**

| PixelLab | OpenAI GPT Image |
|----------|------------------|
|  ![PixelLab char 36](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/pixellab_character_36.png) |  ![OpenAI char 36](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/openai_character_36.png) |

**Scene — 640×360** (PixelLab capped at its 400 px ceiling → 400×224; OpenAI at the true target)

| PixelLab (400×224, max) | OpenAI GPT Image (640×360) |
|-------------------------|----------------------------|
|  ![PixelLab scene](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/pixellab_scene_400x224.png) |  ![OpenAI scene](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/openai_scene_640x360.png) |

#### 3.5 Existing head-to-head examples

These are real artifacts from earlier runs (the v0/v1 style-benchmark runner, `experiment.py`, renders an item × style matrix offline for exactly this kind of side-by-side). Sizes are not aligned to the targets above (128×128 and 64×64), so they illustrate quality character only, not the formal comparison.

**Forest ground texture, 128×128:**

| PixelLab | OpenAI GPT Image |
|----------|------------------|
|  ![pixellab forest ground](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/forest_ground_128x128.png) |  ![openai forest ground](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/forest_ground_openai_128x128.png) |

The PixelLab tile is darker, low-frequency, and blobby — clean pixels but sparse texture. The OpenAI tile is brighter with dense grass grain and richer detail, but retains AI in-between colors unless the palette-snap step is applied.

**High-resolution style reference, 1024×1024** (the kind of rich, full-resolution source a general model produces before downscaling — it is exactly this density that must survive the squeeze to a 24 px tile):

 ![forest style reference](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/core_keeper_forest_style_ref.png)

**OpenAI GPT Image 1024×1024 sources** (every small OpenAI asset in 3.4 starts as one of these and is then downscaled):

| Tile source | Character source |
|-------------|------------------|
|  ![openai tile 1024 source](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/openai_tile_source_1024.png) |  ![openai character 1024 source](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/openai_character_source_1024.png) |

**Style benchmark, PixelLab, 64×64** (same item, three style constraints — Core Keeper / Minecraft / Terraria):

| Item | Core Keeper | Minecraft | Terraria |
|------|-------------|-----------|----------|
| Iron Sword |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/core_keeper_iron_sword.png " =193x193") |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/minecraft_iron_sword.png " =157x157") |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/terraria_iron_sword.png " =155x155") |

---

### 4. Code architecture

The v2 backend is built from one idea: **a string key selects a class from a registry, and every class in that family shares one method signature.** No step branches on the asset type, the provider, or the workflow — it looks the object up in a table and calls the same method, so type-specific behavior lives inside the classes as *data*, not as `if/elif` chains scattered through the pipeline.

#### 4.1 The whole run in nine lines

`Pipeline.run` is the entire generate path. The four steps map 1:1 onto the workflow in §2:

```python
class Pipeline:
    def run(self, request):
        asset = route(request)()
        plan = asset.build_plan(request)
        provider = PROVIDER_CLASSES[request.provider]()
        return WORKFLOW_CLASSES[plan.workflow]().execute(plan, provider)
```

`route` picks the Asset class, the Asset builds a `Plan`, the request names the Provider, and the Plan names the Workflow. Three of the four lines are a table lookup. There is no `if asset_type == …` anywhere below this method — the Plan already carries every decision.

#### 4.2 Registry dispatch, everywhere

The same shape repeats across the codebase. Each registry maps a key to a class (or function), and each family shares one call signature:

| Registry | Key comes from | Family | Shared call |
|----------|----------------|--------|-------------|
| `ASSET_CLASSES` | `route()` keyword match | `Asset` subclasses | `build_plan(request)` |
| `PROVIDER_CLASSES` | `request.provider` | `Provider` subclasses | `generate(plan)` |
| `WORKFLOW_CLASSES` | `plan.workflow` | `Workflow` subclasses | `execute(plan, provider)` |
| `COMPOSER_CLASSES` | `plan.compose_mode` | `Composer` subclasses | `compose(faces, layout)` |
| `AUTOMATE_STRATEGIES` | `body.mode` | planner functions | `plan(prompt, nodes)` |
| `ACTION_APPLIERS` | `plan["action"]` | modify functions | `apply(image, plan)` |

The router is the canonical example — the only place asset type is decided, a plain keyword table with an explicit fallback:

```python
KEYWORDS = {
    "composite": "isometric_composite",
    "isometric": "isometric",
    "block": "block",
    "spritesheet": "spritesheet",
    "atlas": "ground_atlas",
    "icon": "icon",
}

def route(request):
    text = request.prompt.lower()
    for key, value in KEYWORDS.items():
        if key in text:
            return ASSET_CLASSES[value]
    return ASSET_CLASSES["icon"]
```

Adding a new asset type is: write the `Asset` subclass, add it to `ASSET_CLASSES`, add one keyword. The pipeline, the providers, and the save step are untouched.

#### 4.3 Assets are thin subclasses — variation as data

Each asset type is a handful of class attributes over a shared base. The base holds the defaults and the one non-trivial method (`build_plan`); subclasses override only what differs:

```python
class Asset:
    no_background = True
    workflow = "icon"
    reference_dir = "icon"
    reference_mode = "none"
    snap_colors = 0
    compose_mode = "two_face"
    deoutline = None

    def faces_for(self, request):
        return None

    def describe(self, request, description):
        return description


class IconAsset(Asset):
    reference_mode = "analyze"


class BlockAsset(Asset):
    no_background = False
    workflow = "block"
    reference_dir = "block_texture"
    snap_colors = 32
    block_faces = ("top", "front")


class IsometricBlockAsset(BlockAsset):
    compose_mode = "isometric"
    block_faces = ("top", "front", "side")
```

`IconAsset` differs from the base by a single line. An isometric block is a regular block with a third face and a different composer — expressed as two attribute overrides, no new logic. The behavior that *is* code (`faces_for`, `describe`) is overridden only where a type genuinely needs it (blocks split a material into per-face descriptions; everything else uses the base no-ops).

#### 4.4 The Plan is the single contract

`build_plan` runs once, reads the Asset's attributes, and freezes every downstream decision into one dataclass. After this point nothing re-derives anything — each step only *reads* the Plan:

```python
@dataclass
class Plan:
    description: str
    width: int
    height: int
    output_folder: str
    filename: str
    no_background: bool = True
    workflow: str = "icon"
    faces: dict | None = None
    reference_mode: str = "none"
    reference_image: str | None = None
    snap_colors: int = 0
    compose_mode: str = "two_face"
    deoutline: dict | None = None
    block_layout: dict | None = None
```

The provider reads `width`/`height`/`no_background`; the workflow reads `compose_mode`/`faces`; the save step reads `snap_colors`/`deoutline`. Because the contract is explicit and flat, a step can be tested in isolation by handing it a literal `Plan`.

#### 4.5 Data-driven, not hard-coded

Materials, per-style block layouts, and the block-prompt wrapper are loaded from JSON at import time and turned into lookup dicts. Adding a material or a game style is a JSON edit, not a code change:

```python
BLOCK_MATERIALS = {
    name: _material(entry)
    for name, entry in json.loads(MATERIALS_PATH.read_text()).items()
}

def match_material(prompt):
    words = tokens(prompt)
    for material in BLOCK_MATERIALS.values():
        if any(keyword in words for keyword in material["keywords"]):
            return material
    return None
```

`block_layout(style)` resolves the same way — the layout for a style is looked up once and merged with a default, so the composer never carries per-style constants. This keeps the pixel-placement rules (how tall the top face is, how many colors to snap to) in data where an artist can tune them. It is the "resolve data once, at load" half of the creed: config is normalized when read, so the consuming code is pure lookup with no fallback branches.

#### 4.6 The LLM is optional and isolated

Routing is deterministic keyword-first (§4.2). The LLM is reserved for the two jobs a table cannot do, and it is fail-safe by construction — every call goes through one wrapper that returns an empty string on any error, so an outage degrades to the deterministic path instead of failing the request:

```python
def chat(messages, temperature=0.1, response_format=None):
    if not OPENAI_API_KEY:
        return ""
    try:
        response = requests.post(OPENAI_BASE_URL + "/chat/completions", ...)
        response.raise_for_status()
        choices = response.json().get("choices") or []
        return choices[0]["message"]["content"].strip() if choices else ""
    except Exception as exc:
        print("llm chat failed:", exc)
        return ""
```

Its two call sites:

* **Reference trait extraction** (icons and ground atlases). When an asset is generated with a target style, `analyze_reference` shows the reference image to a vision model and asks for *transferable* traits (palette, outline, shading) that are appended to the description — with an explicit instruction never to copy the image or mention its checkerboard background. An empty reply simply leaves the description as-is.
* **Editor automation.** `/vibe/automate` turns a plain-language editor instruction into a constrained JSON action list, validated against a fixed `ACTION_CATALOG` before it is returned. The `"rule"` strategy is a keyword-only fallback for the same task.

#### 4.7 A few elegant details

* **Alpha-preserving palette snap.** Quantizing an RGBA image would fold transparency into the palette. `snap_palette` splits the alpha channel off, MEDIANCUT-quantizes only the RGB, then re-attaches the original alpha — the clean-up step that reins in OpenAI's soft in-between colors (§3.2) without eating the cut-out edge:

  ```python
  alpha = image.getchannel("A")
  quantized = image.convert("RGB").quantize(
      colors=colors, method=Image.MEDIANCUT, dither=Image.NONE)
  result = quantized.convert("RGBA")
  result.putalpha(alpha)
  ```

* **The downscale, in one place.** The native-vs-downscale divide of §3.1 is literally the last line of `GPTProvider.generate`: the model can only emit 1024-class sizes (`openai_image_size` snaps to the nearest of three), so the output is LANCZOS-resized to the real target before it leaves the provider. PixelLab returns the target size directly and has no such line.

* **Isometric faces by inverse mapping.** The composite block composer projects each square face onto a parallelogram by walking the destination pixels and solving for the source `(u, v)` with the inverse of the face's affine basis, skipping anything outside the unit square and shading each face by a fixed factor — a self-contained rasterizer in ~30 lines, no image library transform needed.

#### 4.8 Test surface

Each module has a focused test (`test_router`, `test_generate`, `test_compose`, `test_save`, `test_block_faces`, `test_automate`). Because every step reads and writes plain data (`Request`, `Plan`, PNG bytes), the tests construct a literal input and assert on the output without standing up the HTTP layer or a live provider.

---

### 5. Limitations and future directions

The architecture is deliberately small; several capabilities are stubbed at the seam where they will later plug in, and the provider study points directly at the next integrations.

* **Semantic routing is not built yet.** Asset type is decided by the keyword table in §4.2, with `icon` as the fallback. Content words that name no type ("a wooden treasure chest", "a cozy tavern") therefore fall through to the default. The intended second layer — an LLM that makes the semantic guess a table cannot (chest → icon, tavern → scene) and fills the rest of the Plan in the same call — has a clean insertion point in `build_plan` and the same fail-safe contract as the existing LLM calls (§4.6): a type-naming keyword still wins, and an LLM outage falls back to the deterministic Plan.

* **Adopt the native batch providers from the comparison.** The companion survey finds Meowa's template mode produces *native* small sizes and returns a whole batch of variations per job — the most productive of the tools tested. It fits the existing `Provider` interface unchanged (`generate(plan)`), so adding it is one class plus one `PROVIDER_CLASSES` row. This is where the two papers meet: the §3 finding (native beats downscale at 16–32 px) becomes a one-line engineering change because of the §4 registry design.

* **Route the provider by size, not just by name.** §3 shows native tools win below ~32 px while general models win at scene scale. Today the caller picks the provider explicitly. A natural next step is a size-aware default — small assets to a native provider, scenes to a general one — so the pipeline defends the quality boundary automatically and avoids paying for a 1024 render per 24 px tile.

* **Batch and atlas output.** The pipeline returns one asset per call, but the slice workflows already crop grids, and native providers already emit variation sets. A batch endpoint that returns a whole tileset or icon set in one request is a small extension of the existing `SliceWorkflow`.

* **Scenes beyond the 400 px ceiling.** PixelLab cannot render the full 640×360 scene target (§3.3); the current answer is OpenAI at native size. Tiling a scene from native tiles, or a super-resolution pass, would let the native family reach scene scale without the downscale penalty.

* **Richer modify pipeline.** `/vibe/modify` is regex-driven today (resize, aspect, rotate). The same `ACTION_APPLIERS` registry can host LLM-planned edits and region inpainting without changing the endpoint's shape.

### 6. Conclusion

This project has two results that reinforce each other. The first is engineering: a backend built from one pattern — a key selects a class from a registry — so behavior lives in data and thin subclasses rather than branching, and the system stays small as it grows (§4).

The second is empirical: across icons, tiles, characters, and scenes, the factor that dominates quality at 16–32 px is not the model's raw strength but *where the pixels come from* — native low-resolution generation versus high-resolution generation followed by downscaling. PixelLab places pixels on the grid directly and stays clean at small sizes; OpenAI renders richly but pays for every small asset through a downscale-and-quantize pipeline. The companion survey extends the same conclusion to two more providers.

The two results close a loop. The comparison says: prefer native generation for the small assets that make up most of a 2D game, and reserve general models for scenes and style references. The architecture makes acting on that finding cheap — adopting a native provider, or routing by size to defend the boundary automatically, is a localized change, not a rewrite. Good measurements are only useful if the system can act on them; here the design was chosen so it can.

---
---

# Appendix B — Provider Comparison (Multi-Tool Survey)

A side-by-side quality survey of four text-to-pixel-art providers on the same prompts and asset types. Companion to **Appendix A** (*Godot Asset Generator — Workflow and Provider Comparison*), which deep-dives the **native vs. downscale** mechanism between PixelLab and OpenAI. Here the question is wider and simpler: **given the same request, which tool produces the more usable game asset?**


---

### 1. Providers

| Provider | How generated here | Native pixel output? | Role |
|----------|--------------------|----------------------|------|
| **PixelLab** | reused from Appendix A | yes (≤400 px)        | baseline |
| **OpenAI GPT Image** | reused from Appendix A | no (1024 render + downscale) | baseline |
| **Meowa** ([meowa.ai](http://meowa.ai)) | web UI, default settings | mode-dependent (see 4) | new  |
| **FrameRonin** ([frameronin.com](http://frameronin.com)) | web UI →preset / needs API key | no (nano-banana, 1k → downscale) | new  |


PixelLab and OpenAI are **not regenerated** — their images are reused from Appendix A as a reference line. Meowa and FrameRonin are generated on their own websites.


---

### 2. Method

* **Self-generated, not gallery images.** Every image is generated with our own prompt.
* **Same prompt per row.** Only the provider changes across a row; the asset and prompt are held fixed
* **Display.** Baseline images are shown upscaled ×8 (nearest-neighbor) for legibility

#### 2.1 Prompts

Three prompts, reused from Appendix A; for tiles only the size token changes.

* **Tile** (16 / 24 / 32): `stone floor tile <N>x<N>, seamless top-down ground texture, flat even lighting, tight limited palette, crisp hard pixels, no scene, no background`
* **Character** (32): `knight character sprite 32x32, front-facing full body, clear silhouette, readable at small size, limited palette, hard edges, transparent background`
* **Scene** (640×360): `top-down forest clearing scene 640x360, overhead orthographic view for a 2D top-down game, dirt path through grass, pixel art environment, cohesive limited palette, flat ground plane, no horizon, no side perspective, no UI, no text`
* **Icon** (24×24): `healing potion icon 24x24, front-facing, centered, clear silhouette, transparent background, readable at small size, limited palette, hard edges`


#### 2.2 Settings

| Asset | Meowa | FrameRonin |
|-------|-------|------------|
| Tile 16 | 模板生成 · 16px native · 36/job | 自由生图 · 1k → crop + downscale to 16 |
| Tile 24 | 模板生成 · 24px native · 15/job | 自由生图 · 1k → crop + downscale to 24 |
| Tile 32 | 模板生成 · 32px native · 15/job | 自由生图 · 1k → crop + downscale to 32 |
| Character 32 | 模板生成 · 32px native (64px avail) · 15/job | 常规角色 V2 preset · 1:1, 1k → downscale to 32 |
| Icon 24 | 模板生成 · 24px native (icon template) | 自由生图 / preset |
| Scene | 万能生成 → 像素场景生成 · 3:2 · 576×382 | 自由生图 (no top-down preset) · 16:9, 1k → downscale to 640×360 |

*FrameRonin: all via `gemini-2.5-flash-image` on OpenRouter. Tiles = one cell cropped from the full tiled-floor grid the model produced (see §4).*


---

### 3. Result grids

#### Tile — 16×16

| PixelLab | OpenAI | Meowa | FrameRonin |
|----------|--------|-------|------------|
|  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/pixellab_tile_16.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/openai_tile_16.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/meowa_tile_16.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/frameronin_tile_16.png) |

#### Tile — 24×24

| PixelLab | OpenAI | Meowa | FrameRonin |
|----------|--------|-------|------------|
|  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/pixellab_tile_24.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/openai_tile_24.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/meowa_tile_24.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/frameronin_tile_24.png) |

#### Tile — 32×32

| PixelLab | OpenAI | Meowa | FrameRonin |
|----------|--------|-------|------------|
|  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/pixellab_tile_32.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/openai_tile_32.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/meowa_tile_32.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/frameronin_tile_32.png) |


#### Character — 32×32

| PixelLab | OpenAI | Meowa | FrameRonin |
|----------|--------|-------|------------|
|  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/pixellab_character_32.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/openai_character_32.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/meowa_character_32.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/frameronin_character_32.png) |


#### Icon — 24×24

Icon is the plugin's own core asset type — a single item on transparent background. Unlike the other rows, there is **no reused baseline** from Appendix A, so PixelLab and OpenAI icons are generated fresh here.

| PixelLab | OpenAI | Meowa | FrameRonin |
|----------|--------|-------|------------|
|  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/pixellab_icon_24.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/openai_icon_24.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/meowa_icon_24.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/frameronin_icon_24.png) |

#### Scene

Sizes differ by provider ceiling — label each with its true size.

| PixelLab (400×224, max) | OpenAI (640×360) | Meowa **(576×382 (3:2))** | FrameRonin(640×360) |
|-------------------------|------------------|-----------------------|---------------------|
|  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/pixellab_scene_400x224.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/display/openai_scene_640x360.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/meowa_scene_576x382.png) |  ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/frameronin_scene_640x360.png) |


---

### 4. Observations

* **Meowa** — Two generation modes that split along this paper's native-vs-downscale line.
  * **Template mode (模板生成)** sets a true pixel size — 16 / 24 / 32, a fine grid that includes the production 24 px — so it outputs *native* small pixels like PixelLab. The icon thumbnail is only a preview; the prompt drives the output. The tile prompt returned a **batch of 36 native 16×16 stone-floor tiles** in one job (appendix) — effectively a free tileset. Native size plus many variations at once is its real strength.
  * **Universal mode (万能生成)** takes a free prompt but exposes only an aspect ratio, not a pixel size, so it renders large and must be downscaled, like OpenAI. No 1:1 (awkward for square tiles) and no 16:9 (3:2 chosen as closest to 640×360). Better suited to scenes.
  * **Icon (template mode).** The healing-potion prompt returned 15 native 24×24 icons in one job (round, heart, star, test-tube, jar variants), each with a real transparent background and clean hard pixels — a ready icon set at the exact production size, no downscale. Icons behave exactly like tiles: native small size, batch output.
* **FrameRonin** — A bring-your-own-model client, not a turnkey generator.
  * It hosts no model; it is a front-end over an external API defaulting to `nano-banana` (Google's Gemini image model). Every generation needs an API key — a paid relay in practice — or Google access, making it the least self-contained of the four.
  * **Character (preset V2).** Returned a full animation sheet of a green-armored *soldier*, not the requested knight — the preset's own prompt overrode the description, so presets break the same-prompt control. Detailed at 1k, but downscaled to 32×32 it collapses into a muddy blob: the same native-vs-downscale failure as OpenAI, and a sharp contrast with Meowa's crisp native 32.
  * **Scene preset has no top-down** — only front / 45° / Terraria / arcade (side or isometric). The top-down scene was made via free-gen, bypassing the preset.
  * **Tile prompt misread** — free-gen read "stone floor tile" as a full grouted tiled floor (a grid), not a single seamless swatch; grout cannot repeat as a tile. The other three returned a single tileable motif from the same prompt. The raw model needs strong negative constraints (no grid lines / borders / seams) where PixelLab and Meowa give a usable single tile natively.
  * **Icon isn't pixel art, and the transparency is fake.** The same prompt returned a 1024×1024 smooth vector-style potion — anti-aliased and gradient-shaded, not a pixel grid — and its "transparent" background is a painted gray/white checkerboard baked into an RGB image (no alpha channel), so it must be keyed out before use. Downscaled to 24×24 it becomes an anti-aliased blob, the same collapse as the 32 px character.


---

### 5. Verdict

* **Meowa** — Worth adopting, especially for tiles, characters, and icons. Turnkey (no setup), it generates native small sizes across a fine grid — 16 / 24 / 32, including the production 24 px — and returns a whole batch of variations per job (36 tiles, 15 icons), making it the most productive of the new tools. Its universal mode covers scenes OpenAI-style; the only real limit is scene aspect ratio (no 16:9, 3:2 closest).

* **FrameRonin** — Its presets override the prompt (a soldier, not the requested knight) and offer no top-down scene view; its 1k → downscale output collapses at small sizes (the 32 px character became a muddy blob); and its icon came back as a smooth vector potion with a fake painted-checkerboard background, not usable pixels. Free-gen also misread the tile prompt as a grouted floor grid. A capable model at large sizes, but a poor fit for native small tiles, characters, and icons. Niche at best.

* **Overall** — For the sizes that matter here (16 / 24 / 32 px), the pixel-*native* tools (PixelLab, Meowa) beat the high-res-render-then-downscale tools (OpenAI, FrameRonin / nano-banana). This reaffirms Appendix A's native-vs-downscale thesis across two more providers.


---

### 6. Native sheets & evidence

Meowa's template mode returns a full sprite/icon sheet rather than a single asset. The whole sheet is shown here as direct evidence of Meowa's sprite/icon orientation (see 4).


#### 16x16 tile spritesheet

***Meowa:***

 ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/meowa_tile16_sheet.png)


#### 24x24 tile spritesheet

***Meowa:***

 ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/meowa_tile24_sheet.png)


#### 32x32 tile spritesheet

***Meowa:***

 ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/meowa_tile32_sheet.png)


#### 32x32 charactor

***Meowa:***

 ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/meowa_character_sheet.png)


***Frameronin:***

 ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/frameronin_character_sheet.png)


#### 24 x 24 icon

***Meowa:***

 ![](https://raw.githubusercontent.com/Steve5829/godot-vibe-plugin/v2/md/images/survey/meowa_icon_sheet.png)
