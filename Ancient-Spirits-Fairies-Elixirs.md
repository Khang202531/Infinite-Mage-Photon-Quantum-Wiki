🌐 **English** | [한국어 (Korean)](ko/Ancient-Spirits-Fairies-Elixirs.md) | [日本語 (Japanese)](ja/Ancient-Spirits-Fairies-Elixirs.md)

# Ancient Magic, Spirits, Fairies & 5-Tier Elixirs

[← Back to Home](Home.md)

---

## 1. Modern Magic vs Norse Ancient Magic

| Comparison | Ground Modern Magic | Heaven Norse Ancient Magic |
| :--- | :--- | :--- |
| **Power Source** | Self-contained Omniscience & Omnipotence | Harmony with natural environments & Spirits |
| **Research Tree** | Branches from `air_cutter` | **Completely independent** (Heaven / Spirit contract) |
| **Cost & Efficiency** | Higher Magicle cost | **Low cost, high output** |
| **Environmental Rules** | Cast anywhere | Requires matching biome, weather, light, or altitude |

---

## 2. Spirit Spots (`spirit_spot`) & 7 Elemental Spirit Contracts

* **Awakening Spots**: Right-click Spirit Spots in Heaven Sanctuaries, `spirit_sanctuary` structures, or natural Overworld spots to summon a textured 3D **Elemental Spirit** (`ElementalSpiritEntity`).
* **All 7 Types**: `WATER`, `FOREST`, `SHINING_SPOT`, `DAYLIGHT`, `OPEN_AIR`, `HIGH_ALTITUDE`, `THUNDERSTORM`.
* **Forming a Contract**: Right-click with an Amethyst Shard, Glowstone Dust, or Emerald to carry that environment permanently and unlock the Ancient Magic research tree (duplicate contracts and overcrowded spawns are prevented).

---

## 3. 4th Heaven Fairy (Single-Concept Magic)

* **How to Obtain**: Find a **4th Heaven Fairy** (`heaven_fairy`) in Heaven Sanctuaries. Sneak + right-click to cycle concepts, then offer **2 Emeralds** or **1 White Elixir** to form a contract.

| Concept ID | Name | Ancient Damage | Range | Speed |
| :--- | :--- | :---: | :---: | :---: |
| `SPIRAL` | Spiral | +25% | +15% | — |
| `TRIANGLE` | Triangle | +20% | +25% | — |
| `FRICTION` | Friction | +15% | — | +25% |
| `TRUTH` | Truth | +30% | +10% | +10% |
| `AUTHORITY` | Authority | +35% | — | — |
| `LAUNCH` | Launch | +15% | +45% | +15% |

---

## 4. 5-Tier Elixirs

Rarity progression: **Red < Green < Yellow < White < Black** (with drinking animation and cooldown).

| Tier | Item | Effect | Recipe / Source |
| :--- | :--- | :--- | :--- |
| **1. Red** | `elixir_red` | Fire Resistance (30s) + Strength (20s) | Glass Bottle + Blaze Powder + Amethyst Shard |
| **2. Green** | `elixir_green` | Instant Heal 10 HP + Regeneration II (15s) | Red Elixir + Glistering Melon + Emerald |
| **3. Yellow** | `elixir_yellow` | +450 Magicle + Speed II (20s) | Green Elixir + Glowstone Dust + Gold Ingot |
| **4. White** | `elixir_white` | **Cleanses harmful debuffs only** + 14 HP + full Magicle. **Shift-use within 6m of Research Desk or Trial Altar only** triggers Irregular Formula trauma therapy (prevents accidental loss). | Yellow Elixir + Ghast Tear + Diamond |
| **5. Black** | `elixir_black` | **Time-governing Philosopher's Stone**: Self-use reduces **Dam Load by `-25` (30s CD)** + heals HP/Magicle. **Crop time acceleration requires `Shift+Right-Click`**. | **Uncraftable**. **3%** drop from Revenants (Wither Skeleton / Zombified Piglin, etc.) in Hell or Underworld Overlay (**2%** for Underworld Catalyst). |
