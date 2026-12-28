🌐 **English** | [한국어 (Korean)](ko/Schema-Guild-and-Dimensions.md) | [日本語 (Japanese)](ja/Schema-Guild-and-Dimensions.md)

# Schema, Guild Ranking, 5 Dimensions & Items

[← Back to Home](Home.md)

---

## 1. Schema (6-Stage Martial Body Diagram)

* **Mutual Exclusion with Spirit Zone**: `schemaActive` and `zoneActive` **cannot be active simultaneously**. Enabling one automatically closes the other.
* **Base 100% Decay & Mastery Promotion**: Layer 1 (slot 0) runs at **100%**, decaying by `0.5^layer` (`50% → 25% → 12.5%…`). Using a node 50 times marks it **Mastered**, promoting it by `+1` layer.
* **Folding**: Compress layers up to **7 folds (`128×`)** depending on grade and Extra Senses.
* Slots 1–6 unlock strictly by **Swordsman Grade** (`10→1, 8→2, 6→3, 4→4, 2→5, 1→6`; pure mages get 1 slot).
* No duplicate nodes. Slot edits and auto-equip require standing near a **Research Desk or Trial Altar** (`StationRegistry`).
* **`EXTERNAL_GRAVITY`**: Requires equipped slot + continuous hunger drain; grants wall-climbing and ceiling walking.
* **`INVERSION`**: Temporarily promotes the top layer to 100% Base (20s CD + heavy recoil).
* **`CLEAR`**: Trigger via `N` to cleanse mental debuffs, erase Magic Circles, dismiss Underworld Overlays, and **stun Underworld Commander / Abyss Sentinel for 60 ticks**.
* Additional nodes: `MITOCHONDRIA` (explosive burst) and `EQUALIZING` (concealment / bypass synesthetic scans).

| Node ID | Name | Effect |
| :--- | :--- | :--- |
| `STRENGTH` | Strength | Scales melee damage by layer weight |
| `REGENERATION` | Regeneration | Periodic health restoration |
| `COMPOUND_EYE` | Compound Eye | Chance to evade incoming projectiles |
| `EXTERNAL_GRAVITY` | External Gravity | Reduced gravity, fall-damage immunity, wall/ceiling walking |
| `INVERSION` | Inversion | Temporarily flips top layer to Base (high recoil) |
| `CLEAR` | Clear | Erases mental magic, Underworld overlays, and Magic Circles |
| `PRESSING` | Pressing | Delays nearby mages' casts and resets Sequence |
| `EYE` | Eye | Paralysis (slow/blindness) + interrupts casting |

---

## 2. Guild Ranking (Golf-Score: Grade 10 → Grade 1)

Lower number = higher rank. Mage Grade (max Magicle & Zone diameter cap) and Swordsman Grade (Schema slot count) track separately.

| Grade | Guild Points | Title & Perks |
| :---: | :---: | :--- |
| **10 – 4** | 0 – 900 | Regular Mage / Swordsman |
| **3 (Exam)** | 1,300 | **Archmage**: License (**25% Research Desk discount** + authority aura), Law rewriting |
| **2** | 1,800 | Archmage |
| **1** | 2,500 | Grand Archmage (required for Extra Sense Stage 11) |

* **3-Stage Certification Exam**: Start from Grimoire Tab 2 (or Alpheas). Requires **within 8m of Trial Altar**, **≥60% of next rank's points**, and **60s CD**. Uses **`EnemyMageEntity` examiner waves** (control, survival, duel).

---

## 3. Five Custom Dimensions (Terrain, Features & Return Memory)

Traveling out of the Overworld automatically saves **per-player return coordinates** (`infinitemage_return_pos`, preserved across death and End return). Inside any custom dimension, **sneak (`Shift`) on Crying Obsidian placed over Glowstone** to return safely.

| Dimension ID | Name | Feature / Terrain | Sanctuary, Boss & Key Rewards |
| :--- | :--- | :--- | :--- |
| `infinitemage:dreamo` | **Dreamo** | `dreamo_crystal` (calcite, amethyst, cherry islands) | Adrias Miro, **Armand (`dreamo_object`)**, Rogue Mages |
| `infinitemage:under_coder` | **Under Coder** | `under_coder_monolith` (end stone & obsidian pillars) | Victor Arcane, `SEAL` circle, `PHOTON_AMPLIFY`, Archmage guards |
| `infinitemage:the_abyss` | **The Abyss** | `abyss_sculk_spire` (deepslate & sculk spires) | `MELKIDU_NULLIFY`, **Abyss Sentinel (`abyss_sentinel`)** → **Abyss Core (`abyss_core`)** |
| `infinitemage:heaven` | **Heaven** | `heaven_celestial_arch` (quartz/gold arch + Spirit Spots) | Ikael & Ikasa, 4th Heaven Fairy, **Archangel (`archangel`)** |
| `infinitemage:hell` | **Hell** | `hell_crimson_obelisk` (blackstone/red nether obelisks, lava seas) | `LAW_INVERT`, **Underworld Commander (`underworld_commander`)** + Revenants |

