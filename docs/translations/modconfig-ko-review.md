# STFC Mod Config 번역 워크숍 — 한국어 수정분 (2026-12-10 · 2026-12-19 추가)

- 대상 사이트: https://dev.modconfig.pages.dev/translate/?lang=ko
- 기준(baseline): 2026-12-10 17:47(한국시간) 사이트에 실제 반영되어 있는 한국어 상태. 2026-12-19 05:30(한국시간)에 다시 확인한 사이트 상태도 같습니다(`791 strings`, `Needs translation 65`, `Changed 0`).
- 결과물: 2차 수정분 70건 + 2026-12-19 추가·수정 25건 = **95건**을 담은 변경분 JSON 1개 (사이트의 `Download JSON` 형식 그대로)
- 구성: workspace 미번역 26건 + 즉시 워프 용어 4건 + 후크→패치 40건 + (2026-12-19) `broughtToYouBy` 조사 수정 1건 + Armada→함대 13건 + 진영 명성 2건 + 배너·토스트 정리 9건

## 1. 요약

| 항목 | 결과 |
|---|---|
| 사이트 전체 문자열 | **791건** (Interface 664 · Configuration 90 · Temporal artifacts 37) — 2026-12-19 재확인 |
| 수정 전 `Needs translation` 배지 | 65건 = workspace 미번역 26건 + 단축키 표기·고유명사 39건 |
| 이번 수정 | **95건** (2차 70건 + 2026-12-19 추가 25건) |
| ├ `common:workspace.*` 미번역 채우기 | 26건 |
| ├ 즉시 워프 용어 통일(점프→워프) | 4건 |
| ├ 후크→패치 용어 통일 | 40건 |
| ├ (2026-12-19) `exportComments.broughtToYouBy` 조사 오류 해소 | 1건 |
| ├ (2026-12-19) Armada→함대 통일 | 13건 |
| ├ (2026-12-19) 진영 명성 통일 | 2건 |
| └ (2026-12-19) 배너·토스트 표기 일치 | 9건 |
| JSON `changedStrings` | 95 (`common` 79 + `config` 16) |
| 그 외 영문 잔여 | **0건** (한글 없는 39건은 모두 단축키 표기·변수·고유명사로 원문 유지 대상) |
| 변수(`{{...}}`) 누락·훼손 | **0건** |
| JSON 문법 오류 | **0건** |

## 2. 기준 상태 확인 (2026-12-10, 2026-12-19 재확인)

- 사이트 상단 카운터가 `791 strings`, `Needs translation 65`, `Changed 0`인 상태를 기준으로 삼았습니다.
- 1차(2026-12-09) 수정분은 이미 사이트에 반영되어 있습니다. 예: `dropdownOptionDescriptions.fleetLabelDetail.compact` = `항상 간략한 함대 레이블 표시`, `fields.graphics.zoom.description` = `행성계 화면의 최대 확대/축소 거리입니다…`, `dropdownOptionDescriptions.fleetLabelDetail.threshold` = `설정한 확대/축소 임계값에서…`, `exportComments.broughtToYouBy` = `…알파벳 {{letter}}과 숫자 {{number}}를 주제로 만들어졌습니다`, `fields.audio.alert_victory.description` = `선택적 알림음입니다. none으로 설정하면…`.
- 그래서 이번 JSON에는 1차 수정분을 다시 담지 않고, 오늘 사이트 값과 다른 항목만 담았습니다.
- 2026-12-19 05:30(한국시간) 재확인: 사이트는 여전히 `791 strings`, `Needs translation 65`, `Changed 0`이고, 2차 70건(아래 4~6절)은 아직 반영되지 않았습니다(`dropdownOptions.jump` = `점프`, `fields.audio.alert_victory.description` = `…토스트 배너 후크가 필요합니다` 그대로). 그래서 70건을 그대로 유지하고, 오늘 확인한 차이 25건을 더해 95건으로 늘렸습니다.

## 3. JSON 형식 (사이트 출력 실측)

