# MODパック導入ガイド・設定・コマンド

[← Home に戻る](Home.md)

---

## 1. MODパック互換性への配慮

* **鉱石辞書（`#c:*` 共通タグ）**: 全12種のレシピは `c:ingots/iron`, `c:ingots/gold`, `c:gems/diamond`, `c:gems/amethyst`, `c:gems/emerald`, `c:gems/quartz`, `c:dusts/glowstone`, `c:dusts/redstone`, `c:ender_pearls`, `c:obsidians` 等の NeoForge 共通タグを使用しており、他 Mod の素材とも共存します。
* **Mixin 競合の最小化**: Mixin は `LivingEntityTimeMixin` と `ProjectileTimeMixin` の2ファイルのみに限定し、ワールド全体の TickRate を変更しないため、パフォーマンス系 Mod や他魔法 Mod と安全に併用できます。
* **サーバー＆クライアント性能保護**: スピリットゾーン判定は Broad-phase AABB 粗絞り後にのみ幾何判定を実行し、状態同期はイベント駆動＋1秒間隔（20 tick）に抑制。クライアント3D VFXエンジンは **ゼロGC固定サイズプール（6,000粒子・$O(1)$ スワップ削除）＋距離カリング＆LOD分割＋1フレーム1回のエンティティ走査共有＋`TRANSLUCENT_VOID`／`ADDITIVE_GLOW` 完全分離描画パス** で高FPSと安定性を両立しています。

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
| `globalSpellDamageMultiplier` | `1.0` | 0.1〜5.0 | 全魔法ダメージ倍率（MODパック難易度調整用） |
| `allowTerrainDestruction` | `true` | bool | フォトンキャノン・爆破による地形破壊許可（土地保護サーバー向け） |
| `enableNaturalSpiritSpots` | `true` | bool | 精スポット生成の有効化 |

### クライアント設定（`config/infinitemage-client.toml`）

| 設定項目 | 初期値 | 説明 |
| :--- | :---: | :--- |
| `enableHud` | `true` | HUD パネルの表示 ON/OFF |
| `compactIdleHud` | `true` | 非戦闘・ゾーンOFF・満タン時の1行スリムピル縮小表示 ON/OFF |
| `hudOffsetX` / `hudOffsetY` | `8` / `8` | HUD 表示位置の X/Y オフセット（他 Mod HUD 回避用） |
| `hudScale` | `1.0` | HUD スケール（0.5〜2.0） |
| `enableTranslucentZoneFaces` | `true` | スピリットゾーン・加算発光3D VFXの描画 ON/OFF |
| `enableSniperZoom` | `true` | スナイパー型展開時の FOV ズーム ON/OFF |
| `vfxIntensity` | `1.0` | 3D魔法パーティクル密度倍率（`0.25〜2.0`） |
| `enableCameraShake` | `true` | 大技・着弾時のカメラシェイク ON/OFF |
| `enableScreenFlash` | `true` | 着色インパクトフラッシュ・集中線演出 ON/OFF |

---

## 3. データパック／KubeJS 互換タグ

他 Mod のボスや特殊ブロックをデータパックから簡単に除外できます。

* `#infinitemage:time_slow_immune`（`entity_type`）: スローによる時間減速を無効化（初期値: エンダードラゴン、ウィザー、ウォーデン）
* `#infinitemage:mental_immune`（`entity_type`）: 精神干渉／暗黒精神／言霊拘束を無効化（初期値: エンダードラゴン、ウィザー）
* `#infinitemage:restrictor_immune`（`block`）: 制限機関連の例外ブロックタグ

---

## 4. 検証・管理用コマンド一覧（`/im`）

| コマンド | 効果 |
| :--- | :--- |
| `/im unlock all` / `/im unlock <spell>` | 全知設計図をすべて（または指定魔法を）解放 |
| `/im magicle <amount>` | 現在＆最大マジクルを設定（100〜100000） |
| `/im zone <diameter>` | スピリットゾーン直径を設定（4〜60m） |
| `/im assimilation <LIGHTNING\|FIRE\|LIGHT\|NONE>` | 魔力同化属性を設定 |
| `/im law <FIRE\|WATER\|LIGHT\|DARK\|TIME> <delta>` | チャンクの律法均衡値を書き換え（権限必要） |
| `/im hiddencode <MELKIDU_NULLIFY\|LAW_INVERT\|PHOTON_AMPLIFY\|NONE>` | チャンクへヒドゥンコードを適用 |
| `/im immortal` | イモータルファンクションを切替 |
| `/im sense <1..11>` | 超感覚段階を指定値へ解放 |
| `/im trauma_heal` | 規定外式のトラウマを治療し別式へ置換 |
| `/im halo <CONCEPT>` | 司法光輪の源泉概念を設定・切替 |
| `/im incarnation <DOMINION_OF_ORIGIN\|EARTHBOUND_SPIRIT\|VANISHING>` | 化身術を直接発動 |
| `/im underworld` | 現在チャンクへ魔界オーバーレイを展開 |
| `/im timeprison <1..12>` | 指定時刻の時獄コードを設定し 0.666秒時獄を発動 |
| `/im schema <0..5> <NODE>` | スキーマスロットへノードを配置 |
| `/im exam` | 公認試験を開始 |
| `/im fairy <CONCEPT>` | 第4天の妖精概念を設定 |
| `/im dim <dreamo\|under_coder\|the_abyss\|heaven\|hell\|overworld>` | 各ディメンションへ転移 |
| `/im summon <characterId>` | 原作キャラクター（15名）を召喚（`shirone`, `amy`, `rian`, `iruki`, `nade`, `tess`, `fermi`, `alpheas`, `ethella`, `sienna`, `arcane`, `kanis`, `miro`, `ikael`, `ikasa`） |
