🌐 [English](../Modpack-and-Commands.md) | **한국어 (Korean)** | [日本語 (Japanese)](../ja/Modpack-and-Commands.md)

# 모드팩 호환 · 설정 · 명령어

[← Home 으로 돌아가기](Home.md)

---

## 1. 모드팩 호환성

* **공통 태그(`#c:*`)**: 전 **15종 레시피**(`data/infinitemage/recipe/`)가 NeoForge 공통 태그를 사용합니다.
* **Mixin 구성**: 총 **7개** — 공통 4(`LivingEntityTimeMixin`, `ProjectileTimeMixin`, `ServerLevelTimeMixin`, `ServerGamePacketListenerImplAccessor`) + 클라이언트 전용 3(`ClientLevelTimeMixin`, `PlayerModelCastMixin`, `TimePrisonAudioMixin`). 고빈도 상태·공개 시각·시간 배율·VFX는 압축 차분 페이로드(프로토콜 v4)와 `VfxBroadcastAggregator`로 동기화합니다.
* **Fabulous! / Iris 호환 & 성능**: `VfxRenderTypes`는 `TRANSLUCENT_TARGET`을 사용하며 **6종 GLSL 코어 셰이더**(`photon_core`, `energy_beam`, `space_distortion`, `shockwave_ring`, `slash_ribbon`, `magic_circle_holo`)는 Iris/Oculus 환경에서 자동 폴백합니다.

---

## 2. 설정 레퍼런스

### 서버 설정 (`world/serverconfig/infinitemage-server.toml`)

| 항목 | 기본값 | 범위 | 설명 |
| :--- | :---: | :---: | :--- |
| `enableModernMagic` | `true` | bool | 현대/광자 마법 활성화 |
| `enableSchema` | `true` | bool | 6단계 스키마 활성화 |
| `enableAncientMagic` | `true` | bool | 고대 마법·정령·요정·엘릭서 활성화 |
| `enableIrregularFormulas` | `true` | bool | 규격 외 식 활성화 |
| `enableImmortalFunction` | `true` | bool | 이모탈 펑션 활성화 |
| `enableLawsAndHalo` | `true` | bool | 율법·사법 광륜·화신술 활성화 |
| `enableUnderworldAndTimePrison` | `true` | bool | 마계·0.666초 시옥 활성화 |
| `maxSniperRangeBlocks` | `256` | 32~500 | `SNIPER_LINE` 최대 사거리(블록) |
| `magicleRegenPerTick` | `2.0` | 0.1~100.0 | tick당 기본 마지클 자연 회복 |
| `globalSpellDamageMultiplier` | `1.0` | 0.1~5.0 | 전체 마법 피해 배율 |
| `maxSpellPowerMultiplier` | `3.5` | 1.0~6.0 | 합성 마법 위력 배율 상한 |
| `maxDamageReductionCap` | `0.65` | 0.25~0.80 | 합산 피해 경감 상한 |
| `maxActiveCompanions` | `2` | 1~6 | 동시 동행 캐릭터 상한 |
| `allowTerrainDestruction` | `true` | bool | 파괴계 마법 지형 파괴 허용 |
| `autoOpenZoneOnCast` | `true` | bool | 미전개 영창 시 자동 존 전개(+3 tick 페널티) |
| `enableNaturalSpiritSpots` | `true` | bool | 자연 정령 스폿 생성 허용 |
| `enableOverworldLandmarks` | `true` | bool | 표준 `ArcaneLandmarkStructure` 구조물 생성 허용 |

### 클라이언트 설정 (`config/infinitemage-client.toml`)

