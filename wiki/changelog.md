---
type: Changelog
title: EmbVis Changelog
description: Notable changes to the EmbVis project, newest first.
tags: [changelog]
status: stable
generated: { by: pi/1.5.2, at: 2026-11-26T13:00:42Z }
sources:
  - id: kanban
    resource: KANBAN.md
    title: KANBAN.md (done cards with commit refs)
    last_modified: 2026-11-26
  - id: vocab
    resource: api_gemma_vocabulary.py
    title: api_gemma_vocabulary.py (vocab index builder)
    last_modified: 2026-11-25
  - id: nearest
    resource: api_gemma_nearest_n.py
    title: api_gemma_nearest_n.py (nearest-word annotator)
    last_modified: 2026-11-25
usage_window: { from: 2026-11-24, to: 2026-11-26 }
---

# Changelog

Notable changes only. For the full commit history, see `git log`; for task
context, `KANBAN.md`.

## 2026-11-26

- **Console submit no longer drops the input focus**: Godot 4.7 `LineEdit`
  ends editing (releases focus) when text is submitted by default; combined
  with the console's input swallowing, one executed command left the input
  line unreachable until the console was closed and reopened. The console
  now sets `keep_editing_on_text_submit` and re-grabs focus after every
  command; `test_dev_console.gd` gained a frame-driven focus check
  (`7f422c6`).
- **Console history Down crash fixed**: Down at the draft position (right
  after a submit, or after wrapping past the newest entry) read past the
  history array end; it is a no-op now (`86d6eb2`).
- **Console was never actually wired in the scene**: the hand-written
  DevConsole node in `main.tscn` lacked `node_paths=PackedStringArray(...)`,
  so all four node exports (environment, camera, spheres, player) were null
  at runtime — settings never reached the scene, and movement/mouse view
  stayed live while the console was open. Wired + scene-wiring regression
  test (`4c036b7`).
- **Godot project restructured into feature directories** (card [29]): flat
  `godot/` layout moved into `app/`, `stars/`, `dims/`, `camera/`, `intro/`
  (mother scene merged with its child scenes), and `tests/`; `resources/`
  and `data/` unchanged; unused `scripts/view_settings.gd` scaffold deleted.
  All `res://` references and the `project.godot` main scene updated; `.uid`
  companions moved with their scripts (uids stable). No behavior change —
  headless tests now run as `godot --headless -s tests/test_<unit>.gd`
  (`3d7e52c`).

