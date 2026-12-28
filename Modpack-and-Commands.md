🌐 **English** | [한국어 (Korean)](ko/Modpack-and-Commands.md) | [日本語 (Japanese)](ja/Modpack-and-Commands.md)

# Modpack Compatibility, Config & Commands

[← Back to Home](Home.md)

---

## 1. Modpack Compatibility

* **Common Tags (`#c:*`)**: All **15 recipes** (`data/infinitemage/recipe/`) use NeoForge common tags.
* **Mixin Footprint**: **7 Mixins total** — 4 common (`LivingEntityTimeMixin`, `ProjectileTimeMixin`, `ServerLevelTimeMixin`, `ServerGamePacketListenerImplAccessor`) + 3 client-only (`ClientLevelTimeMixin`, `PlayerModelCastMixin`, `TimePrisonAudioMixin`). High-frequency state, public visuals, time scaling, and VFX sync via compact differential payloads (protocol v4) and `VfxBroadcastAggregator`.
* **Fabulous! / Iris Compatibility & Performance**: `VfxRenderTypes` targets `TRANSLUCENT_TARGET`, and all **6 GLSL core shaders** (`photon_core`, `energy_beam`, `space_distortion`, `shockwave_ring`, `slash_ribbon`, `magic_circle_holo`) automatically fall back under Iris/Oculus. Backed by a 1024×1024 `vfx_atlas.png`, lock-free zero-GC SoA particle pools, and the Adaptive VFX Governor.

---

## 2. Configuration Reference

### Server Config (`world/serverconfig/infinitemage-server.toml`)

| Option | Default | Range | Description |
| :--- | :---: | :---: | :--- |
| `enableModernMagic` | `true` | bool | Enable Modern & Photon Magic |
| `enableSchema` | `true` | bool | Enable 6-stage Schema system |
| `enableAncientMagic` | `true` | bool | Enable Norse Ancient Magic, Spirits, Fairies & Elixirs |
| `enableIrregularFormulas` | `true` | bool | Enable Irregular Formulas |
| `enableImmortalFunction` | `true` | bool | Enable Immortal Function |
| `enableLawsAndHalo` | `true` | bool | Enable Laws, Judicial Halo & Incarnation Arts |
| `enableUnderworldAndTimePrison` | `true` | bool | Enable Underworld & 0.666s Time Prison |
| `maxSniperRangeBlocks` | `256` | 32–500 | Max range for `SNIPER_LINE` (blocks) |
| `magicleRegenPerTick` | `2.0` | 0.1–100.0 | Base Magicle regeneration per server tick |
| `globalSpellDamageMultiplier` | `1.0` | 0.1–5.0 | Global spell damage multiplier |
| `maxSpellPowerMultiplier` | `3.5` | 1.0–6.0 | Hard cap on combined spell power multiplier |
| `maxDamageReductionCap` | `0.65` | 0.25–0.80 | Maximum combined damage reduction fraction |
| `maxActiveCompanions` | `2` | 1–6 | Max active character companions per player |
| `allowTerrainDestruction` | `true` | bool | Allow destructive spells to break blocks |
| `autoOpenZoneOnCast` | `true` | bool | Auto-open Zone when casting (+3 tick improvised penalty) |
| `enableNaturalSpiritSpots` | `true` | bool | Enable natural Spirit Spot spawning |
| `enableOverworldLandmarks` | `true` | bool | Generate `ArcaneLandmarkStructure` structures |

### Client Config (`config/infinitemage-client.toml`)

