# 全33種 魔法一覧・体感解放・研究机レシピ

[← Home に戻る](Home.md)

---

## 1. 直接体感による全知アンロック条件

研究机を使わなくても、以下の現象を身をもって体感することで対応する設計図が自動解放されます。

| 体感トリガー | 解放される魔法 |
| :--- | :--- |
| 初期状態（空気の日常体感） | `air_cutter`（エアカッター） |
| 雷撃ダメージを受ける | `lightning_bolt`, `plasma_arc`, `ancient_galdin` |
| 炎・溶岩ダメージを受ける | `fireball` |
| 凍結ダメージ / 雨・水中に居る | `ice_lance`, `ancient_shaving` |
| 爆発ダメージを受ける | `detonation` |
| 落下ダメージを受ける | `teleport`, `spatial_movement` |
| ウィザー／魔法系ダメージを受ける | `dark_erosion`, `mental_intrusion` |
| 日中に空の下にいる（高光度≧14でエライザー） | `photon_output`, `ancient_elizer` |
| 高度 Y > 140 に到達する | `ancient_eios` |
| 地下（Y < 40 かつ空光 0）に潜る | `dark_erosion` |

---

## 2. 全知研究机（Research Desk GUI）の仕組み

* **右クリックで専用GUIを開放（`ResearchDeskScreen`）**: 解放済み・研究可能・前提未達の全設計図を系統別に一覧表示し、必要な**触媒アイテム・前提魔法・経験値レベル・環境／次元条件**を確認できます。
* **ワンクリック理論習得**: 条件と触媒・経験値レベルを満たしていれば、GUI 内の「研究」ボタン（または対応触媒を持って右クリック）で設計図を習得できます。

---

## 3. 全33種 魔法データベース

### A. 現代魔法・特殊系統（16種）

| ID | 名称 | 属性 | 消費(Mg) | 詠唱(tick) | 研究触媒 | 前提魔法(必要熟練) | 必要Lv | 特徴・備考 |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| `air_cutter` | エアカッター | WIND | 25 | 6 | 初期解放 | なし | 0 | 風の刃＋ノックバック |
| `fireball` | ファイアボール | FIRE | 45 | 10 | ブレイズパウダー | `air_cutter` (0) | 2 | 火炎弾投射 |
| `ice_lance` | アイスランス | ICE | 45 | 10 | 氷塊 | `air_cutter` (0) | 2 | 凍結＋鈍足付与 |
| `earth_wall` | アースウォール | EARTH | 55 | 12 | 深層岩 | `air_cutter` (0) | 2 | 前方に石壁生成 |
| `lightning_bolt` | ライトニングボルト | LIGHTNING | 70 | 12 | 銅インゴット | `air_cutter` (10) | 3 | 対象座標へ落雷 |
| `plasma_arc` | プラズマアーク | PLASMA | 95 | 15 | レッドストーン | `lightning_bolt` (20) | 5 | 高威力雷撃。**副次効果OFFで着火停止** |
| `detonation` | 爆破 | DETONATION | 110 | 14 | 火薬 | `fireball` (20) | 5 | 爆破。**副次効果OFFで地形保護** |
| `dark_erosion` | 暗黒魔法・侵食 | DARK | 80 | 12 | 石炭 | `air_cutter` (15) | 4 | 物理系列。衰弱ダメージ |
| `dark_assimilation` | 暗黒魔法・精神同化 | MENTAL | 95 | 16 | エンダーパール | `dark_erosion` (25) | 6 | 精神系列。行動阻害・触手好相性 |
| `mental_intrusion` | 精神干渉 | MENTAL | 75 | 14 | 発酵したクモの目 | `dark_erosion` (20) | 5 | 精神デバフ・弱体化 |
| `sonic_wave` | 音響波 | SOUND | 55 | 8 | アメジストの欠片 | `air_cutter` (10) | 3 | 周囲への音波衝撃＋吹飛ばし |
| `kotodama_bind` | 言霊拘束 | MENTAL | 85 | 14 | 紙 | `sonic_wave` (20) | 5 | 言霊による強制拘束 |
| `anti_magic` | アンチマジック | QUANTUM | 60 | 4 | ラピスラズリ | `photon_output` (15) | 4 | 相手の詠唱＆ゾーン強制中断 |
| `clear_magic` | クリア魔法 | QUANTUM | 70 | 8 | ネザークォーツ | `anti_magic` (15) | 5 | 魔法陣の概念消去・精神デバフ浄化 |
| `ataraxia_trigger` | トリガー：アタラクシア | PHOTON | 130 | 16 | ネザースター | `light_explosion` (40) | 12 | 自律駆動光域を展開（パッシブ可） |
| `scale_stop` | スケール：ストップ | TIME | 220 | 18 | エコーシャード | `slow` (45)＋**アンロッカー** | 15 | 範囲内の時間を極限停止 |

