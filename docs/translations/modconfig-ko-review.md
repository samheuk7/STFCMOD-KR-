# STFC Mod Config 번역 워크숍 — 한국어 2차 수정분 (2026-12-10)

- 대상 사이트: https://dev.modconfig.pages.dev/translate/?lang=ko
- 기준(baseline): 2026-12-10 17:47(한국시간) 사이트에 실제 반영되어 있는 한국어 상태
- 결과물: 이번에 새로 추가·수정된 **70건**만 담은 변경분 JSON 1개 (사이트의 `Download JSON` 형식 그대로)
- 구성: workspace 미번역 26건 + 즉시 워프 용어 4건 + 후크→패치 40건

## 1. 요약

| 항목 | 결과 |
|---|---|
| 사이트 전체 문자열 | **791건** (Interface 664 · Configuration 90 · Temporal artifacts 37) |
| 수정 전 `Needs translation` 배지 | 65건 = workspace 미번역 26건 + 단축키 표기·고유명사 39건 |
| 이번 수정 | **70건** |
| ├ `common:workspace.*` 미번역 채우기 | 26건 |
| ├ 즉시 워프 용어 통일(점프→워프) | 4건 |
| └ 후크→패치 용어 통일 | 40건 |
| JSON `changedStrings` | 70 |
| 그 외 영문 잔여 | **0건** (한글 없는 39건은 모두 단축키 표기·변수·고유명사로 원문 유지 대상) |
| 변수(`{{...}}`) 누락·훼손 | **0건** |
| JSON 문법 오류 | **0건** |

## 2. 기준 상태 확인 (2026-12-10)

- 사이트 상단 카운터가 `791 strings`, `Needs translation 65`, `Changed 0`인 상태를 기준으로 삼았습니다.
- 1차(2026-12-09) 수정분은 이미 사이트에 반영되어 있습니다. 예: `dropdownOptionDescriptions.fleetLabelDetail.compact` = `항상 간략한 함대 레이블 표시`, `fields.graphics.zoom.description` = `행성계 화면의 최대 확대/축소 거리입니다…`, `dropdownOptionDescriptions.fleetLabelDetail.threshold` = `설정한 확대/축소 임계값에서…`, `exportComments.broughtToYouBy` = `…알파벳 {{letter}}과 숫자 {{number}}를 주제로 만들어졌습니다`, `fields.audio.alert_victory.description` = `선택적 알림음입니다. none으로 설정하면…`.
- 그래서 이번 JSON에는 1차 수정분을 다시 담지 않고, 오늘 사이트 값과 다른 항목만 담았습니다.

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

## 7. 그 외 영문 잔여 점검 (791건 전수)

| 점검 | 결과 |
|---|---|
| 한글이 전혀 없는 항목 | 39건 — 단축키 표기 36건(`CTRL-1`, `SHIFT-F5`, `PGUP` 등) + `{{label}} {{alternative}}` + `STFC Community Mod` + `HUD`. 모두 원문 유지가 맞는 항목 |
| 영문 단어가 3개 이상 연속되는 문장 | 6건 — 모두 고유명사 `STFC Community Mod`가 들어간 문장 |
| 그 밖에 영문이 남은 항목 | 없음 (나머지는 게임 용어·설정값 키워드: `UI`, `HUD`, `true`/`false`, `none`/`warp`/`jump`, `ms`, `Escape`, `TOML`, `URL`, `Scopely`, `GitHub` 등 의도적으로 남기는 표기) |
| 미번역 배지 변화 | 65 → 39 (workspace 26건이 채워지면 남는 39건은 위 단축키·고유명사) |

## 8. 검증 결과

| 검증 항목 | 결과 |
|---|---|
| JSON 문법(`json` 파싱) | 통과 — 오류 0건 |
| 변경 건수 | 70건 (`_meta.changedStrings` = 70, 실제 잎 노드 70개) |
| 키 중복 | 0건 |
| `{{...}}` 변수 | 수정 70건 모두 원문과 동일 — 누락·훼손 0건 (변수 포함 항목: `workspace.searchResults`, `workspace.noResults`, `workspace.savedToFile`) |
| 원문 따옴표 `“ ”` | 유지 |
| 용어 잔여 | 수정 후 `후크` 0건, `점프` 0건 (설정값 키워드 `jump`는 유지) |
| 빈 번역·원문과 같은 값 | 0건 |
| 내부 경로·도구 이름 언급 | 0건 |

## 9. 다음 단계

- 이 파일(`modconfig-ko-fixes.json`)은 사이트가 내려주는 형식과 같습니다. 사이트에 항목별로 입력해 `Download JSON`을 받거나, 이 파일을 그대로 번역 담당자에게 전달하면 됩니다.
- 이번 2차 변경분은 이 폴더의 `modconfig-ko-fixes.json`에 보관되어 있고, 1차(2026-12-09) 수정분은 [`archive-2026-12-09/`](archive-2026-12-09/) 폴더에 있습니다.
