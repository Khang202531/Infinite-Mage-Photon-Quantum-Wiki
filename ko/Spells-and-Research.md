🌐 [English](../Spells-and-Research.md) | **한국어 (Korean)** | [日本語 (Japanese)](../ja/Spells-and-Research.md)

# 전 35종 마법 목록 · 체감 해금 · 연구대 레시피

[← Home 으로 돌아가기](Home.md)

---

## 1. 직접 체감에 의한 전지 해금 조건

`OmniscienceExperientialListener` 기준 실제 체감 해금 목록입니다.

| 체감 트리거 | 해금되는 마법 |
| :--- | :--- |
| 초기 상태 (공기 체감) | `air_cutter` (에어 커터) |
| 번개 피해 | `lightning_bolt` (연소 중이거나 `fireball` 해금 시 **`plasma_arc`** 동시 해금) |
| 화염/용암 피해 | `fireball` (뇌우 중 `lightning_bolt` 해금 시 **`plasma_arc`** 동시 해금) |
| 동결 피해 | `ice_lance` |
| 폭발 피해 | `detonation` |
| 위더/마법 피해 | `dark_erosion` |
| 낮 하늘 아래서 **발광석 가루 또는 망원경** 보유 | `photon_output` |
| 지하(`Y < 40`, 하늘광 `0`) 진입 | `dark_erosion` |

---

## 2. 전지 연구대 (Research Desk GUI)

* **우클릭으로 전용 GUI(`ResearchDeskScreen`)**: 계통별 해금 여부, 촉매, 선행 마법, 경험치 비용, 천국/정령 조건을 표시합니다.
* **공인 대마법사 25% 할인**: **공인 대마법사 라이선스(3급 이상)** 소지 시 필요 경험치 레벨이 **25% 할인**됩니다.
* **노르족 고대 마법 독립 트리**: 현대 마법 선행 조건이 전혀 없으며, **천국 차원 방문** 또는 **자연 정령 계약**으로 열립니다.

---

## 3. 전 35종 마법 데이터베이스

### A. 현대 마법 · 특수 계통 (18종)

| ID | 명칭 | 속성 | 비용(Mg) | 영창(t) | 연구 촉매 | 선행 마법(숙련) | Lv | 비고 |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| `air_cutter` | 에어 커터 (바람) | WIND | 25 | 6 | 기본 해금 | 없음 | 0 | 바람 칼날 + 넉백 |
| `fireball` | 파이어볼 | FIRE | 45 | 10 | 블레이즈 가루 | `air_cutter` (0) | 2 | 화염탄 투사 |
| `ice_lance` | 아이스 랜스 | ICE | 45 | 10 | 꽁꽁 언 얼음 | `air_cutter` (0) | 2 | 동결 + 구속 |
| `earth_wall` | 어스 월 | EARTH | 55 | 12 | 심층암 | `air_cutter` (0) | 2 | 임시 전용 장벽 |
| `lightning_bolt` | 라이트닝 볼트 | LIGHTNING | 70 | 12 | 구리 주괴 | `air_cutter` (10) | 3 | 대상 좌표 낙뢰 |
| `plasma_arc` | 플라즈마 아크 | PLASMA | 95 | 15 | 레드스톤 | `lightning_bolt` (20) | 5 | **부차 효과 OFF 시 착화 정지** |
| `detonation` | 폭파 (데토네이션) | DETONATION | 110 | 14 | 화약 | `fireball` (20) | 5 | **부차 효과 OFF 시 지형 보호** |
| `dark_erosion` | 암흑 마법·침식 | DARK | 80 | 12 | 석탄 | `air_cutter` (15) | 4 | 물리 계열. 쇠약 피해 |
| `dark_assimilation` | 암흑 마법·정신 동화 | MENTAL | 95 | 16 | **영혼 모래** | `dark_erosion` (25) | 6 | 정신 계열. 촉수 링크 호궁합 |
| `abyss_nova` | 어비스 노바 | ABYSS | 115 | 14 | 메아리 조각 | `dark_erosion` (30) | 7 | 어비스 계통. 기억 공허 폭발 |
| `abyss_memory` | 어비스 메모리 | ABYSS | 90 | 12 | 자수정 군집 | `dark_erosion` (25) | 6 | 어비스 계통. 어둠/혼란 |
| `mental_intrusion` | 정신 간섭 | MENTAL | 75 | 14 | 발효된 거미 눈 | `dark_erosion` (20) | 5 | 정신 디버프/약화 |
| `sonic_wave` | 음향파 | SOUND | 55 | 8 | 자수정 조각 | `air_cutter` (10) | 3 | 주변 음파 충격/밀치기 |
| `kotodama_bind` | 언령 구속 | MENTAL | 85 | 14 | 종이 | `sonic_wave` (20) | 5 | 언령 강제 구속 |
| `anti_magic` | 안티 매직 | QUANTUM | 60 | 4 | 청금석 | `photon_output` (15) | 4 | 영창/존 강제 차단(PvP 대응) |
| `clear_magic` | 클리어 마법 | QUANTUM | 70 | 8 | 네더 석영 | `anti_magic` (15) | 5 | 마법진 개념 소거 · 정신 정화 |
| `ataraxia_trigger` | 트리거: 아타락시아 | PHOTON | 130 | 16 | 네더의 별 | `light_explosion` (40) | 12 | 자율 증폭 광역(패시브 가능) |
| `scale_stop` | 스케일: 스톱 | TIME | 220 | 18 | 메아리 조각 | `slow` (45) + **언로커** | 15 | 범위 내 극한 시간 정지 |

