# CLAUDE.md — Technical Engineer Guide for SHAALA (شعلة)

**SHAALA (شعلة)** is an original 2D painterly action-exploration metroidvania in **Godot 4.3** (strictly typed GDScript), set in ruined Riyadh, Saudi Arabia (2054 / 2034).

Claude is the **Technical Engineer**; Gemini is the **Visual Design Lead and Instruction Writer**.

---

## 1. Two-Agent Role Split & Boundaries

| Responsibility | Visual Lead (Gemini) | Technical Engineer (Claude Opus) |
| :--- | :---: | :---: |
| Hand-drawn PNG-32 spritesheets, parallax plates, UI ornaments, OFL Arabic fonts under `assets/final/` | **Owns** | Integrates & configures `.import` presets |
| Art direction, `ShaalaPalette` colors, Najdi motifs, `docs/ART_SPEC.md` | **Owns** | Preserves faithfully during integration |
| Writing new visual Drop briefs & artistic notes in `docs/VISUAL_HANDOFF.md` | **Owns** | Executes checklist & marks Drop `VERIFIED` |
| Godot 4.3 `.tscn` scenes, `scripts/**/*.gd`, `data/*.json`, `project.godot` | Does not edit directly | **Owns** |
| `canvas_item` shaders (`assets/placeholder/shaders/*.gdshader`), rendering, performance | Specifies uniform intent | **Owns** implementation & 60 FPS optimization |
| Arabic-first RTL/BiDi UI (`scenes/ui/`, `scripts/ui/`, `localization/strings.csv`) | Supplies ornaments/fonts | **Owns** wiring, RTL layout & zero-hardcoded-string enforcement |
| Automated QA (`tools/verify_m1.py --strict`) & Godot 4.3 headless verification | Reviews visual output | **Owns** running & keeping at 0 defects |

Gemini's Drop briefs decide the art. Technical claims in them (paths, sizes, node names) are things to check against the repo; if one is wrong, say so instead of following it.

### Integration rule
When integrating final art into any `.tscn` scene, perform a **1:1 non-destructive visual swap**:
- Replace or hide only placeholder `Polygon2D` visual children inside the visual container (`PlayerVisual`, `VisualRoot`, `SteleVisual`, `CamelVisual`, `PageVisual`, `ParallaxLayer`).
- Do not alter root node types, collision shapes, physics layers/masks, `Spawns/` `Marker2D` coordinates, `TransitionGate` targets, boss arena bounds (`arena_left_x=180`, `arena_right_x=1860`), or ability-gate spacing (`400 px` Dash chasm in `desert_camp_02`, `220×520 px` Wall-Cling chimney in `empty_highway_02`).

---

## 2. Godot 4.3 Architecture & Contracts

### 2.1 Engine baseline (`project.godot`)
- Pixel snapping stays **off** (`snap_2d_transforms_to_pixel`, `snap_2d_vertices_to_pixel`): smooth hand-painted brushstrokes and slow parallax need it.
- Arabic is the fallback locale (`"ar"`), English second.

### 2.2 Autoloads
Keep the load order: `EventBus`, `GameState`, `SettingsManager`, `SaveManager`, `AudioManager` (`verify_m1.py` checks it).
- Systems talk through `EventBus` signals; `GameState` is the single source of truth for run state.
- `SettingsManager.load_runtime_translations()` parses `localization/strings.csv` into `TranslationServer` at startup.
- Saves are atomic JSON at `user://saves/slot_0.json` (`schema_version = 1`).
- `AudioManager` plays procedural placeholders until the studio stems arrive.

### 2.3 Canonical 2D Physics Layers (1-Indexed)
| Layer | Bitmask | Name | Usage Contract |
| :-: | :-: | :--- | :--- |
| 1 | `1` | `world` | Solid static terrain (`StaticBody2D`, mask `0`) |
| 2 | `2` | `one_way` | One-way platforms/balconies (`one_way_collision = true`) |
| 3 | `4` | `player` | Player `CharacterBody2D` (`mask=3`, group `"player"`) & Player `Hurtbox` (`layer=4, mask=0, monitorable=true, monitoring=false`) |
| 4 | `8` | `enemy` | Enemy/Boss `CharacterBody2D` (`mask=3`, group `"enemies"`/`"bosses"`) & Enemy `Hurtbox` (`layer=8, mask=0, monitorable=true, monitoring=false`) |
| 5 | `16` | `player_hitbox` | `FlameDagger` (`mask=8`), `FlameProjectile` (`mask=9` = world+enemy); `monitoring=true, monitorable=false` |
| 6 | `32` | `enemy_hitbox` | Enemy/Boss `Hitbox` (`mask=4` detects Player `Hurtbox`); sets `DamageInfo.source_node = self` & `parryable = true` |
| 7 | `64` | `interactable` | Shrines, Orbs, Pages, NPCs, `TransitionGate`, `ShortcutGate`, `TutorialSign` (`mask=4`) |
| 8 | `128` | `hazard` | Environmental hazards (detected by Player `HazardSensor` `layer=0, mask=128`) |

