🌐 **English** | [한국어 (Korean)](ko/Home.md) | [日本語 (Japanese)](ja/Home.md)

# Infinite Mage: Photon & Quantum Wiki

**Official Documentation for Minecraft 1.21.1 / NeoForge Mod Faithful to *Infinite Mage***

* **Mod ID**: `infinitemage`
* **Supported Versions**: Minecraft `1.21.1` / NeoForge `21.1.268` / Java `21`
* **License**: All Rights Reserved *(unofficial fan-made mod; source code is not publicly distributed)*
* **Core Axiom**:
  > Magic in this world is the computational art of bypassing the cognitive barrier of an unmanipulable "Avatar": opening an external Spirit Zone through willpower (Omnipotence), projecting blueprints of theory and experience (Omniscience), and rewriting photonic reality via quantum signals.

---

## Table of Contents

1. **[Controls, HUD & Grimoire GUI](Controls-and-HUD.md)**
   * Modpack-safe keybinds (`Z` / `Shift+Z` Zone & shape cycling, `G` Ultimate tap / hold 8-sector wheel, `Shift+V` Time-Division parallel burst, `K` Overdrive, `Ctrl+Scroll` Zone diameter/density), radial wheel, responsive 4-tab Grimoire (`320×180` GUI Scale 4), 2-row priority HUD, and photosensitivity accessibility settings
2. **[Magic System, Spirit Zones & Interference](Magic-System-and-Spirit-Zone.md)**
   * Omniscience & Omnipotence, 4 cardinal + 2 derived geometric shapes, dynamic diameter/density growth, `1+1` slots (**8** passive-compatible spells), distinct-element Fusion, Force (**15 distinct combos**), Time-Division, Parallel Burst, Ataraxia amplification halo (`×1.65`), Sequence scaling (max **6**), strict 2-path Magic Circle removal, Restrictors, Magic Assimilation, and PvP visual sync
3. **[35 Spells, Experiential Unlocks & Research Desk](Spells-and-Research.md)**
   * Full database of Modern Magic (incl. 2 Abyss spells), Photon Relativity ($E=mc^2$), and Norse Ancient Magic (`ancient_olhiri` water healing / `ancient_elizer` light teleport), experiential triggers, and Research Desk GUI (25% Archmage XP discount & affinity retuning)
4. **[Ancient Magic, Spirits, Fairies & 5-Tier Elixirs](Ancient-Spirits-Fairies-Elixirs.md)**
   * Norse Ancient Magic environmental constraints & group bonus, Spirit Spots & all 7 elemental spirit contracts, **4th Heaven Fairy** entity, and Red–Black 5-tier Elixirs
5. **[Transcend, Higher Systems, Underworld & 11 Extra Senses](Transcend-Higher-Underworld.md)**
   * Immortal Function (Dam / Ego Dissolution / Unlocker / Adamantine Body), **5** Irregular Formulas (irreversible Catharsis), Laws, Judicial Halo (8 Source Concepts + Valhalla; Angel/Unlocker/Armand restricted), **4** Incarnation Arts, Underworld overlay, 0.666s Time Prison (**12 Clockwork Codes: Pride–Nothingness**), and Extra Senses 1–11 (**Stage 11 = Palace Sense `×1.15`**)
6. **[Schema, Guild Ranking, 5 Dimensions & Items](Schema-Guild-and-Dimensions.md)**
   * 6-stage martial Schema (**mutually exclusive with Spirit Zone**, Base 100% decay, Mastery promotion, Folding max 7 = `128×`), Mage & Swordsman grades (10 → 1 / examiner trials), 5 custom dimensions, 5 iconic Objects (Armand, Cubric Ring, etc.), **20 named characters** + 4th Heaven Fairy, **34 test classes**
7. **[Modpack Compatibility, Config & Commands](Modpack-and-Commands.md)**
   * Server/client configs, claim protection (`TerrainProtectionHelper`), unified `PlayerCooldownRegistry`, Mixins & compressed VFX networking, datapack tags, and `/im` command reference

---

## Survival Quick Start Guide

1. **First Login Guide**: On first login you receive the **Grimoire** with onboarding chat guidance and a scrollable progression & hidden-mechanics guide in Tab 4.
2. **First Spell**: Wind spell **Air Cutter** (`air_cutter`) is unlocked from the very start.
3. **Spirit Zone, Casting & Ultimates**:
   * Press `Z` to toggle your Spirit Zone, `X` (wheel) or `Shift+Z` to cycle shapes, `Ctrl+Scroll` for diameter, and `Ctrl+Shift+Scroll` for density.
   * Tap/hold `V`: low/mid direct-damage spells allow `0.55×` quick-cast, while CC/mobility/support/Tier 5+ require ≥50% charge. Releasing inside the golden window triggers **Perfect Self-Erasure** (`-15%` cost / `+18%` power). Sneaking prevents accidental casts.
   * Press `Shift+V` (or unbound `PARALLEL_BURST`) for Parallel Overcast (Grade ≤5 or Sense ≥6, 8s CD).
   * Press **`K`** to toggle Overdrive, tap **`G`** to cast your selected Ultimate, or hold **`G`** (0.45s) for the **8-sector Ultimate Wheel**.
4. **Craft Grimoire & Research Desk**:
   * Open the **Grimoire** (`O` or right-click) to manage its 4 tabs (`Magic & Loadout` / `Schema & Guild` / `Transcend & Higher` / `Controls & Guide`), favorite pins, toggles, and auto-loadout.
   * Use the **Research Desk** to unlock spell blueprints (Archmage License gives a **25% XP discount**).
5. **Experiential Unlocks**: Hold **Glowstone Dust or a Spyglass** under daylight sky (`photon_output`), or survive lightning, fire, freeze, explosion, magic/wither damage, or deep caves (`Y < 40`).
6. **Seed-Deterministic Worldgen & 5 Dimensions**: Explore `academy_outpost`, `spirit_sanctuary`, and `rogue_tower` in the Overworld, then craft 5 Dimensional Compasses to challenge Dreamo, Under Coder, Heaven (**Archangel**), Hell (**Underworld Commander**), and The Abyss (**Abyss Sentinel** & **Abyss Core**). Overworld return coordinates are saved per player.