| 항목 | 기본값 | 설명 |
| :--- | :---: | :--- |
| `enableHud` | `true` | 상태 HUD 표시 |
| `hideIdleHud` | `true` | 대기 시 HUD 완전 숨김 |
| `compactIdleHud` | `true` | 대기 시 1줄 슬림 필 축소 |
| `hudOffsetX` / `hudOffsetY` | `8` / `8` | HUD X/Y 오프셋 |
| `hudScale` | `1.0` | HUD 스케일(`0.5~2.0`) |
| `enableTranslucentZoneFaces` | `true` | 반투명 존 면만 토글(선분 폴백 유지) |
| `enableSniperZoom` | `true` | 스나이퍼 FOV 줌 |
| `vfxIntensity` | `1.0` | 3D VFX 밀도 배율(**`0.0~2.0`**) |
| `enableCameraShake` | `true` | 카메라 셰이크 |
| `enableScreenFlash` | `true` | 섬광·집중선·림 점멸·FOV 펀치 |
| `vfxQuality` | `HIGH` | 밀도 프리셋(`LOW`/`MEDIUM`/`HIGH`/`ULTRA`) |
| `enableCustomShaders` | `true` | 커스텀 GLSL 셰이더(Iris/Oculus 자동 해제) |
| `enableFirstPersonHandVfx` | `true` | 1인칭 시전 포즈 & 손바닥 VFX |
| `enableThirdPersonPoses` | `true` | 3인칭 및 멀티플레이 영창 포즈 |
| `enableEyeGlow` | `true` | 영창·초월 시 발광 눈동자 |
| `enableTimePrisonAudioDuck` | `true` | 시옥 중 환경음 더킹 |
| `enableScreenDistortion` | `true` | 글레어·스코프·시옥 오버레이 |
| `enableAdaptiveVfxBudget` | `true` | 적응형 VFX 프레임 보호 가버너 |
| `adaptiveTargetFps` | `60` | 가버너 목표 FPS(`30~240`) |
| `enableVfxBloomHalo` | `true` | 광자 코어 아우터 블룸 할로 |

---

## 3. 데이터팩 / KubeJS 호환 태그

* `#infinitemage:time_slow_immune` (`entity_type`): 슬로우 면역(`ender_dragon`, `wither`, `warden`, `infinitemage:archangel`, `infinitemage:underworld_commander`, `infinitemage:abyss_sentinel`)
* `#infinitemage:mental_immune` (`entity_type`): 정신/언령 구속 면역(`ender_dragon`, `wither`, `infinitemage:archangel`, `infinitemage:underworld_commander`, `infinitemage:abyss_sentinel`)
* `#infinitemage:restrictor_immune` (`block`): 제한기 예외 블록

---

## 4. 관리자 · 테스트 명령어 (`/im` · OP 레벨 2)

| 명령어 | 효과 |
| :--- | :--- |
| `/im unlock all [target]` / `/im unlock <spell>` | 전지 설계도 해금 |
| `/im magicle <amount> [target]` | 현재/최대 마지클 설정(`100~100000`) |
| `/im zone <diameter>` | 스피릿 존 직경 설정(`4~60m`) |
| `/im assimilation <LIGHTNING\|FIRE\|LIGHT\|NONE>` | 마력 동화 속성 설정 |
| `/im law <FIRE\|WATER\|LIGHT\|DARK\|TIME\|TIME_FAST\|TIME_SLOW> <delta>` | 청크 율법 균형 개변 |
| `/im hiddencode <MELKIDU_NULLIFY\|LAW_INVERT\|PHOTON_AMPLIFY\|NONE>` | 히든 코드 적용 |
| `/im immortal` | 이모탈 펑션 전환 |
| `/im sense <1..11>` | 초감각 단계 해금 |
| `/im trauma_heal` | 트라우마 치료 및 규격 외 식 치환 |
| `/im halo <CONCEPT>` | 사법 광륜 근원 개념 설정/전환 |
| `/im incarnation <DOMINION_OF_ORIGIN\|EARTHBOUND_SPIRIT\|VANISHING\|ANGEL_PUNISHMENT>` | 화신술 직접 발동 |
| `/im underworld [target]` | 현재 청크 마계 오버레이 전개 |
| `/im timeprison <1..12>` | 시옥 12코드(`1~12`) 설정 및 0.666초 시옥 발동 |
| `/im schema <0..5> <NODE>` | 스키마 슬롯 노드 배치 |
| `/im exam` | 공인 시험 시작 |
| `/im license [target]` | 미소지 시 공인 라이선스 재발급 |
| `/im fairy <CONCEPT>` | 제4천의 요정 개념 설정 |
| `/im dim <dreamo\|under_coder\|the_abyss\|heaven\|hell\|overworld>` | 차원 이동 |
| `/im summon <characterId>` | 원작 캐릭터(**20명**) 소환 |