사이트에서 항목을 수정한 뒤 `Download JSON`으로 받은 파일의 구조를 그대로 씁니다. 실제로 두 번 확인했습니다.

- 1회: `common:workspace.title`만 `설정`으로 수정 → `translations.common.workspace.title` 한 줄짜리 파일(335바이트)
- 2회: 4단계 키 `common:fields.ui.instant_warp_auto_jump.label` 수정 → `translations.common.fields.ui.instant_warp_auto_jump.label`로 중첩됨
- 두 테스트 수정은 모두 `Discard`로 되돌렸고, 사이트는 지금도 `Changed 0` 상태입니다.

```json
{
  "_meta": {
    "format": "stfc-mod-config-translation-diff",
    "version": 1,
    "locale": "ko",
    "language": "한국어",
    "baseLocale": "en",
    "generatedAt": "2026-12-10T08:49:18.791Z",
    "changedStrings": 70
  },
  "translations": {
    "common": {
      "workspace": { "title": "설정" },
      "fields": { "ui": { "instant_warp_auto_jump": { "label": "항상 즉시 워프" } } }
    }
  }
}
```

네임스페이스는 `common` / `config` / `temporal` 세 갈래이고, 이번 변경분은 모두 `common`에 속합니다.

## 4. `common:workspace.*` 미번역 26건 (새 번역)

`{{query}}`, `{{fileName}}` 변수는 원문 표기 그대로 두었고, 원문의 둥근 따옴표(`“ ”`)도 그대로 살렸습니다.

| # | 키 | 원문 | 새 번역 |
|---|---|---|---|
| 1 | `workspace.title` | Configuration | 설정 |
| 2 | `workspace.subtitle` | Configuration editor | 설정 편집기 |
| 3 | `workspace.unsaved` | Unsaved changes | 저장하지 않은 변경 사항 |
| 4 | `workspace.downloaded` | Downloaded | 다운로드됨 |
| 5 | `workspace.ready` | Ready | 준비됨 |
| 6 | `workspace.more` | More configuration actions | 설정 작업 더 보기 |
| 7 | `workspace.viewToml` | View TOML | TOML 보기 |
| 8 | `workspace.exportOptions` | Export options | 내보내기 옵션 |
| 9 | `workspace.restoreDefaults` | Restore defaults | 기본값 복원 |
| 10 | `workspace.confirmReset` | Restore all settings to defaults? Save to apply these changes to your file. | 모든 설정을 기본값으로 복원할까요? 이 변경 사항을 파일에 적용하려면 저장하세요. |
| 11 | `workspace.invalidToml` | Invalid TOML. Check the configuration and try again. Your settings have not been changed. | TOML이 올바르지 않습니다. 설정을 확인한 뒤 다시 시도하세요. 설정은 변경되지 않았습니다. |
| 12 | `workspace.readError` | The file could not be read. Please try again. | 파일을 읽을 수 없습니다. 다시 시도하세요. |
| 13 | `workspace.discard` | Discard your unsaved changes and load this configuration? | 저장하지 않은 변경 사항을 버리고 이 설정을 불러올까요? |
| 14 | `workspace.sentToLauncher` | Configuration sent to the launcher for saving. | 설정을 저장하기 위해 런처로 보냈습니다. |
| 15 | `workspace.close` | Close | 닫기 |
| 16 | `workspace.applyToml` | Load this TOML | 이 TOML 불러오기 |
| 17 | `workspace.refreshToml` | Refresh from settings | 설정에서 새로 고침 |
| 18 | `workspace.search` | Search settings… | 설정 검색… |
| 19 | `workspace.categories` | Settings categories | 설정 분류 |
| 20 | `workspace.searchResults` | Settings matching “{{query}}” | “{{query}}”와 일치하는 설정 |
| 21 | `workspace.noResults` | No settings match “{{query}}”. | “{{query}}”와 일치하는 설정이 없습니다. |
| 22 | `workspace.saved` | Saved | 저장됨 |
| 23 | `workspace.savedToFile` | Saved to {{fileName}}. | {{fileName}}에 저장했습니다. |
| 24 | `workspace.directSave` | Save updates this file directly. | 저장하면 이 파일이 바로 업데이트됩니다. |
| 25 | `workspace.downloadSave` | Save downloads a copy. Load with file access to save directly where supported. | 저장하면 사본을 다운로드합니다. 파일 접근으로 불러오면 지원되는 환경에서 바로 저장할 수 있습니다. |
| 26 | `workspace.writeError` | The file could not be saved. Check the browser's file permission and try again. Your edits are still here. | 파일을 저장할 수 없습니다. 브라우저의 파일 권한을 확인한 뒤 다시 시도하세요. 편집 내용은 그대로 남아 있습니다. |