| Option | Default | Description |
| :--- | :---: | :--- |
| `enableHud` | `true` | Toggle status HUD |
| `hideIdleHud` | `true` | Completely hide HUD when idle and unchanged |
| `compactIdleHud` | `true` | Shrink HUD to a slim pill while idle |
| `hudOffsetX` / `hudOffsetY` | `8` / `8` | Horizontal / vertical HUD offset |
| `hudScale` | `1.0` | HUD scale (`0.5–2.0`) |
| `enableTranslucentZoneFaces` | `true` | Toggle translucent Zone faces only (keeps wireframe) |
| `enableSniperZoom` | `true` | Toggle Sniper FOV zoom |
| `vfxIntensity` | `1.0` | 3D VFX density multiplier (**`0.0–2.0`**) |
| `enableCameraShake` | `true` | Toggle camera shake |
| `enableScreenFlash` | `true` | Toggle flashes, speed-lines, rim pulse & FOV punch |
| `vfxQuality` | `HIGH` | Density preset (`LOW`/`MEDIUM`/`HIGH`/`ULTRA`) |
| `enableCustomShaders` | `true` | Custom GLSL core shaders (auto-disabled under Iris/Oculus) |
| `enableFirstPersonHandVfx` | `true` | First-person casting poses & palm VFX |
| `enableThirdPersonPoses` | `true` | Third-person & multiplayer casting poses |
| `enableEyeGlow` | `true` | Glowing eyes while casting / transcendent |
| `enableTimePrisonAudioDuck` | `true` | Ambient audio ducking during Time Prison |
| `enableScreenDistortion` | `true` | Glare, sniper scope & Time Prison overlays |
| `enableAdaptiveVfxBudget` | `true` | Adaptive VFX frame-pacing governor |
| `adaptiveTargetFps` | `60` | Adaptive governor target FPS (`30–240`) |
| `enableVfxBloomHalo` | `true` | Outer HDR-style bloom halo around photon cores |

---

## 3. Datapack / KubeJS Compatibility Tags

* `#infinitemage:time_slow_immune` (`entity_type`): Immune to Slow time dilation (`ender_dragon`, `wither`, `warden`, `infinitemage:archangel`, `infinitemage:underworld_commander`, `infinitemage:abyss_sentinel`)
* `#infinitemage:mental_immune` (`entity_type`): Immune to mental / kotodama control (`ender_dragon`, `wither`, `infinitemage:archangel`, `infinitemage:underworld_commander`, `infinitemage:abyss_sentinel`)
* `#infinitemage:restrictor_immune` (`block`): Restrictor-exempt blocks

---

## 4. Admin / Testing Commands (`/im` · OP Level 2)

| Command | Effect |
| :--- | :--- |
| `/im unlock all [target]` / `/im unlock <spell>` | Unlock Omniscience blueprints |
| `/im magicle <amount> [target]` | Set current & max Magicle (`100–100000`) |
| `/im zone <diameter>` | Set Spirit Zone diameter (`4–60m`) |
| `/im assimilation <LIGHTNING\|FIRE\|LIGHT\|NONE>` | Set Magic Assimilation element |
| `/im law <FIRE\|WATER\|LIGHT\|DARK\|TIME\|TIME_FAST\|TIME_SLOW> <delta>` | Rewrite chunk Law balance |
| `/im hiddencode <MELKIDU_NULLIFY\|LAW_INVERT\|PHOTON_AMPLIFY\|NONE>` | Apply chunk Hidden Code |
| `/im immortal` | Toggle Immortal Function |
| `/im sense <1..11>` | Advance Extra Sense stage |
| `/im trauma_heal` | Heal trauma & replace Irregular Formula |
| `/im halo <CONCEPT>` | Set / toggle Judicial Halo concept |
| `/im incarnation <DOMINION_OF_ORIGIN\|EARTHBOUND_SPIRIT\|VANISHING\|ANGEL_PUNISHMENT>` | Execute Incarnation Art |
| `/im underworld [target]` | Open Underworld overlay on current chunk |
| `/im timeprison <1..12>` | Set Clockwork Code (`1–12`) & trigger 0.666s Time Prison |
| `/im schema <0..5> <NODE>` | Place Schema node in slot |
| `/im exam` | Start Certification Exam |
| `/im license [target]` | Reissue missing Archmage License |
| `/im fairy <CONCEPT>` | Set 4th Heaven Fairy concept |
| `/im dim <dreamo\|under_coder\|the_abyss\|heaven\|hell\|overworld>` | Teleport to dimension |
| `/im summon <characterId>` | Summon one of **20** named characters |
