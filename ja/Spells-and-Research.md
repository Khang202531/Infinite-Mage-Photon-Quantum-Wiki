🌐 [English](../Spells-and-Research.md) | [한국어 (Korean)](../ko/Spells-and-Research.md) | **日本語 (Japanese)**

# 全35種 魔法一覧・体感解放・研究机レシピ

[← Home に戻る](Home.md)

---

## 1. 直接体感による全知アンロック条件

実際のコード（`OmniscienceExperientialListener`）に準拠した体感解放一覧です。

| 体感トリガー | 解放される魔法 |
| :--- | :--- |
| 初期状態（空気の日常体感） | `air_cutter`（エアカッター） |
| 雷撃ダメージを受ける | `lightning_bolt`（炎上中または `fireball` 解放済みなら **`plasma_arc`** も解放） |
| 炎・溶岩ダメージを受ける | `fireball`（雷雨中かつ `lightning_bolt` 解放済みなら **`plasma_arc`** も解放） |
| 凍結ダメージを受ける | `ice_lance` |
| 爆発ダメージを受ける | `detonation` |
| ウィザー／魔法系ダメージを受ける | `dark_erosion` |
| **グロウストーンダストまたは望遠鏡を保持**し日中に空下で過ごす | `photon_output` |
| 地下（`Y < 40` かつ空光 `0`）に潜る | `dark_erosion` |

---

## 2. 全知研究机（Research Desk GUI）の仕組み

* **右クリックで専用GUI（`ResearchDeskScreen`）**: 系統別に解放状況・触媒・前提魔法・経験値・天国/精霊条件を表示（レスポンシブ＆クリッピング対応）。
* **大魔法使い25%割引**: **公認大魔法使いライセンス（3級以上）** 所持時は必要経験値レベルが **25% 割引** されます。
* **ノル族古代魔法は独立ツリー**: 現代魔法の前提を一切要求せず、**天国ディメンション到達**または**自然精霊との契約**で開放されます。

---

## 3. 全35種 魔法データベース

### A. 現代魔法・特殊系統（18種）

| ID | 名称 | 属性 | 消費(Mg) | 詠唱(tick) | 研究触媒 | 前提魔法(必要熟練) | 必要Lv | 特徴・備考 |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| `air_cutter` | エアカッター | WIND | 25 | 6 | 初期解放 | なし | 0 | 風の刃＋ノックバック |
| `fireball` | ファイアボール | FIRE | 45 | 10 | ブレイズパウダー | `air_cutter` (0) | 2 | 火炎弾投射 |
| `ice_lance` | アイスランス | ICE | 45 | 10 | 氷塊 | `air_cutter` (0) | 2 | 凍結＋鈍足付与 |
| `earth_wall` | アースウォール | EARTH | 55 | 12 | 深層岩 | `air_cutter` (0) | 2 | 一時専用ブロックの石壁（ドロップ無し・永続管理） |
| `lightning_bolt` | ライトニングボルト | LIGHTNING | 70 | 12 | 銅インゴット | `air_cutter` (10) | 3 | 対象座標へ落雷 |
| `plasma_arc` | プラズマアーク | PLASMA | 95 | 15 | レッドストーン | `lightning_bolt` (20) | 5 | 雷+炎の体感でも解放。**副次効果OFFで着火停止** |
| `detonation` | 爆破 | DETONATION | 110 | 14 | 火薬 | `fireball` (20) | 5 | **副次効果OFFで地形保護** |
| `dark_erosion` | 暗黒魔法・侵食 | DARK | 80 | 12 | 石炭 | `air_cutter` (15) | 4 | 物理系列。衰弱ダメージ |
| `dark_assimilation` | 暗黒魔法・精神同化 | MENTAL | 95 | 16 | **ソウルサンド** | `dark_erosion` (25) | 6 | 精神系列。行動阻害・触手好相性 |
| `abyss_nova` | アビス・ノヴァ | ABYSS | 115 | 14 | エコーシャード | `dark_erosion` (30) | 7 | アビス系統。記憶虚無の周囲爆発 |
| `abyss_memory` | アビス・メモリー | ABYSS | 90 | 12 | アメジストクラスター | `dark_erosion` (25) | 6 | アビス系統。暗闇・混乱による記憶撹乱 |
| `mental_intrusion` | 精神干渉 | MENTAL | 75 | 14 | 発酵したクモの目 | `dark_erosion` (20) | 5 | 精神デバフ・弱体化 |
| `sonic_wave` | 音響波 | SOUND | 55 | 8 | アメジストの欠片 | `air_cutter` (10) | 3 | 周囲への音波衝撃＋吹飛ばし |
| `kotodama_bind` | 言霊拘束 | MENTAL | 85 | 14 | 紙 | `sonic_wave` (20) | 5 | 言霊による強制拘束 |
| `anti_magic` | アンチマジック | QUANTUM | 60 | 4 | ラピスラズリ | `photon_output` (15) | 4 | 相手の詠唱＆ゾーン強制中断（PvP対応） |
| `clear_magic` | クリア魔法 | QUANTUM | 70 | 8 | ネザークォーツ | `anti_magic` (15) | 5 | 魔法陣の概念消去・術者＋味方の精神浄化 |
| `ataraxia_trigger` | トリガー：アタラクシア | PHOTON | 130 | 16 | ネザースター | `light_explosion` (40) | 12 | 自律駆動光域を展開（パッシブ可） |
| `scale_stop` | スケール：ストップ | TIME | 220 | 18 | エコーシャード | `slow` (45)＋**アンロッカー** | 15 | 範囲内の時間を極限停止 |