## 5. 즉시 워프 용어 통일 4건

게임 공식 한국어 표기가 `즉시 워프`이므로, `점프`로 남아 있던 4건을 모두 `즉시 워프` 계열로 맞췄습니다.

| # | 키 | 원문 | 수정 전 | 수정 후 |
|---|---|---|---|---|
| 1 | `dropdownOptions.jump` | Jump | 점프 | 즉시 워프 |
| 2 | `dropdownOptionDescriptions.instantWarp.jump` | Automatically choose instant jump | 즉시 점프 자동 선택 | 즉시 워프 자동 선택 |
| 3 | `fields.ui.instant_warp_auto_jump.label` | Always Instant Jump | 항상 즉시 점프 | 항상 즉시 워프 |
| 4 | `fields.ui.instant_warp_auto_jump.description` | Comma-separated ship hull names to always instant jump; use "*" for all ships or leave blank for none | 항상 즉시 점프할 함선 선체 이름을 쉼표로 구분하세요. 모든 함선에 적용하려면 "*", 사용하지 않으려면 비워 두세요. | 항상 즉시 워프할 함선 선체 이름을 쉼표로 구분하세요. 모든 함선에 적용하려면 "*", 사용하지 않으려면 비워 두세요. |

- `dropdownOptions.jump`는 설정값 목록에 그대로 노출되는 이름이라 `워프`가 아니라 `즉시 워프`로 적었습니다(같은 줄의 `dropdownOptions.warp`는 `워프`).
- `fields.ui.instant_warp_auto_warp`는 이미 `항상 일반 워프`라서 **건드리지 않았습니다**.
- 설정 파일에 실제로 기록되는 값(`none`, `warp`, `jump`)은 영문 키워드라 번역문 안에서도 그대로 인용했습니다. 해당 2건(`fields.shortcuts.toggle_instant_warp.description`, `fields.ui.auto_confirm_instant_warp.description`)은 수정 대상이 아닙니다.

## 6. 후크→패치 용어 통일 40건

`Patches` 섹션 이름이 이미 `패치`이고, 게임 쪽 `hooks`는 런타임에 동작을 덮어쓰는 패치라는 뜻이므로 `후크`를 `패치`로 통일했습니다. 한국어 조사도 함께 맞췄습니다(`후크가`→`패치가`, `후크를`→`패치를`).