- **Intro EmbStar reuse + camera framing** (card [28], PR #22 follow-ups):
  intro stars reuse `emb_star.tscn` (the app's basic visualization unit)
  instead of hand-rolled meshes — EmbStar's fixed-size `Label3D` fixes the
  ~3 px tall intro labels; the camera glide now looks at the centroid of
  the star positions (auto-derived, geometry defined once in
  `stars_scene.gd`) so the final ~20% no longer faces away from the
  cluster; the identical tween-kill `skip()` is hoisted into the
  `IntroScene` base (`35481ad`, `3bb7f75`, `c118a54`).

## 2026-11-25

- **Dev console for star/light tuning**: in-game Quake-style console
  (toggle `^` / `toggle_console` action) that live-tunes star material
  emission, per-star `OmniLight3D`, WorldEnvironment glow/fog/background,
  camera near/far/fov, and the Forward+ cluster cap — rebuild-proof
  (re-applies after every star rebuild), values exportable as JSON for
  baking into the scenes (`24ec400` model, `af3acdb` console + wiring,
  `738736b` star `cast_shadow` off). `StarSettings` pure model +
  `DevConsole` view/applier keep the model/input/view split; headless
  tests `test_star_settings.gd` / `test_dev_console.gd`. New concept:
  [Dev Console](/godot/dev-console.md).
- **Intro fixes** (card [28]): star line mesh joins stars in order (vertex
  pairs, not one-vertex-per-star), failed scene switch re-arms the intro
  (Esc retry instead of a dead end), a deferred `_play` queued before
  `skip_all` no longer starts a child under the fade, and `test_intro.gd`
  now smoke-runs the real Title/Stars/Camera scenes under the mother
  (`4df5a53`, `53910ff`, `dcea41f`, `dfc4928`).
- **Intro mother scene** (card [28]): `intro.tscn` replaces `main.tscn` as the
  app's main scene — plays handcrafted `IntroScene` children (title/subtitle
  fades, labelled stars, camera glide) then error-checks a fade-out switch
  back to `main.tscn`; new `skip_step` (Space) / `skip_all` (Esc) actions and
  headless test `test_intro.gd`. Documented as a new concept:
  [intro-scene](/godot/intro-scene.md).
- **Nearest-words stage** (`281c586`): `api_gemma_vocabulary.py` builds a
  10k-word embedding index in `out/vocab_10k/` (resumable shards, unit-norm
  check); `api_gemma_nearest_n.py` annotates poem JSONs with the top-`n`
  closest vocab words per word/line/verse/poem (`--save` writes
  `<stem>_neighbors.json`). Both documented as a new concept:
  [nearest-words](/pipeline/nearest-words.md).

## 2026-11-24

- **InputHandler extracted from `main.gd`** (card [20], `ea7c179`): raw input
  → semantic signals; dispatch hardened (user input terminates dispatch,
  typed axis dispatch), `Shift+R/F/G/H` reverse actions fixed via exact-match
  dispatch (`1e9dc47`), headless dispatch tests added (`7eef1be`), dim
  handshake assert in `main.gd` (`c8242df`).
- DimMap `get_dim` warns once on unknown axis (`3f7787d`, card [21]).
- **DimsHud extracted from `main.gd`** (card [22], `d639f74`/`480225b`):
  `godot/dims_hud.gd`, a bound observer of `DimMap` (`bind()` tracks
  `changed`); layout in `main.tscn`; headless test `test_dims_hud.gd` —
  completes the model/input/view split. Startup line set `[0..7]` confirmed
  intentional (card [19]).
- `GLOSSARY.md` added (LAPMAN — the reporting-budget term).

## 2026-11-23

- **Manual dimension switching** (card [18]): `DimMap` pure X/Y/Z mapping
  state (`5e827e4`), star projection decoupled from hardcoded dims 0/1/2
  (`79ec0a2`), `R`/`Shift+R` trio jump + `F`/`G`/`H` per-axis stepping and an
  always-visible dims HUD (`77e6e8b`); headless DimMap test spec (`e8b1c31`).
- DimMap emits `changed` only on real mapping change (`a5fe7bf`); HUD
  anchored top-left, resize-safe (`5b84450`); embedding/metadata dim-mismatch
  warning (`9af55b3`); `show_*` flag injection fixed (`aef8084`).

## 2026-11-20

- Verse/line/poem embedding stars shown alongside word stars (`8f32a42`);
  camera orbit automation (`53c6610`); input-driven line advance (`2e85089`).

## 2026-11-19

- **Typed data layer** (card [11], `4afc166`/`1a7c04a`): `WordEmb`/`LineEmb`/`VerseEmb`/`PoemEmb` + `PoemEmbeddings.load/save`; scaffold classes erased (card [14]).
- **Single-file JSON is the standard format** (card [10], `0b13de8`); JSONL deprecated behind `--jsonl`.
- **Godot schema = Poem-Embeddings JSON** (card [3], `1bf149f`): `spheres.gd` off the legacy `embedding_dict`; godot data regenerated as d32.
- 10 new poems (corpus now 11) + `dimension_reduction.py` step registry
  center/abtt/pca (`6beb2b5`, `5e5cf8f`, card [16]).
- Author/title metadata from per-poem YAML frontmatter (card [4], `6b7af2c`);
  `Metadata.from_dict` title bug fixed (card [15], `486620f`).
- Legacy consumers severed and removed: `dim_hunt_app.py`/`data.py` demo
  (card [12]), `LinewiseEmbeddingPerWord` + `helpers.py` (card [13]).

## 2026-11-17

- Added `api_gemma.py` — batch-embed words from .md poems via ScaDS AI API.
- Added tests (`test_api_gemma.py`).

## 2026-11-16

- Added `dim_hunt_app.py` / `dim_hunt_data.py` — interactive Dash app for embedding dimension exploration.
- Added `pca.py` — PCA on word embeddings.
- Added `binder_mapping.py` — mapping embeddings to neuroscientific binder features.

## Earlier

- Initial scaffolding: `gemma.py`, `data.py`, `helpers.py`, `auth.py`, Godot project.
  (`gemma.py`, `helpers.py`, `binder_mapping.py`, `dim_hunt_data.py` have since been removed; see [Legacy](/pipeline/legacy-scripts.md) and the 2026-11-19 entry.)