### B. シローネの光子・相対論魔法（10種）

| ID | 名称 | 属性 | 消費(Mg) | 詠唱(tick) | 研究触媒 | 前提魔法(必要熟練) | 必要Lv | 特徴・備考 |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| `photon_output` | フォトンアウトプット | PHOTON | 20 | 4 | グロウストーンダスト | `air_cutter` (0) | 2 | 低コストの高速光弾（攻撃型で連射） |
| `photon_cannon` | フォトンキャノン | PHOTON | 120 | 14 | ダイヤモンド | `photon_output` (25) | 7 | 光→質量変換。着弾時衝撃波＋破壊（OFF可） |
| `laser_pulse_cannon` | レーザーパルスキャノン | PHOTON | 145 | 16 | ネザークォーツ鉱石 | `photon_cannon` (30) | 9 | 質量→エネルギー変換。無敵時間貫通の高DPS光線 |
| `light_explosion` | ライトエクスプロージョン | PHOTON | 140 | 12 | 金インゴット | `photon_output` (25) | 6 | 黄金ドーム反復切断（パッシブで弾反射） |
| `shining_chain` | シャイニングチェーン | PHOTON | 85 | 10 | 鎖 | `photon_output` (20) | 6 | 光造形エンティティで対象を完全拘束 |
| `teleport` | テレポート | PHOTON | 65 | 5 | エンダーパール | `photon_output` (20) | 5 | 光速移動＋**到着時慣性リセット**（落下ダメ0） |
| `patrol` | パトロール | PHOTON | 90 | 6 | 羽根 | `teleport` (25) | 6 | 曲線を描く連続高機動跳躍＋黄金残像 |
| `rainbow_drop` | レインボードロップ | PHOTON | 105 | 6 | プリズマリンの欠片 | `patrol` (25) | 7 | 3段ジグザグの予測不能立体機動 |
| `spatial_movement` | 空間移動 | PHOTON | 135 | 12 | コーラスフルーツ | `teleport` (35) | 8 | 障害物を透過する長距離跳躍 |
| `slow` | スロー（相対論的遅延） | TIME | 160 | 14 | 時計 | `photon_cannon` (35) | 10 | ゾーン内の敵・投射物を `0.25×` 減速（パッシブ可） |

### C. 天国ノル族の古代魔法（7種）

※研究には**天国ディメンション到達**または**自然精霊との契約**が必要です。

| ID | 名称 | 属性 | 消費(Mg) | 詠唱(tick) | 研究触媒 | 必須環境条件（精霊契約で代用可） |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| `ancient_peri` | 古代魔法：ペリ | SOUND | 18 | 6 | 音符ブロック | `OPEN_AIR`（空が見える場所） |
| `ancient_oprika` | 古代魔法：オプリカ | EARTH | 22 | 8 | オークの苗木 | `FOREST`（周囲に葉ブロック） |
| `ancient_shaving` | 古代魔法：シェイビング | ICE | 24 | 8 | 海洋の心 | `WATER`（水辺・水中・雨） |
| `ancient_olhiri` | 古代魔法：オルヒリ | LIGHT | 26 | 10 | きらめくスイカの薄切り | `DAYLIGHT`（日中かつ空下） |
| `ancient_eios` | 古代魔法：エイオス | WIND | 24 | 8 | ファントムの皮膜 | `HIGH_ALTITUDE`（**Y≧96**） |
| `ancient_elizer` | 古代魔法：エライザー | PHOTON | 35 | 10 | ヒマワリ | `SHINING_SPOT`（**ブロック付近の明るさ≧14**） |
| `ancient_galdin` | 古代魔法：ガルディン | LIGHTNING | 45 | 12 | 避雷針 | `THUNDERSTORM`（雷雨中） |
