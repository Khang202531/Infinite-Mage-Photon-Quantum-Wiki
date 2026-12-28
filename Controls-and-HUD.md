🌐 **English** | [한국어 (Korean)](ko/Controls-and-HUD.md) | [日本語 (Japanese)](ja/Controls-and-HUD.md)

# Controls, HUD & Grimoire GUI

[← Back to Home](Home.md)

All keybinds use `KeyConflictContext.IN_GAME` to avoid conflicts inside large modpacks.

---

## 1. Default Keybinds

| Action | Default Key | Behavior & Notes |
| :--- | :--- | :--- |
| **Toggle Spirit Zone** | `Z` | Open or close your Spirit Zone. |
| **Cycle Zone Shape** | `Shift+Z` (or optional `CYCLE_SHAPE`) | Cycle through all 6 cardinal + derived Zone shapes. |
| **Spell & Shape Radial Wheel** | `X` (hold) | **Inner ring**: 6 Zone shapes / **Outer ring**: up to 6 favorited spells (or first unlocked). Selection index resets on open and avoids cursor re-lock in GUIs. |
| **Self-Erasure / Cast** | `V` (tap / hold) | Low/mid direct-damage spells allow `0.55×` quick-cast. CC / mobility / support / Tier 5+ fizzle below 50%. Release in the golden window for Perfect Self-Erasure. |
| **Parallel Overcast** | `Shift + V` (or optional `PARALLEL_BURST`) | Requires Grade ≤5 or Sense ≥6. Fires up to 2 spells + active Halo **OR** Incarnation (no Irregular Formula, CD **160 ticks / 8s**). |
| **Anti-Magic / Schema Clear** | `N` | Casts **Anti-Magic** at a visible casting player (PvP visual sync) or enemy mage. If no target is found, executes Schema Clear/Eye → `clear_magic`. |
| **Toggle Overdrive** | `K` | Mage mode toggles Zone + unlocked transcend states; Schema mode toggles External Gravity + unlocked transcend states (strictly mutually exclusive). |
| **Ultimate / Ultimate Wheel** | `G` (tap / hold) | Tap fires selected Ultimate (`AUTO` respects CDs). **Hold ≥9 ticks** opens the **8-sector Ultimate Wheel** (Time Prison, Halo, Valhalla, Dominion of Origin, Earthbound Spirit, Vanishing, Irregular, Inversion). |
| **Grimoire & System Console** | `O` | Opens the responsive **4-tab Grimoire GUI** (`320×180` GUI Scale 4 ready). |
| **Adjust Zone Diameter** | `Ctrl + Scroll` | Expand or shrink active Spirit Zone diameter (cap scales with Grade, Senses, Unlocker). |
| **Adjust Zone Density** | `Ctrl + Shift + Scroll` | Trade off power multiplier vs magicle efficiency. |
| **Move Detached Sphere** | `Shift + Scroll` | Slide `DETACHED_SPHERE` projection distance between 4m and 48m. |

> **Sniper Auto-Zoom**: `SNIPER_LINE` zooms FOV to `0.45×` (toggleable via `enableSniperZoom`).

---

## 2. Self-Erasure (Quick-Cast Gate & Perfect Window)

1. Holding `V` draws an ultra-thin gauge under the crosshair with space distortion and inward-converging quantum shards (**Self-Erasure** — non-magic-circle VFX).
2. **Early release below 50%**:
   * **Low/mid direct-damage spells**: Fire as a **`0.55×`** quick-cast.
   * **CC, mobility, support & Tier 5+ spells**: Require ≥50% charge (otherwise fizzle).
3. Releasing between required cast completion and **`+12 ticks` (0.6s)** triggers **Perfect Self-Erasure**:
   * Magicle cost **`-15%`** / Power **`+18%`** / **Sequence (max 6 stacks, 10s decay)** `+1`.
   * Reaching 15 total successes awakens **Extra Sense Stage 6: Expanded Time**.

---

## 3. HUD & Photosensitivity Accessibility

* **Smooth Gauge & Persistent Passive Slot**: Interpolated Magicle bar with trailing consumption indicator; passive slot remains visible even when a secondary spell is equipped.
* **2-Row Priority Tactical Layout**: Row 1 displays urgent timers (Valhalla debt / Inversion / Slow / Force window / Exam); Row 2 displays mode & state badges (`[SCHEMA]×mult` / Halo / Incarnation / Assimilation % / Ultimate). During the 0.666s Time Prison, a 12-hour crimson/gold clockwork ring frames the center screen.
* **Scroll C2S Debounce**: `Ctrl+Scroll` and `Shift+Scroll` coalesce inputs over 3-tick windows to prevent rate-limit stalls.
* **Visual & Accessibility Options (`config/infinitemage-client.toml`)**:
  * `enableScreenFlash = false`: Disables flashing rims and ±12% FOV punches while keeping static indicators.
  * `vfxIntensity`: **`0.0–2.0`** (`0.0` stops all additive 3D VFX while keeping textured 3D entity models visible).
  * `enableTranslucentZoneFaces = false`: Disables translucent Zone faces only, keeping wireframe line fallbacks.
  * `enableAdaptiveVfxBudget` / `adaptiveTargetFps` / `enableVfxBloomHalo`: Toggle the 60Hz VSync-safe adaptive VFX governor and core bloom halo.

---

## 4. Grimoire & System Console (4-Tab GUI)

Open with `O` or by right-clicking the **Grimoire** item. Responsive across resolutions down to `1280×720` GUI Scale 4 (`320×180`).

1. **Tab 1 — Magic & Loadout**: School filters, active / passive / secondary / fusion / favorite pin slots, secondary-effect toggles, Time-Division reset pairing, and Auto-Build Loadout.
2. **Tab 2 — Schema & Guild**: Schema slots 1–6 (unlocked by Swordsman Grade; editable near Desk/Altar), External Gravity & Inversion controls, Mage/Swordsman Grades, and Certification Exam trigger (within 8m of Trial Altar).
3. **Tab 3 — Transcend & Higher**: Individual & combined toggles for Immortal Function, Judicial Halo (8 concepts), **4 Incarnation Arts** (`DOMINION_OF_ORIGIN`, `EARTHBOUND_SPIRIT`, `VANISHING`, `ANGEL_PUNISHMENT`), Irregular Formula, and **all 12 Time Prison Clockwork Codes (`1–12`)**.
4. **Tab 4 — Controls & Guide**: Scrollable reference covering keybinds, the 4th Heaven Fairy entity, White Elixir trauma therapy (Shift-use within 6m of Desk/Altar), all 20 named character summoning catalysts, and the 25% Archmage XP discount.