### 2.4 Player and combat contracts
- **Movement constants** live in `scripts/player/player.gd` and are documented in `docs/GDD.md` §2.1. Change both together; the room gaps are built around them.
- **Combat & Parry:** `DamageInfo` (`amount`, `source_position`, `knockback`, `parryable`, `damage_type`, `source_node`); every enemy & boss implements `on_parried() -> void` (`1.2 s` enemy / `1.4 s` boss stagger, `1.35×` damage taken).
- **UI & RoomManager Wiring:** `RoomManager` calls `UIRoot.show_gameplay_hud()` / `show_title_screen()`, calls `player.set_controls_enabled(bool)` and `player.respawn()`, and defers `pause` / `toggle_map` input handling to `UIRoot._unhandled_input` whenever `_ui_root != null`.

---

## 3. Godot 4.3 pitfalls already hit in M1

1. **No Typed Array or `Packed*Array` Constants:**  
   Godot 4.3 rejects `const X: Array[String] = [...]`, `const X: Array[Dictionary] = [...]`, and `const X := PackedStringArray([...])` as non-constant expressions.  
   - **Correct pattern:** `const X: Array = [...]` and construct `PackedStringArray(X)` at runtime inside `_ready()` or helper methods.
2. **GDScript Inner Class Colon Syntax:**  
   Always write `class MyInner extends Area2D:` (with a trailing `:`) and indent its full body.
3. **Inline `@export` Setter Recursion:**  
   Calling a helper `set_active(value)` from `@export var active: bool: set(v): set_active(v)` where `set_active` assigns `active = value` causes infinite stack overflow in Godot 4 GDScript.  
   - **Correct pattern:** Mutate `active = value` directly inside `set(value):`, and make `set_active(value)` simply assign `active = value`.
4. **Deferred Physics `monitoring` / `monitorable` Toggles:**  
   Toggling `Area2D.monitoring` synchronously inside `area_entered` / `body_entered` triggers `"Can't change this state while flushing queries"`.  
   - **Correct pattern:** Call `set_deferred("monitoring", active)` when `is_inside_tree()`.
5. **RFC-4180 Double-Quotes in `localization/strings.csv`:**  
   Godot's CSV translation importer does **NOT** recognize backslash-escaped quotes (`\"`). Using `\"` splits columns and raises `'KEY' has N locale(s)` import errors.  
   - **Correct pattern:** Wrap fields containing commas or quotes in `"..."` and escape literal inner quotes by doubling them (`""`).
6. **No `structured_text_bidi_override` on `Button` / `CheckButton`:**  
   In Godot 4.3, `structured_text_bidi_override` exists on `Label`, `RichTextLabel`, `LineEdit`, and `TextEdit`, **not** on `Button` or `CheckButton`. Always guard with type checks or `"structured_text_bidi_override" in node`.
7. **Simple, Non-Degenerate `Polygon2D` / `draw_polygon` Geometry:**  
   Self-intersecting polygons, `< 3` vertices, duplicate consecutive vertices, or collinear zero-area polygons trigger `ERROR: Invalid polygon data, triangulation failed` at runtime. Keep every procedural or scene polygon strictly simple (non-crossing perimeter, `>= 3` distinct vertices, positive area).
8. **Single Input Owner for `pause` & `toggle_map`:**  
   `UIRoot._unhandled_input` exclusively owns `pause` and `toggle_map` so neither triggers mid-vignette, mid-dialogue, or during live key rebinding. Do not duplicate those checks in `RoomManager` or `Player`.
9. **Headless-Safe Audio & Guarded Optional Shaders:**  
   Guard `AudioStreamGenerator` when `DisplayServer.get_name() == "headless"` or `mix_rate <= 0.0`, and check `ResourceLoader.exists(shader_path)` before assigning optional shaders via code.
10. **Static typing:** type every function parameter and return value; `verify_m1.py --strict` fails on an untyped function.

---

## 4. Arabic-First Localization, RTL & Content Policy

