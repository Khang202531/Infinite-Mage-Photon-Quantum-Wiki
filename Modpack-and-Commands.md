# MODパック導入ガイド・設定・コマンド

[← Home に戻る](Home.md)

---

## 1. MODパック互換性への配慮

* **鉱石辞書（`#c:*` 共通タグ）**: **全15種のレシピ**（1.21.1 単数形 `data/infinitemage/recipe/`）は NeoForge 共通タグを使用しています。
* **Mixin 構成**: サーバー／共通側は `LivingEntityTimeMixin` と `ProjectileTimeMixin`（ロックゼロの `@Unique` フィールド方式）、クライアント専用に `ClientLevelTimeMixin` の**計3ファイル**。非プレイヤーの時間倍率・他プレイヤーの公開状態・高頻度戦闘状態はそれぞれ専用ペイロード（`SyncEntityTimePayload`, `SyncPublicMageVisualPayload`, `SyncFastMageStatePayload`）で差分同期され、アイドル時帯域を大幅に削減しています。
* **Fabulous! / Iris シェーダー互換 & 性能**: `VfxRenderTypes` は `TRANSLUCENT_TARGET` を指定し、不透明エンティティパス中のカスタム RenderType 割り込みや `endBatch` を排除。フラスタムカリング・LOD二乗距離分割・スカラー演算でゼロGC化しています。

---

## 2. コンフィグ設定リファレンス

### サーバー設定（`world/serverconfig/infinitemage-server.toml`）

| 設定項目 | 初期値 | 範囲 | 説明 |
| :--- | :---: | :---: | :--- |
| `enableModernMagic` | `true` | bool | 現代魔法・光子魔法の有効化 |
| `enableSchema` | `true` | bool | 6段階スキーマ体系の有効化 |
| `enableAncientMagic` | `true` | bool | 古代魔法・精霊・妖精・エリクサーの有効化 |
| `enableIrregularFormulas` | `true` | bool | 規定外式の有効化 |
| `enableImmortalFunction` | `true` | bool | イモータルファンクションの有効化 |
| `enableLawsAndHalo` | `true` | bool | 律法・司法光輪・化身術の有効化 |
| `enableUnderworldAndTimePrison` | `true` | bool | 魔界・0.666秒時獄の有効化 |
| `maxSniperRangeBlocks` | `256` | 32〜500 | スナイパー型ゾーンの最大射程（ブロック） |
| `magicleRegenPerTick` | `2.5` | 0.1〜100.0 | 1 tick あたりの基本マジクル自然回復量 |
| `globalSpellDamageMultiplier` | `1.0` | 0.1〜5.0 | 全魔法ダメージ倍率 |
| `allowTerrainDestruction` | `true` | bool | 破壊系魔法によるブロック破壊許可 |
| `enableNaturalSpiritSpots` | `true` | bool | 精スポット生成の有効化 |
| `enableOverworldLandmarks` | `true` | bool | 標準 `ArcaneLandmarkStructure`（学院前哨基地・精霊聖域・流浪の塔・次元祠）の生成許可 |

### クライアント設定（`config/infinitemage-client.toml`）

| 設定項目 | 初期値 | 説明 |
| :--- | :---: | :--- |
| `enableHud` | `true` | HUD パネルの表示 ON/OFF |
| `compactIdleHud` | `true` | 非戦闘・ゾーンOFF・満タン時の1行スリムピル縮小表示 ON/OFF |
| `hudOffsetX` / `hudOffsetY` | `8` / `8` | HUD 表示位置の X/Y オフセット |
| `hudScale` | `1.0` | HUD スケール（0.5〜2.0） |
| `enableTranslucentZoneFaces` | `true` | **スピリットゾーンの半透明面のみ**を切替（`false` 時も線分フォールバック描画あり、魔法VFX本体は維持） |
| `enableSniperZoom` | `true` | スナイパー型展開時の FOV ズーム ON/OFF |
| `vfxIntensity` | `1.0` | 3D魔法VFX密度倍率（**`0.0〜2.0`**。`0.0` で加算3D VFXを完全停止、専用3Dエンティティモデルは可視維持） |
| `enableCameraShake` | `true` | カメラシェイク ON/OFF |
| `enableScreenFlash` | `true` | フラッシュ・集中線・点滅リム・FOVパンチの ON/OFF（`false` で完全静止） |

---

## 3. データパック／KubeJS 互換タグ

* `#infinitemage:time_slow_immune`（`entity_type`）: スローによる時間減速を無効化（初期値: `ender_dragon`, `wither`, `warden`, `infinitemage:archangel`, `infinitemage:underworld_commander`, `infinitemage:abyss_sentinel`）
* `#infinitemage:mental_immune`（`entity_type`）: 精神干渉／暗黒精神／言霊拘束を無効化（初期値: `ender_dragon`, `wither`, `infinitemage:archangel`, `infinitemage:underworld_commander`, `infinitemage:abyss_sentinel`）
* `#infinitemage:restrictor_immune`（`block`）: 制限機関連の例外ブロックタグ

---

## 4. 検証・管理用コマンド一覧（`/im`・OPレベル2必須）

すべてのサブコマンドは **OP 権限レベル 2** が必要です。対象指定可能なコマンドは末尾に `[target]`（プレイヤー名）を取れます。

| コマンド | 効果 |
| :--- | :--- |
| `/im unlock all [target]` / `/im unlock <spell>` | 全知設計図を解放 |
| `/im magicle <amount> [target]` | 現在＆最大マジクルを設定（100〜100000） |
| `/im zone <diameter>` | スピリットゾーン直径を設定（4〜60m） |
| `/im assimilation <LIGHTNING\|FIRE\|LIGHT\|NONE>` | 魔力同化属性を設定 |
| `/im law <FIRE\|WATER\|LIGHT\|DARK\|TIME\|TIME_FAST\|TIME_SLOW> <delta>` | チャンクの律法均衡値を書き換え |
| `/im hiddencode <MELKIDU_NULLIFY\|LAW_INVERT\|PHOTON_AMPLIFY\|NONE>` | チャンクへヒドゥンコードを適用 |
| `/im immortal` | イモータルファンクションを切替 |
| `/im sense <1..11>` | 超感覚段階を指定値へ解放 |
| `/im trauma_heal` | 規定外式のトラウマを治療し別式へ置換 |
| `/im halo <CONCEPT>` | 司法光輪の源泉概念を設定・切替 |
| `/im incarnation <DOMINION_OF_ORIGIN\|EARTHBOUND_SPIRIT\|VANISHING>` | 化身術を直接発動 |
| `/im underworld [target]` | 現在チャンクへ魔界オーバーレイを展開 |
| `/im timeprison <1\|2\|4\|9\|12>` | 正典5コードから時獄コードを設定し 0.666秒時獄を発動 |
| `/im schema <0..5> <NODE>` | スキーマスロットへノードを配置 |
| `/im exam` | 公認試験を開始 |
| `/im fairy <CONCEPT>` | 第4天の妖精概念を設定 |
| `/im dim <dreamo\|under_coder\|the_abyss\|heaven\|hell\|overworld>` | 各ディメンションへ転移 |
| `/im summon <characterId>` | 原作キャラクター（15名）を召喚 |