| # | 키 | 원문 | 수정 전 | 수정 후 |
|---|---|---|---|---|
| 1 | `fields.audio.alert_victory.description` | Optional notification sound; none disables the alert. Requires Toast Banner Hooks. | 선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 후크가 필요합니다. | 선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 패치가 필요합니다. |
| 2 | `fields.audio.alert_defeat.description` | Optional notification sound; none disables the alert. Requires Toast Banner Hooks. | 선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 후크가 필요합니다. | 선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 패치가 필요합니다. |
| 3 | `fields.audio.alert_armada_created.description` | Optional notification sound; none disables the alert. Requires Toast Banner Hooks. | 선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 후크가 필요합니다. | 선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 패치가 필요합니다. |
| 4 | `fields.audio.alert_armada_battle_won.description` | Optional notification sound; none disables the alert. Requires Toast Banner Hooks. | 선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 후크가 필요합니다. | 선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 패치가 필요합니다. |
| 5 | `fields.audio.alert_armada_battle_lost.description` | Optional notification sound; none disables the alert. Requires Toast Banner Hooks. | 선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 후크가 필요합니다. | 선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 패치가 필요합니다. |
| 6 | `fields.patches.chattitledisplayhooks.label` | Chat Title Display Hooks | 채팅 칭호 표시 후크 | 채팅 칭호 표시 패치 |
| 7 | `fields.patches.chattitledisplayhooks.description` | Enable chat player-title visibility hooks. | 채팅의 플레이어 칭호 표시 후크를 활성화합니다. | 채팅의 플레이어 칭호 표시 패치를 활성화합니다. |
| 8 | `fields.patches.havenzoomhooks.label` | Haven Zoom Hooks | 헤이븐 확대/축소 후크 | 헤이븐 확대/축소 패치 |
| 9 | `fields.patches.havenzoomhooks.description` | Enable Haven zoom hooks. | 헤이븐 확대/축소 후크를 활성화합니다. | 헤이븐 확대/축소 패치를 활성화합니다. |
| 10 | `fields.patches.interiorzoomhooks.label` | Station Interior Zoom Hooks | 스테이션 내부 확대/축소 후크 | 스테이션 내부 확대/축소 패치 |
| 11 | `fields.patches.interiorzoomhooks.description` | Enable station-interior zoom hooks. | 스테이션 내부 확대/축소 후크를 활성화합니다. | 스테이션 내부 확대/축소 패치를 활성화합니다. |
| 12 | `fields.patches.actionqueuerecoveryhooks.label` | Action Queue Recovery Hooks | 동작 대기열 복구 후크 | 동작 대기열 복구 패치 |
| 13 | `fields.patches.queueaddressguardhooks.label` | Queue Address Guard Hooks | 대기열 주소 보호 후크 | 대기열 주소 보호 패치 |
| 14 | `fields.patches.thinqueueprotectionhooks.label` | Thin Queue Protection Hooks | 대기열 부족 보호 후크 | 대기열 부족 보호 패치 |
| 15 | `fields.patches.havenhistoryhooks.label` | Haven History Hooks | 헤이븐 기록 후크 | 헤이븐 기록 패치 |
| 16 | `fields.patches.havenhistoryhooks.description` | Enable Haven help-history ordering hooks. | 헤이븐 도움 기록 정렬 후크를 활성화합니다. | 헤이븐 도움 기록 정렬 패치를 활성화합니다. |
| 17 | `fields.patches.revealconfirmhooks.label` | Reveal Confirmation Hooks | 공개 확인 후크 | 공개 확인 패치 |
| 18 | `fields.patches.dailyfactionbulkclaimhooks.label` | Daily Faction Bulk Claim Hooks | 일일 진영 일괄 수령 후크 | 일일 진영 일괄 수령 패치 |
| 19 | `fields.patches.pinnedshiphooks.label` | Pinned Ship Hooks | 함선 고정 후크 | 함선 고정 패치 |
| 20 | `fields.patches.bufffixhooks.label` | Buff Fix Hooks | 버프 수정 후크 | 버프 수정 패치 |
| 21 | `fields.patches.freeresizehooks.label` | Free Resize Hooks | 자유 크기 조절 후크 | 자유 크기 조절 패치 |
| 22 | `fields.patches.hotkeyhooks.label` | Hotkey Hooks | 단축키 후크 | 단축키 패치 |
| 23 | `fields.patches.improveresponsivenesshooks.label` | Improve Responsiveness Hooks | 응답성 개선 후크 | 응답성 개선 패치 |
| 24 | `fields.patches.panhooks.label` | Pan Hooks | 화면 이동 후크 | 화면 이동 패치 |
| 25 | `fields.patches.toastbannerhooks.label` | Toast Banner Hooks | 토스트 배너 후크 | 토스트 배너 패치 |
| 26 | `fields.patches.uiscalehooks.label` | UI Scale Hooks | UI 배율 후크 | UI 배율 패치 |
| 27 | `fields.patches.zoomhooks.label` | Zoom Hooks | 확대/축소 후크 | 확대/축소 패치 |
| 28 | `fields.patches.loadingscreenhooks.label` | Loading Screen Hooks | 로딩 화면 후크 | 로딩 화면 패치 |
| 29 | `fields.patches.transitionscreenhooks.label` | Transition Screen Hooks | 전환 화면 후크 | 전환 화면 패치 |
| 30 | `fields.patches.giftsbulkclaimhooks.label` | Gifts Bulk Claim Hooks | 선물 일괄 수령 후크 | 선물 일괄 수령 패치 |
| 31 | `fields.patches.missionhudtweakshooks.label` | Mission HUD Tweaks Hooks | 임무 HUD 조정 후크 | 임무 HUD 조정 패치 |
| 32 | `fields.patches.galacticanomalytimerhooks.label` | Galactic Anomaly Timer Hooks | 은하계 이상 현상 타이머 후크 | 은하계 이상 현상 타이머 패치 |
| 33 | `fields.patches.loadingtiphooks.label` | Loading Tip Hooks | 로딩 팁 후크 | 로딩 팁 패치 |
| 34 | `fields.patches.doubleclickassignshiphooks.label` | Double-click Assign Ship Hooks | 두 번 클릭 함선 배정 후크 | 두 번 클릭 함선 배정 패치 |
| 35 | `fields.patches.forbiddentechconfirmhooks.label` | Forbidden Tech Confirm Hooks | 금지된 기술 확인 후크 | 금지된 기술 확인 패치 |
| 36 | `fields.patches.audioeventhooks.label` | Audio Event Hooks | 오디오 이벤트 후크 | 오디오 이벤트 패치 |
| 37 | `fields.patches.artifactexchangehooks.label` | Artifact Exchange Hooks | 유물 교환 후크 | 유물 교환 패치 |
| 38 | `fields.patches.cargoformathooks.label` | Cargo Format Hooks | 화물 형식 후크 | 화물 형식 패치 |
| 39 | `fields.patches.instantcargocounterhooks.label` | Instant Cargo Counter Hooks | 즉시 화물 집계 후크 | 즉시 화물 집계 패치 |
| 40 | `fields.patches.officersorthooks.label` | Officer Sort Hooks | 장교 정렬 후크 | 장교 정렬 패치 |