- **Zero Hardcoded User-Facing Text:** Every label, button, prompt, tutorial, dialogue, vignette, notebook page, boss name, and area banner resolves from `localization/strings.csv` via `tr("KEY")`. Never bake Arabic or English lettering into PNG UI textures.
- **Arabic First (Modern Standard Arabic / الفصحى):** Default locale is `"ar"`, fallback `"ar"`, live toggle to `"en"`. Both `ar` (containing real Arabic Unicode `U+0600..U+06FF`) and `en` columns must be non-empty for every key.
- **RTL & BiDi Discipline:** All UI roots pass through `ArabicFontSetup` (`scripts/ui/arabic_font_setup.gd`):
  - Auto-loads any OFL `.ttf`/`.otf` dropped into `res://assets/final/fonts/` before falling back to HarfBuzz-shaped `SystemFont`.
  - Switches `Control.LAYOUT_DIRECTION_RTL` (`ar`) ↔ `Control.LAYOUT_DIRECTION_LTR` (`en`) dynamically on `EventBus.locale_changed`.
  - Wraps mixed Arabic + numerals/keycaps (`5/5`, `[Space]`) with Unicode directional isolates (`\u2066`..`\u2069`).
- **Tone & Cultural Guardrails:** Keep grief silent and dignified (zero gore/graphic death depictions), treat Saudi/Najdi motifs, faith, and Jinn respectfully, keep the Beam Cult strictly fictional, never use copyrighted song lyrics, and preserve the 3 intentional unanswered mysteries (the children & uncle, the throne, the man with the coffee cup).

---

## 5. How to Process Visual Drops (`docs/VISUAL_HANDOFF.md`)

Whenever Gemini logs a new Drop marked `READY_FOR_TECH` in `docs/VISUAL_HANDOFF.md`:

1. **Inspect the Drop:** Read the Drop's asset paths, canvas sizes, frame counts, pivots, and shader uniforms in `docs/VISUAL_HANDOFF.md`, cross-checking `docs/ART_SPEC.md`.
2. **Verify Assets on Disk:** Confirm every PNG-32 or `.ttf`/`.otf` file exists at its exact `assets/final/...` path with zero uppercase/spaces and valid dimensions.
3. **Configure Godot Import Presets:** For final PNGs, ensure `VRAM Compressed` (or `Lossless` for crisp UI/vignettes), `Mipmaps = true`, `Fix Alpha Border = true`, and `Linear Mipmap` filtering (`snap_2d_transforms_to_pixel = false`).
4. **Perform 1:1 Scene Integration:**
   - Mount `Sprite2D` or `AnimatedSprite2D` (`SpriteFrames`) inside the target scene's visual container node.
   - Align `offset` to the manifest pivot so grounded feet sit flush on `y = 0` without shifting collision shapes.
   - Set `use_parent_material = true` (or bind the specified shader: `painterly_silhouette.gdshader`, `orb_glow.gdshader`, `painterly_canvas.gdshader`, `sand_wind.gdshader`) and verify combat hit-flash (`flash_amount`) and `SettingsManager.reduce_flash` still function.
   - Hide or remove **only** the superseded placeholder `Polygon2D` children.
5. **Preserve Time Shift & Animation Hooks:** For M2+ Time Shift plates (`*_2034.png` / `*_2054.png`), wire them inside `Era2034` / `Era2054` containers controlled by `RoomBase.apply_era(era)`.
6. **Verify & Sign Off:** Run Section 6 verification completely, check off every item in the Drop's Integration Checklist, update its status to `VERIFIED`, and add concise tech notes (import preset, frame tweaks, FPS measurements) in `docs/VISUAL_HANDOFF.md`.

---

## 6. Verification

While working, run command 1 after a meaningful change. Before a commit or push, run all three once; they must pass with zero errors:

```bash
# 1. Automated static, contract, localization, RTL/BiDi & ballistic-geometry harness:
python3 tools/verify_m1.py --strict

# 2. Real Godot 4.3 headless resource import & GDScript compilation check:
godot --headless --path . --import --quit

# 3. Real Godot 4.3 headless boot check (verifies autoloads, UI, CSV, & zero runtime errors):
godot --headless --path . --quit-after 3
```

*(On macOS if Godot 4.3 is extracted outside `PATH`, invoke `/Applications/Godot.app/Contents/MacOS/Godot` or your local Godot 4.3 binary path with the same flags.)*

If you add new scripts, scenes, localization keys, or rooms, update `tools/verify_m1.py` and `docs/QA_NOTES.md` / `CHANGELOG.md` as appropriate so the verification suite stays authoritative from M1 through M5.

If Godot isn't installed where you're running, say that commands 2 and 3 were not run.

Do what was asked. If you notice other work worth doing, list it at the end and leave it alone. For a bug that's hard to reproduce, or a risky change (save format, physics layers, autoloads), check as much as you need to.
