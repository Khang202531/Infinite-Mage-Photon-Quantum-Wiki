🌐 **English** | [한국어 (Korean)](ko/Spells-and-Research.md) | [日本語 (Japanese)](ja/Spells-and-Research.md)

# 35 Spells, Experiential Unlocks & Research Desk

[← Back to Home](Home.md)

---

## 1. Experiential Omniscience Unlocks

Direct survival triggers matching `OmniscienceExperientialListener`:

| Experiential Trigger | Unlocked Spell |
| :--- | :--- |
| Default starting state (everyday air) | `air_cutter` |
| Take lightning damage | `lightning_bolt` (also unlocks **`plasma_arc`** if burning or `fireball` is unlocked) |
| Take fire or lava damage | `fireball` (also unlocks **`plasma_arc`** in thunderstorm if `lightning_bolt` is unlocked) |
| Take freezing damage | `ice_lance` |
| Take explosion damage | `detonation` |
| Take wither / magic damage | `dark_erosion` |
| Hold **Glowstone Dust or Spyglass** under open daylight sky | `photon_output` |
| Descend underground (`Y < 40` and sky light `0`) | `dark_erosion` |

---

## 2. Research Desk GUI

* **Right-click** opens the responsive `ResearchDeskScreen` displaying unlock status, catalysts, prerequisites, XP level cost, and Heaven/Spirit requirements.
* **25% Archmage Discount**: Holding an **Archmage License** (Grade 3+) reduces Research Desk XP level costs by **25%**.
* **Independent Norse Ancient Tree**: Requires zero Modern Magic prerequisites — unlocked by entering **Heaven** or contracting an **Elemental Spirit**.

---

## 3. Complete 35-Spell Database

### A. Modern & Special Schools (18 Spells)

| ID | Name | Element | Cost (Mg) | Cast (t) | Catalyst | Prerequisite (Mastery) | Lv | Notes |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| `air_cutter` | Air Cutter | WIND | 25 | 6 | Starter | None | 0 | Wind blade + knockback |
| `fireball` | Fireball | FIRE | 45 | 10 | Blaze Powder | `air_cutter` (0) | 2 | Fire projectile |
| `ice_lance` | Ice Lance | ICE | 45 | 10 | Packed Ice | `air_cutter` (0) | 2 | Freeze + slow |
| `earth_wall` | Earth Wall | EARTH | 55 | 12 | Deepslate | `air_cutter` (0) | 2 | Temporary tracked stone barrier |
| `lightning_bolt` | Lightning Bolt | LIGHTNING | 70 | 12 | Copper Ingot | `air_cutter` (10) | 3 | Targeted lightning strike |
| `plasma_arc` | Plasma Arc | PLASMA | 95 | 15 | Redstone | `lightning_bolt` (20) | 5 | Also experiential; **side-effect OFF disables ignition** |
| `detonation` | Detonation | DETONATION | 110 | 14 | Gunpowder | `fireball` (20) | 5 | **Side-effect OFF protects terrain** |
| `dark_erosion` | Dark Erosion | DARK | 80 | 12 | Coal | `air_cutter` (15) | 4 | Physical Dark branch; wither damage |
| `dark_assimilation` | Dark Assimilation | MENTAL | 95 | 16 | **Soul Sand** | `dark_erosion` (25) | 6 | Mental Dark branch; strong with Tentacle |
| `abyss_nova` | Abyss Nova | ABYSS | 115 | 14 | Echo Shard | `dark_erosion` (30) | 7 | Abyss branch; memory-void blast |
| `abyss_memory` | Abyss Memory | ABYSS | 90 | 12 | Amethyst Cluster | `dark_erosion` (25) | 6 | Abyss branch; darkness & confusion |
| `mental_intrusion` | Mental Intrusion | MENTAL | 75 | 14 | Fermented Spider Eye | `dark_erosion` (20) | 5 | Mental debuff & weakness |
| `sonic_wave` | Sonic Wave | SOUND | 55 | 8 | Amethyst Shard | `air_cutter` (10) | 3 | Radial acoustic shock + push |
| `kotodama_bind` | Kotodama Bind | MENTAL | 85 | 14 | Paper | `sonic_wave` (20) | 5 | Forced vocal-command bind |
| `anti_magic` | Anti-Magic | QUANTUM | 60 | 4 | Lapis Lazuli | `photon_output` (15) | 4 | Interrupts casts & Zones (PvP ready) |
| `clear_magic` | Clear Magic | QUANTUM | 70 | 8 | Nether Quartz | `anti_magic` (15) | 5 | Erases Magic Circles; purifies mental debuffs |
| `ataraxia_trigger` | Trigger: Ataraxia | PHOTON | 130 | 16 | Nether Star | `light_explosion` (40) | 12 | Autonomous amplification field (passive-ready) |
| `scale_stop` | Scale: Stop | TIME | 220 | 18 | Echo Shard | `slow` (45) + **Unlocker** | 15 | Extreme local time freeze |