### B. シローネの光子・相対論魔法（10種）

| ID | 名称 | 属性 | 消費(Mg) | 詠唱(tick) | 研究触媒 | 前提魔法(必要熟練) | 必要Lv | 特徴・備考 |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| `photon_output` | フォトンアウトプット | PHOTON | 20 | 4 | グロウストーンダスト | `air_cutter` (0) | 2 | 低コストの光弾（無害集束光） |
| `photon_cannon` | フォトンキャノン | PHOTON | 120 | 14 | ダイヤモンド | `photon_output` (25) | 7 | 光→質量変換（$E=mc^2$ 速度ボーナス）。地形破壊OFF可 |
| `laser_pulse_cannon` | レーザーパルスキャノン | PHOTON | 145 | 16 | **クォーツブロック** | `photon_cannon` (30) | 9 | 質量→エネルギー変換（装甲比例ボーナス、無敵貫通なし） |
| `light_explosion` | ライトエクスプロージョン | PHOTON | 140 | 12 | 金インゴット | `photon_output` (25) | 6 | 黄金ドーム反復切断（パッシブで敵弾反射） |
| `shining_chain` | シャイニングチェーン | PHOTON | 85 | 10 | 鎖 | `photon_output` (20) | 6 | 光造形エンティティ（専用3Dモデル）で拘束 |
| `teleport` | テレポート | PHOTON | 65 | 5 | エンダーパール | `photon_output` (20) | 5 | 光速移動＋慣性リセット（溶岩/炎/虚空安全判定） |
| `patrol` | パトロール | PHOTON | 90 | 6 | 羽根 | `teleport` (25) | 6 | 曲線を描く連続高機動跳躍 |
| `rainbow_drop` | レインボードロップ | PHOTON | 105 | 6 | プリズマリンの欠片 | `patrol` (25) | 7 | 3段ジグザグの立体機動 |
| `spatial_movement` | 空間移動 | PHOTON | 135 | 12 | コーラスフルーツ | `teleport` (35) | 8 | 障害物を透過する長距離跳躍 |
| `slow` | スロー（相対論的遅延） | TIME | 160 | 14 | 時計 | `photon_cannon` (35) | 10 | 局所時間倍率で減速（クライアント同期済・TPS低下なし） |

### C. 天国ノル族の古代魔法（7種・独立ツリー）

※現代魔法の前提は不要。**天国ディメンション滞在**または**自然精霊との契約**で研究可能になります。

| ID | 名称 | 属性 | 消費(Mg) | 詠唱(tick) | 研究触媒 | 前提魔法(熟練) | 必要Lv | 必須環境条件（精霊契約で代用可） |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| `ancient_peri` | 古代魔法：ペリ | SOUND | 18 | 6 | 音符ブロック | なし | 3 | `OPEN_AIR`（空が見える場所） |
| `ancient_oprika` | 古代魔法：オプリカ | EARTH | 22 | 8 | オークの苗木 | なし | 3 | `FOREST`（周囲に葉ブロック） |
| `ancient_shaving` | 古代魔法：シェイビング | ICE | 24 | 8 | **プリズマリンクリスタル** | `ancient_oprika` (15) | 4 | `WATER`（水辺・水中・雨） |
| `ancient_olhiri` | 古代魔法：オルヒリ（水治癒） | WATER | 26 | 10 | きらめくスイカの薄切り | なし | 4 | `WATER`（水辺・水中・雨）で治癒＋浄化 |
| `ancient_eios` | 古代魔法：エイオス | WIND | 24 | 8 | ファントムの皮膜 | なし | 4 | `HIGH_ALTITUDE`（**Y > 95**） |
| `ancient_elizer` | 古代魔法：エライザー（光移動） | PHOTON | 35 | 10 | ヒマワリ | `ancient_eios` (20) | 6 | `SHINING_SPOT`（明るさ≧14・光点間最大48m転移） |
| `ancient_galdin` | 古代魔法：ガルディン | LIGHTNING | 45 | 12 | 避雷針 | `ancient_eios` (25) | 7 | `THUNDERSTORM`（雷雨中） |