---

## 4. Worldgen, Items, Bosses & 3D Models

* **Standard Seed-Deterministic `Structure` Worldgen**:
  * Overworld: `academy_outpost`, `spirit_sanctuary`, `rogue_tower`
  * All 5 custom dimensions: `dimension_shrine`
* **Key Items & Compasses**:
  * `grimoire`, `magic_circle_inscriber` (`Shift+Right-Click` cycles concept; right-click allied circle amplifies), `underworld_catalyst`, `dreamo_object`, `abyss_core` (60% Magicle, Dam `-15`, 5s Force window, Resistance II, 90s CD), `archmage_license`
  * 5 Elixirs (`red`/`green`/`yellow`/`white`/`black`)
  * 5 Compasses (consumed only on successful teleport): `dreamo_compass`, `under_coder_compass`, `abyss_compass`, `heaven_compass`, `hell_compass`
* **Trial Altar (`trial_altar`) Rematch Catalysts**:
  * **Heaven (Archangel)**: 4 Gold Blocks / 1 Nether Star / 3 White Elixirs
  * **Hell (Underworld Commander)**: 2 Wither Skeleton Skulls / 2 Underworld Catalysts
  * **The Abyss (Abyss Sentinel)**: 2 Echo Shards / 4 Crying Obsidian
  * **Other (Guardian Mage)**: Amethyst Shard / Ender Pearl
* **Bosses & Custom 3D Models** (all visible even at `vfxIntensity = 0.0`):
  * `rogue_mage`: interruptible with Anti-Magic.
  * `archangel`: **HP 460** · 12 spears · 38m light pillar · shared multiplayer rewards.
  * `underworld_commander`: **HP 440** · persistent Phase 2 · Clear dismisses Underworld & stuns.
  * `abyss_sentinel`: **HP 500** · Melkidu nullify pulse (halved by Defense Cube) · gravity lift · Phase 2 · Clear stuns.
* **Advancements**: **15** total.

---

## 5. Five Iconic Objects & 20 Named Characters (+ 4th Heaven Fairy)

* **5 Iconic Objects**: **Armand (`armand_sword`)** (5 absorbable monsters & stored Valhalla Action), **Cubric Ring (`cubric_ring`)** (hardened 27-slot storage blocking self/nested containers), **Beopsal Dagger (`beopsal_dagger`)**, **Igor's Necklace (`igor_necklace`)**, and **Nemesis Ring (`nemesis_ring`)**.
* **Additional 5 Characters**: **Mikaea Gaold** (`mikaea_gaold` / Magma Cream), **Dante Airhein** (`dante_airhein` / Prismarine Crystals), **Arin** (`arin` / Amethyst Cluster), **Marsha Clay** (`marsha_clay` / Redstone Block), **McClain Goffin** (`mcclain_goffin` / Nether Star).

Summon via spawn eggs, `/im summon <id>`, dimension sanctuaries, or **Sneak + catalyst on Trial Altar** (grade/sense gated). Bonds track per player UUID.

| Character | Catalyst | Key Traits / Rewards |
| :--- | :--- | :--- |
| **Shirone Arian** | Glowstone Dust | Photon bolts, chains, short teleport / `photon_output` → `photon_cannon` |
| **Amy Karmis** | Blaze Powder | Fire snipe & Light Explosion / `fireball` → `light_explosion` |
| **Rian Ogent** | Iron Sword | Greatsword & External Gravity / Guild pts **+25 (cap 200)** |
| **Iruki Mercodain** | Gunpowder | Non-destructive Detonation & interrupt / `detonation` → `anti_magic` |
| **Nade West** | Copper Ingot | Chaining Plasma Arc / `lightning_bolt` → `plasma_arc` |
| **Tess Elzaine** | Golden Carrot | Agile strikes & evasion / Guild pts **+25 (cap 200)** |
| **Fermi Ardino** | Emerald | Gold coin shockwave / White Elixir trade (8 Emerald + 1 Diamond) |
| **Alpheas Mirhy** | Gold Ingot | Magicle restore / `Shift+Right-Click` for Certification Exam |
| **Ethella Romie** | Glass Pane | Barrier & heal / `anti_magic` → `clear_magic` |
| **Sienna Olypher** | Packed Ice | Ice Tornado / teaches **`ice_lance`** |
| **Victor Arcane** | Ender Eye | Under Coder sanctuary / breaks hostile circles |
| **Kanis** | Coal | Darkness + shadow tentacles / `dark_erosion` → `dark_assimilation` |
| **Adrias Miro** | Clock | Dreamo sanctuary / `slow` → `scale_stop` |
| **Archangel Ikael** | End Rod | Heaven sanctuary / triple golden photon & Judicial Halo |
| **Angel Ikasa** | Feather | Heaven sanctuary / light wings & Valhalla |
