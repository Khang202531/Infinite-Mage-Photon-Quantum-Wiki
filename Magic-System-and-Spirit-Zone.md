🌐 **English** | [한국어 (Korean)](ko/Magic-System-and-Spirit-Zone.md) | [日本語 (Japanese)](ja/Magic-System-and-Spirit-Zone.md)

# Magic System, Spirit Zones & Interference

[← Back to Home](Home.md)

---

## 1. Two Pillars: Omniscience & Omnipotence

### Omniscience (Blueprints)
* **Experiential or Theoretical Unlock**: Except for air (`air_cutter`), spells must be unlocked via direct experience or **Research Desk** study.
* **Secondary Physical Effect Separation**: Toggle each blueprint's secondary physical effects (e.g., detonation terrain griefing, plasma ignition) ON/OFF from the Grimoire.
* **Mastery (0–100%) & Calculation Complexity (`calcComplexity`)**: Each spell's complexity affects cast time; higher Mastery and Extra Sense stages reduce calculation overhead.

### Omnipotence (Manifestation & Magicle)
* Energy unit is **Magicle**. Promoting from Grade 10 → Grade 1 expands maximum Magicle (`1000 + (10 - Grade) × 350`).

---

## 2. Four Cardinal Spirit Zones & Two Derived Shapes

* Server performs broad-phase AABB → narrow-phase geometric checks (`ZoneGeometry`) with `level.clip` line-of-sight blocking on all shapes except `TENTACLE_LINK`.
* **Dynamic Diameter & Density Tuning**: Max diameter scales with Grade, Extra Senses, and Unlocker; adjust live using `Ctrl+Scroll` (diameter) and `Ctrl+Shift+Scroll` (density).
* **Fabulous! / Iris Compatible Rendering**: Separate `TRANSLUCENT_VOID` → `ADDITIVE_GLOW` → `RenderType.lines()` passes with frustum culling and distance LOD; remote players' zones and cast convergence sync via `SyncPublicMageVisualPayload`.

| Shape | Category | Geometry | Gameplay Effects & Tradeoffs |
| :--- | :--- | :--- | :--- |
| **`DEFENSE_CUBE`** | Cardinal | Cube | Reduces incoming damage to **`1 / (1 + 1.50)` = 60% reduction** (40% taken) and reflects **enemy projectiles only**. |
| **`ATTACK_RADIAL`** | Cardinal | Spiked sphere | Omnidirectional multi-lock (up to 6 targets). Power **`+15%`**. |
| **`TARGET_CROSS`** | Cardinal | 3-axis sight cross | Precision single-target lock. Power **`+35%`**, cast time **`1.25×`**. |
| **`DETACHED_SPHERE`** | Cardinal | Detached sphere | Power **`+10%`**. Slide 4–48m with `Shift+Scroll`; radius decays with distance. |
| **`SNIPER_LINE`** | Derived | Ultra-long ray | Unified range (default max `256m` / config max `500m`), scope zoom, power **`+55%`**. Damage taken **`1.50×`**. |
| **`TENTACLE_LINK`** | Derived | Dynamic link line | Bypasses walls, power **`+20%`**. Cast time **`1.60×`**, damage taken **`1.25×`**. |

---

## 3. Slot System (`1+1`) & Practical Casting Discipline

| Technique | Mechanism / Trigger | Effect |
| :--- | :--- | :--- |
| **`1+1` Slots** | 1 Active + 1 Passive (**8** passive-compatible spells) | Maintained via `PhotonQuantumBus` with unified restrictor/config/cost checks. |
| **Distinct-Element Fusion** | Primary + 2nd / 3rd slots | **Distinct elements only**. Cost is **`primary + 0.5×f2 + 0.5×f3`**; respects side-effect toggles and wall LOS. |
| **Force** | Follow-up cast within **`Math.max(20, minCd + 12)` ticks** | `FusionAndForceResolver` grants **15 distinct combo effects** and superimposition power bonus. |
| **Time-Division** | Equip Secondary slot in Grimoire | Dual casting (`Reset` also clears `timeDivisionEnabled = false` so no hidden tax persists). |
| **Parallel Overcast** | **`Shift + V`** (or `PARALLEL_BURST`) | **Requires Grade ≤5 or Sense ≥6 · CD 160 ticks (8s)**. Fires active + secondary spell (3 ticks later). |
| **Trigger** | `ataraxia_trigger` | **Ataraxia Amplification Halo**: Autonomously amplifies the next eligible cast by **`×1.65`**. |
| **Sequence** | Consecutive Perfect Self-Erasures | **Max 6 stacks** (resets after 10s idle; `+4%` power per stack). |

---

## 4. Interference, Magic Circles, Restrictors & Assimilation

### Anti-Magic (`N`)
* Public visual sync (`SyncPublicMageVisualPayload`) lets you visually read enemy players' casts and interrupt them with **`N`** in **multiplayer PvP**.

### Magic Circles (`MagicCircleBlock` / `MagicCircleInscriber`)
* Inscribe `AMPLIFY`, `BARRIER`, `SEAL`, or `FLAME_RUNE`. `Shift+Right-Click` cycles concepts; **right-clicking an allied circle amplifies it**.
* `AMPLIFY` boosts allied spell power; unowned natural circles treat players/allies as friendly for `AMPLIFY`/`BARRIER` and target hostile mobs only for `FLAME_RUNE`/`SEAL`.
* **Strict 2-Path Removal Rule (Canon)**:
  1. Conceptual erasure via **`clear_magic` or Schema `CLEAR`**.
  2. **Physical destruction to 0 integrity** (no other effect — not even Time Prison Hour 12 — can erase an inscribed circle).

### Magic Restrictors (`MagicRestrictorBlock`)
* Blocks Zone activation, spell casting, and assimilation buffs within **24 blocks** (only Unlockers and the 0.666s Time Prison pierce it).

### Magic Assimilation
* `LIGHTNING` / `FIRE` / `LIGHT` / `NONE`. Speed modifiers are cleanly stripped when Modern Magic is disabled or inside a Restrictor field.