- 영문에 `hook(s)`가 들어간 항목은 사이트 전체에서 정확히 40건이었고, 한국어에 `후크`가 들어간 항목도 정확히 같은 40건이었습니다. 번역문에만 `후크`가 남은 항목이나 영어 설명만 있고 번역이 빠진 항목은 없었습니다.
- 별도 표기 `훅`은 0건이라 함께 손볼 항목이 없었습니다.
- `fields.audio.disabled_events`처럼 오디오 이벤트 이름(영문 식별자)을 그대로 받는 항목은 이번 변경 대상이 아니며 그대로 두었습니다.

## 7. 2026-12-19 추가 수정 25건

2026-12-19 05:30(한국시간) 사이트의 한국어 데이터를 페이지에서 바로 읽어 키 구조와 현재 값을 대조했습니다. 기존 70건에 아래 25건을 더했습니다.

### 7.1 `exportComments.broughtToYouBy` 조사 오류 1건

1차 수정분으로 사이트에 들어간 문장은 값에 따라 조사가 틀립니다(숫자 1 → `1를`, 0·3·6·7·8 → `를`, 모음으로 끝나는 알파벳 A·B·C 등 → `A과`). 조사가 붙지 않는 문장으로 바꿉니다.

| # | 키 | 원문 | 현재(사이트) | 새 번역 |
|---|---|---|---|---|
| 1 | `common:exportComments.broughtToYouBy` | Today's configuration file is brought to you by the letter {{letter}} and the number {{number}} | 오늘의 설정 파일은 알파벳 {{letter}}과 숫자 {{number}}를 주제로 만들어졌습니다 | **오늘의 설정 파일 주제: 알파벳 {{letter}}, 숫자 {{number}}** |