### B. 시로네의 광자 · 상대론 마법 (10종)

| ID | 명칭 | 속성 | 비용(Mg) | 영창(t) | 연구 촉매 | 선행 마법(숙련) | Lv | 비고 |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| `photon_output` | 포톤 아웃풋 | PHOTON | 20 | 4 | 발광석 가루 | `air_cutter` (0) | 2 | 저비용 집속 광탄 |
| `photon_cannon` | 포톤 캐논 | PHOTON | 120 | 14 | 다이아몬드 | `photon_output` (25) | 7 | 빛→질량($E=mc^2$ 속도 보너스). 지형 토글 |
| `laser_pulse_cannon` | 레이저 펄스 캐논 | PHOTON | 145 | 16 | **석영 블록** | `photon_cannon` (30) | 9 | 질량→에너지(방어구 비례 보너스) |
| `light_explosion` | 라이트 익스플로전 | PHOTON | 140 | 12 | 금 주괴 | `photon_output` (25) | 6 | 황금 돔 반복 절단(패시브 반사) |
| `shining_chain` | 샤이닝 체인 | PHOTON | 85 | 10 | 사슬 | `photon_output` (20) | 6 | 3D 광조형 엔티티로 구속 |
| `teleport` | 순간 이동 (텔레포트) | PHOTON | 65 | 5 | 엔더 진주 | `photon_output` (20) | 5 | 관성 초기화(용암/공허 안전 판정) |
| `patrol` | 패트롤 | PHOTON | 90 | 6 | 깃털 | `teleport` (25) | 6 | 곡선 고기동 연속 도약 |
| `rainbow_drop` | 레인보우 드롭 | PHOTON | 105 | 6 | 프리즈머린 조각 | `patrol` (25) | 7 | 3단 지그재그 입체 기동 |
| `spatial_movement` | 공간 이동 | PHOTON | 135 | 12 | 후렴과 | `teleport` (35) | 8 | 장애물 투과 장거리 도약 |
| `slow` | 슬로우 (상대론적 지연) | TIME | 160 | 14 | 시계 | `photon_cannon` (35) | 10 | 국소 시간 배율(클라 동기화 · TPS 유지) |

### C. 천국 노르족 고대 마법 (7종 · 독립 트리)

*현대 마법 선행 조건 불필요. **천국 차원 체류** 또는 **자연 정령 계약**으로 연구 가능.*

| ID | 명칭 | 속성 | 비용(Mg) | 영창(t) | 연구 촉매 | 선행 마법(숙련) | Lv | 필수 환경 (정령 계약 대체 가능) |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| `ancient_peri` | 고대 마법: 페리 (소리) | SOUND | 18 | 6 | 소리 블록 | 없음 | 3 | `OPEN_AIR` (하늘이 보이는 곳) |
| `ancient_oprika` | 고대 마법: 오프리카 (숲) | EARTH | 22 | 8 | 참나무 묘목 | 없음 | 3 | `FOREST` (주변 나뭇잎) |
| `ancient_shaving` | 고대 마법: 쉐이빙 (얼음) | ICE | 24 | 8 | **프리즈머린 수정** | `ancient_oprika` (15) | 4 | `WATER` (물가/수중/비) |
| `ancient_olhiri` | 고대 마법: 오르히리 (물 치유) | WATER | 26 | 10 | 반짝이는 수박 조각 | 없음 | 4 | `WATER` (물 치유 + 정화) |
| `ancient_eios` | 고대 마법: 에이오스 (바람) | WIND | 24 | 8 | 팬텀 막 | 없음 | 4 | `HIGH_ALTITUDE` (**Y > 95**) |
| `ancient_elizer` | 고대 마법: 엘라이저 (빛 이동) | PHOTON | 35 | 10 | 해바라기 | `ancient_eios` (20) | 6 | `SHINING_SPOT` (밝기 ≥14 · 최대 48m 광점 이동) |
| `ancient_galdin` | 고대 마법: 갈딘 (번개) | LIGHTNING | 45 | 12 | 피뢰침 | `ancient_eios` (25) | 7 | `THUNDERSTORM` (뇌우 중) |