### B. Shirone's Photon & Relativity School (10 Spells)

| ID | Name | Element | Cost (Mg) | Cast (t) | Catalyst | Prerequisite (Mastery) | Lv | Notes |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| `photon_output` | Photon Output | PHOTON | 20 | 4 | Glowstone Dust | `air_cutter` (0) | 2 | Low-cost focused light bolt |
| `photon_cannon` | Photon Cannon | PHOTON | 120 | 14 | Diamond | `photon_output` (25) | 7 | Light → Mass ($E=mc^2$ velocity bonus); terrain toggle |
| `laser_pulse_cannon` | Laser Pulse Cannon | PHOTON | 145 | 16 | **Quartz Block** | `photon_cannon` (30) | 9 | Mass → Energy (armor-scaling bonus, respects invuln) |
| `light_explosion` | Light Explosion | PHOTON | 140 | 12 | Gold Ingot | `photon_output` (25) | 6 | Golden dome slicing (passive reflects projectiles) |
| `shining_chain` | Shining Chain | PHOTON | 85 | 10 | Chain | `photon_output` (20) | 6 | Binds target with 3D light-chain entity |
| `teleport` | Teleport | PHOTON | 65 | 5 | Ender Pearl | `photon_output` (20) | 5 | Light-speed jump + inertia reset (lava/void safe) |
| `patrol` | Patrol | PHOTON | 90 | 6 | Feather | `teleport` (25) | 6 | Curved high-mobility leaps |
| `rainbow_drop` | Rainbow Drop | PHOTON | 105 | 6 | Prismarine Shard | `patrol` (25) | 7 | 3-stage zigzag aerial maneuver |
| `spatial_movement` | Spatial Movement | PHOTON | 135 | 12 | Chorus Fruit | `teleport` (35) | 8 | Long-range phase jump through obstacles |
| `slow` | Slow (Relativistic) | TIME | 160 | 14 | Clock | `photon_cannon` (35) | 10 | Local time dilation (client-synced, zero TPS lag) |

### C. Heaven Norse Ancient Magic (7 Spells — Independent Tree)

*No Modern Magic prerequisites required. Unlocked by visiting **Heaven** or contracting an **Elemental Spirit**.*

| ID | Name | Element | Cost (Mg) | Cast (t) | Catalyst | Prerequisite (Mastery) | Lv | Required Environment (Spirit bypasses) |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| `ancient_peri` | Ancient: Peri | SOUND | 18 | 6 | Note Block | None | 3 | `OPEN_AIR` (can see sky) |
| `ancient_oprika` | Ancient: Oprika | EARTH | 22 | 8 | Oak Sapling | None | 3 | `FOREST` (nearby leaves) |
| `ancient_shaving` | Ancient: Shaving | ICE | 24 | 8 | **Prismarine Crystals** | `ancient_oprika` (15) | 4 | `WATER` (water / rain) |
| `ancient_olhiri` | Ancient: Olhiri | WATER | 26 | 10 | Glistering Melon Slice | None | 4 | `WATER` (water healing + purification) |
| `ancient_eios` | Ancient: Eios | WIND | 24 | 8 | Phantom Membrane | None | 4 | `HIGH_ALTITUDE` (**Y > 95**) |
| `ancient_elizer` | Ancient: Elizer | PHOTON | 35 | 10 | Sunflower | `ancient_eios` (20) | 6 | `SHINING_SPOT` (light ≥14; light-to-light up to 48m) |
| `ancient_galdin` | Ancient: Galdin | LIGHTNING | 45 | 12 | Lightning Rod | `ancient_eios` (25) | 7 | `THUNDERSTORM` (during storm) |