- 변수 `{{letter}}`, `{{number}}` 두 개를 원문과 같은 순서·이름으로 유지합니다.

### 7.2 Armada → `함대` 통일 13건

2026-12-19 결정: Armada는 `함대`로 씁니다(Scopely 한국어 도움말 Armadas 섹션 글 12건 중 11건이 `함대`, 상위 분류도 `동맹 & 함대`). 게임 모드 고유 이름 `오픈 아르마다`만 `아르마다`를 둡니다.

| # | 키 | 원문 | 현재(사이트) | 새 번역 | 비고 |
|---|---|---|---|---|---|
| 1 | `common:fields.audio.alert_armada_created.label` | Armada Created Alert | 아르마다 생성 알림 | **함대 생성 알림** | 기존 JSON의 같은 항목 `description`에 `label` 추가 |
| 2 | `common:fields.audio.alert_armada_battle_won.label` | Armada Victory Alert | 아르마다 승리 알림 | **함대 승리 알림** | 위와 같음 |
| 3 | `common:fields.audio.alert_armada_battle_lost.label` | Armada Defeat Alert | 아르마다 패배 알림 | **함대 패배 알림** | 위와 같음 |
| 4 | `common:fields.shortcuts.show_alliance_armada.label` | Show Alliance Armada | 동맹 아르마다 표시 | **동맹 함대 표시** | |
| 5 | `common:fields.shortcuts.show_alliance_armada.description` | Show Alliance Armada | 동맹 아르마다 표시 | **동맹 함대 표시** | |
| 6 | `common:fields.shortcuts.toggle_cargo_armada.label` | Toggle Armada cargo preview | 아르마다 화물 미리보기 전환 | **함대 화물 미리보기 전환** | |
| 7 | `common:fields.shortcuts.toggle_cargo_armada.description` | Whether to show armada cargo by default | 아르마다 화물을 기본으로 표시할지 전환합니다. | **함대 화물을 기본으로 표시할지 전환합니다.** | |
| 8 | `common:fields.ui.show_armada_cargo.label` | Show Armada Cargo | 아르마다 화물 표시 | **함대 화물 표시** | |
| 9 | `config:bannerTypes.ArmadaCreated` | Armada Created | 아르마다 생성 | **함대 생성** | |
| 10 | `config:bannerTypes.ArmadaCanceled` | Armada Canceled | 아르마다 취소 | **함대 취소** | |
| 11 | `config:bannerTypes.ArmadaIncomingAttack` | Incoming Armada Attack | 아르마다 공격 임박 | **함대 공격 임박** | 알림 제목도 맞춤(7.4) |
| 12 | `config:bannerTypes.ArmadaBattleWon` | Armada Battle Won | 아르마다 전투 승리 | **함대 승리** | `FleetBattle`(`함대 전투`)과 구분 |
| 13 | `config:bannerTypes.ArmadaBattleLost` | Armada Battle Lost | 아르마다 전투 패배 | **함대 패배** | |

### 7.3 진영 `명성` 통일 2건

2026-12-19 결정: 진영 레벨·평판 표기는 `명성`으로 통일합니다. 공식 도움말 `명성 기준점`이 모든 문장에서 `명성`을 쓰고 `평판`·`레벨`은 쓰지 않습니다. 원문 `Faction Level Up`/`Faction Level Down`을 옮긴 사이트 2건과 저장소 `src/mod/features/toasts.cc` 36·37행을 함께 맞췄습니다.

| # | 키 | 원문 | 현재(사이트) | 새 번역 |
|---|---|---|---|---|
| 1 | `config:bannerTypes.FactionLevelUp` | Faction Level Up | 진영 레벨 상승 | **진영 명성 상승** |
| 2 | `config:bannerTypes.FactionLevelDown` | Faction Level Down | 진영 레벨 하락 | **진영 명성 하락** |

### 7.4 배너·토스트 표기 일치 9건

