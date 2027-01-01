---
name: scouter-overlay
description: 모비스카우터(PC · Android 전투 분석 앱)의 새 오버레이 타이머·배치·크기·막대 열 수·줄 순서·표시 이름·조건 규칙·화면 알림·효과음·커스텀 아이콘과 보스 처치 연출 테마를 말로 세팅하고 관리한다. "석궁사수 오버레이 맞춰줘", "막대 4개 한 줄로 정렬해줘", "침식 100 넘으면 빨갛게", "보스 체력 바 숨겨줘", "처치 연출 심해 테마 만들어줘" 같은 말에 쓴다. 모비라이프 MCP 의 scouter_overlay_get · scouter_overlay_set · scouter_overlay_preset · scouter_custom_icon_save · scouter_custom_sound_save · scouter_finale_theme_save 를 쓴다.
---

# 스카우터 오버레이 · 처치 연출 세팅

모비스카우터 계정에 저장된 설정을 바꾸면 연결된 **PC · Android 스카우터**에 15초 이내로 자동 반영된다.

## 기본 절차

1. **먼저 현재 설정과 가능한 타이머 이름 확인**: `scouter_overlay_get(job=...)` 으로 지금 켜진 타이머 · 배치 · `available` 목록을 읽는다. 직업을 모르면 `job` 을 비워 설정이 있는 직업 목록을 먼저 본다.
2. **이름 추측 금지**: 반드시 `available` 에 있는 이름(또는 `초기화`, `전투 타이머`, `DPS`, `발동률`)을 사용한다. 오염은 별도 항목이 아니라 **`침식 · 오염`** 하나로 침식 중첩과 오염 남은 시간·중첩이 함께 표시된다.
3. **최소 변경 · 요약 보고**: `scouter_overlay_set` 은 넘긴 필드만 바꾸고 나머지는 유지한다. 적용 후 무엇을 어떻게 바꿨는지 짧게 정리해 준다.

## 자주 쓰는 설정 축

- **모양·배치**: `timers[].style` (`카드` · `막대` · `아이콘` · `끔`), `timers[].slot` (다중 자리 `1~4`), `look.slots` (자리별 `layout` · `direction` · `barCols` · `spot`), `look.barCols` (가로 정렬 막대 열 수: `2~6`, `0`=한 줄에 모두, `null`=자동), `look.rowOrder` (`['카드', '막대', '아이콘']` 위→아래 줄 순서), `look.size` · `look.bossSize` (`0.5~1.5`, 50%~150%), `look.theme` (`compact` · `basic` · `arcade` · `off` 보스 숨김).
- **타이머 세부**: `timers[].label` (표시 별칭 최대 24자), `timers[].big` (`stack`/`time`), `timers[].rules` (중첩·남은 시간 조건 색상·라벨·아이콘·효과음 최대 4개), `timers[].flash` (화면 가장자리 알림 `rays`/`vignette`, `active`/`on`/`ready`), `show_mode` (`always`/`combat`), `night` (영원한 밤 착용 여부).
- **구성·커스텀 자산**: 직업별 여러 구성(레이드용·사냥용)은 `scouter_overlay_preset`, 커스텀 아이콘(SVG/이미지)은 `scouter_custom_icon_save`, 커스텀 효과음(신스 음표 합성/오디오)은 `scouter_custom_sound_save`, 보스 처치 연출 테마는 `scouter_finale_theme_save` 를 쓴다.

## 주의

- 구성 삭제(`scouter_overlay_preset(action="delete")`)나 기존 설정을 크게 덮어쓸 때는 사용자에게 먼저 확인한다.
- 직업에 맞춰 달라고 하면 그 직업의 핵심 버프·스킬 몇 개만 추려 깔끔하게 배치한다(전부 켜서 화면을 가리지 않는다).