설정 사이트의 `bannerTypes` 39건과 `src/mod/features/toasts.cc`의 알림 제목(`kTitles`)을 전수 대조했습니다. 사용자가 실제로 보는 알림 제목에 설정 사이트의 배너 이름을 맞추고, 원문에 더 충실한 사이트 표기는 알림 제목 쪽을 고쳤습니다. 39건 전체 표는 [`docs/TERMINOLOGY.md`](../TERMINOLOGY.md)의 "배너·토스트 이벤트 분류"에 있습니다.

| # | 키 | 원문 | 현재(사이트) | 새 번역 | 알림 제목(`toasts.cc`) |
|---|---|---|---|---|---|
| 1 | `config:bannerTypes.Standard` | Standard | 표준 | **알림** | 알림 |
| 2 | `config:bannerTypes.Event` | Event | 이벤트 | **이벤트 진행 상황** | 이벤트 진행 상황 (`Tournament`) |
| 3 | `config:bannerTypes.DiplomacyUpdated` | Diplomacy Updated | 외교 갱신 | **외교 관계 변경** | 외교 관계 변경 |
| 4 | `config:bannerTypes.JoinedTakeover` | Joined Takeover | 점령전 참가 | **영역 장악 참여** | 영역 장악 참여 |
| 5 | `config:bannerTypes.CompetitorJoinedTakeover` | Competitor Joined Takeover | 경쟁자 점령전 참가 | **경쟁 동맹 영역 장악 참여** | 경쟁 동맹 영역 장악 참여 |
| 6 | `config:bannerTypes.AbandonedTerritory` | Abandoned Territory | 영토 포기 | **영역 포기** | 영역 포기 |
| 7 | `config:bannerTypes.Achievement` | Achievement | 업적 | **업적 달성** | 업적 달성 |
| 8 | `config:bannerTypes.WarchestProgress` | Warchest Progress | 전쟁 상자 진행 상황 | **전리품 상자 진행 상황** | 전리품 상자 진행 상황 |
| 9 | `config:bannerTypes.WarchestFull` | Warchest Full | 전쟁 상자 가득 참 | **전리품 상자 가득 참** | 전리품 상자 가득 참 |

- `IncomingAttackFaction`·`ArmadaIncomingAttack`은 사이트의 `진영 공격 임박`·`함대 공격 임박`을 기준으로 삼고, 알림 제목(`진영 공격받는 중!`, `함대 공격받는 중!`)을 고쳤습니다.
- `ArenaTimeLeft`(`아레나 남은 시간`), `ChainedEventScored`(`연속 이벤트 득점`), `SurgeWarmUpEnded`(`서지 준비 종료`), `SurgeHostileGroupDefeated`(`서지 적 그룹 격파`), `SurgeTimeLeft`(`서지 남은 시간`)도 사이트 표기에 맞춰 알림 제목을 고쳤습니다.
- 전투 결과 4종(`Victory`, `ArmadaBattleWon`, `TakeoverVictory`, `AssaultVictory`)은 알림 제목에만 느낌표(`!`)가 붙고 배너 이름에는 붙이지 않습니다.
- 대조 결과 39건 중 35건이 글자까지 같고, 4건만 느낌표 하나 차이입니다.

### 7.5 저장소 동반 수정 (같은 커밋)

- `src/mod/features/toasts.cc`: 36·37행 `진영 평판 상승/하락` → `진영 명성 상승/하락`, 7.4의 알림 제목 7건.
- `docs/TERMINOLOGY.md`: Armada `함대` 결정과 `오픈 아르마다` 예외, Reputation `명성` 추가, `Kir'Shara` 고유 이름 표기, 배너·토스트 이벤트 분류 39건 표 추가.
- `docs/FEATURES.md` 101행, `docs/KEYMAPPING.md` 76·77행, `docs/configuration/example_community_patch_settings_ko.toml` 975행: `채광` → `채굴`(공식 도움말 "채굴 방법").
- `docs/configuration/example_community_patch_settings_ko.toml`: 10행 `Generated on` → `생성일`, 33·36·39·42·45행 `Toast Banner Hooks가 필요합니다` → `토스트 배너 패치가 필요합니다`, `Kir’Shara`(둥근 아포스트로피) 4건 → `Kir'Shara`(곧은 아포스트로피). 1,089행·설정 키 286개·BOM 없음·LF 줄바꿈 유지.
- `Kir'Shara` 공식 한국어 표기는 확인하지 못했습니다(스코플리 한국어 도움말 문서 `Kir'shara artifact`의 제목·본문이 영문). 그래서 저장소 문서·설정 예제는 원문 표기 `Kir'Shara`로 통일하고, 사이트의 `키르샤라` 6건은 다음 제출 때 맞출 후보로 남겼습니다.

## 8. 그 외 영문 잔여 점검 (791건 전수)

| 점검 | 결과 |
|---|---|
| 한글이 전혀 없는 항목 | 39건 — 단축키 표기 36건(`CTRL-1`, `SHIFT-F5`, `PGUP` 등) + `{{label}} {{alternative}}` + `STFC Community Mod` + `HUD`. 모두 원문 유지가 맞는 항목 |
| 영문 단어가 3개 이상 연속되는 문장 | 6건 — 모두 고유명사 `STFC Community Mod`가 들어간 문장 |
| 그 밖에 영문이 남은 항목 | 없음 (나머지는 게임 용어·설정값 키워드: `UI`, `HUD`, `true`/`false`, `none`/`warp`/`jump`, `ms`, `Escape`, `TOML`, `URL`, `Scopely`, `GitHub` 등 의도적으로 남기는 표기) |
| 미번역 배지 변화 | 65 → 39 (workspace 26건이 채워지면 남는 39건은 위 단축키·고유명사) |

## 9. 검증 결과

| 검증 항목 | 결과 |
|---|---|
| JSON 문법(`json` 파싱) | 통과 — 오류 0건 |
| 변경 건수 | 95건 (`_meta.changedStrings` = 95, 실제 잎 노드 95개: `common` 79 + `config` 16) |
| 키 중복 | 0건 |
| 95개 키 실재·현재 값 대조 | 2026-12-19 사이트 한국어 데이터에 95개 키 모두 존재, 현재 값과 다른 값임 — 불일치 0건 |
| `{{...}}` 변수 | 수정 95건 모두 원문과 동일 — 누락·훼손 0건 (변수 포함 항목: `workspace.searchResults`, `workspace.noResults`, `workspace.savedToFile`, `exportComments.broughtToYouBy`) |
| 원문 따옴표 `“ ”` | 유지 |
| 용어 잔여 | 수정 후 `후크` 0건, `점프` 0건, `아르마다` 0건, `평판` 0건 (설정값 키워드 `jump`는 유지) |
| 빈 번역·원문과 같은 값 | 0건 |
| 내부 경로·도구 이름 언급 | 0건 |

## 10. 다음 단계

- 이 파일(`modconfig-ko-fixes.json`)은 사이트가 내려주는 형식과 같습니다. 사이트에 항목별로 입력해 `Download JSON`을 받거나, 이 파일을 그대로 번역 담당자(한국어 Discord 채널, `netniV`)에게 전달하면 됩니다. 이 저장소 작업에서는 외부로 전송하지 않았습니다.
- 사이트에 95건이 반영되면 사이트에서 "내보내는 주석에 번역 사용"을 켜고 한국어 설정 예제 TOML을 다시 생성해 `example_community_patch_settings_ko.toml`을 교체합니다(머리말 11~19행 등 오래된 문구가 함께 새로워집니다).
- 다음 제출 후보: 사이트의 `키르샤라` 6건 → `Kir'Shara`(7.5 참고), 2026-11-12 생성 TOML과 사이트 문구 차이(`fields.graphics.default_system_zoom`, `fields.graphics.keyboard_zoom_speed` 등, 재생성으로 해결).
- 이번 95건은 이 폴더의 `modconfig-ko-fixes.json`에 보관되어 있고, 1차(2026-12-09) 수정분은 [`archive-2026-12-09/`](archive-2026-12-09/) 폴더에 있습니다.
