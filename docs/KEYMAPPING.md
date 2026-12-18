# 키보드 단축키

<p align="center">
  <img src="https://repository-images.githubusercontent.com/693298224/6a87716f-3dbb-48a5-80e0-709e0a1ad133" alt="STFC Community Mod">
</p>

`community_patch_settings.toml`의 `[shortcuts]`에서 키를 설정합니다.
키 이름은 대소문자를 구분하지 않습니다. 파싱된 키와 출처는
`community_patch_runtime.vars`의 `[shortcuts]` 및 `[shortcuts_source]`에 기록됩니다.

## 키 지정 형식

| 값 | 의미 |
| --- | --- |
| `"Q"` | 수정 키를 누르지 않은 상태에서 Q |
| `"SHIFT-Q"` | Shift 키와 Q |
| `"ALT-LSHIFT-T"` | Alt 키, 왼쪽 Shift 키, T |
| `"SPACE\|MOUSE1"` | 스페이스바 또는 마우스 오른쪽 버튼 |
| `"NONE"` 또는 `""` | 해당 키 지정 비활성화 |

수정 키와 키 하나 사이에는 `-`를 사용하고, 대체 키 지정 사이에는 `|`를 사용합니다.
수정 키가 있는 키 지정은 명시한 수정 키를 눌러야 동작합니다.
수정 키가 없는 키 지정은 다른 수정 키가 눌린 동안에는 동작하지 않습니다.
수정 키가 있는 키가 동작한 뒤에는 해당 키를 놓을 때까지 수정 키 없는 동작이 대기합니다.

예시:

```toml
[shortcuts]
action_primary = "SPACE|MOUSE1"
action_recall = "R|MOUSE3"
move_left = "LEFT"
```

잘못된 대체 키 지정은 무시됩니다. 유효한 대체 키가 하나도 없으면 해당 동작은 기본값을 사용하고 경고를 기록합니다.
Escape의 닫기 및 포커스 동작은 고정되어 있습니다. `ESCAPE`도 키 지정에 사용할 수 있지만 이 동작은 바뀌지 않습니다.

## 기본 조작

다음은 모드 단축키입니다. `[control].use_scopely_hotkeys = true`로 설정하면 게임의 기본 조작을 사용합니다.
텍스트 입력란에 입력하는 동안에는 대부분의 단축키가 작동하지 않습니다.

### 카메라 및 배율

| 동작 | 기본값 | 설정 키 |
| --- | --- | --- |
| 위, 아래, 왼쪽, 오른쪽으로 이동 | `W\|UP`, `S\|DOWN`, `A\|LEFT`, `D\|RIGHT` | `move_up`, `move_down`, `move_left`, `move_right` |
| 확대, 축소 | `Q`, `E` | `zoom_in`, `zoom_out` |
| 최대, 최소, 기본 확대/축소 | `MINUS`, `BACKSPACE`, `=` | `zoom_max`, `zoom_min`, `zoom_reset` |
| 확대/축소 프리셋 1~5 | `F1`~`F5` | `zoom_preset1`~`zoom_preset5` |
| 기본 UI 배율 높이기, 낮추기 | `PGUP`, `PGDOWN` | `ui_scaleup`, `ui_scaledown` |
| 뷰어 배율 높이기, 낮추기 | `SHIFT-PGUP`, `SHIFT-PGDOWN` | `ui_scaleviewerup`, `ui_scaleviewerdown` |
| 함선 배율 높이기, 낮추기 | `CTRL-PGUP`, `CTRL-PGDOWN` | `ui_scaleshipup`, `ui_scaleshipdown` |

`[ui].disable_move_keys = true`로 설정하면 키보드 화면 이동이 비활성화됩니다.
이미 지정된 키가 우선하므로 `move_left = "LEFT"`로 설정하면 왼쪽 화살표 키만 이동에 사용됩니다.

### 함선 및 전투

동작은 선택한 함선과 대상에 따라 달라집니다.

| 동작 | 기본값 | 설정 키 |
| --- | --- | --- |
| 1~8번 함선 선택 또는 위치 찾기 | `1`~`8` | `select_ship1`~`select_ship8` |
| 선택한 함선 위치 찾기 | `CTRL-SPACE` | `select_current` |
| 기본 동작 또는 대기열에 추가 | `SPACE\|MOUSE1` | `action_primary`, `action_queue` |
| 대체 동작 | `TAB\|MOUSE4` | `action_secondary` |
| 귀환 또는 수리 | `R\|MOUSE3` | `action_recall`, `action_repair` |
| 워프 취소 | `SPACE\|MOUSE1` | `action_recall_cancel` |
| 화물 보기 전환 | `V\|MOUSE2` | `action_view` |
| Kir'Shara 대기열 전환 | `CTRL-Q` | `toggle_queue` |
| 대기열 비우기 | `CTRL-C` | `action_queue_clear` |
| 즉시 워프 확인 방식 전환 | `ALT-I` | `toggle_instant_warp` |

Kir'Shara 대기열을 사용하려면 유물이 필요합니다.
다른 플레이어가 점유한 채굴 노드에서 `action_view`를 누르면 점유 중인 함선의 화물이 열립니다.
그런 다음 기본 채굴 카드로 돌아가지 않고 화물과 함선 전투력 보기를 전환할 수 있습니다.
`show_cargo_default`와 `show_player_cargo`가 켜져 있으면 점유된 노드를 선택할 때 화물이 자동으로 열립니다.
대상을 변경하거나 행성계를 벗어나면 정보 확인이 취소됩니다. 뷰어가 2초 안에 열리지 않으면 노드를 다시 선택하세요.

`[control].select_timer`는 함선 선택의 두 번 누르기 간격을 밀리초 단위로 설정합니다.
함선 관리(Manage)에서는 함선 선택 단축키로 해당 도크의 함선을 전환합니다.
번호는 함대 표시줄 순서를 따르며, 함선 관리 바깥과 마찬가지로 잠긴 도크는 건너뜁니다.
비어 있는 도크나 관리 목록에서 사용할 수 없는 함선을 선택하면 현재 함선이 계속 선택된 상태로 남습니다.

### 화면 및 채팅

| 화면 또는 동작 | 기본값 | 설정 키 |
| --- | --- | --- |
| 전체 화면 채팅 | `C` | `show_chat` |
| 사이드 채팅 | `ALT-C`, 백틱 | `show_chatside1`, `show_chatside2` |
| 은하계, 동맹, 비공개 채팅 탭 | `CTRL-1`, `CTRL-2`, `CTRL-3` | `select_chatglobal`, `select_chatalliance`, `select_chatprivate` |
| 은하계, 행성계 | `G`, `H` | `show_galaxy`, `show_system` |
| 기본 은하계, 이벤트 | `CTRL-G`, `CTRL-E` | `show_galaxy_native`, `show_events_native` |
| 스테이션 외부, 내부 | `SHIFT-G`, `SHIFT-H` | `show_stationexterior`, `show_stationinterior` |
| 헤이븐 | `ALT-H` | `show_haven` |
| 원정 팀, 선물 | `T`, `/` | `show_awayteam`, `show_gifts` |
| 유물 갤러리, 함대 사령관 | `SHIFT-I`, `O` | `show_artifacts`, `show_commander` |
| 일일 목표, 진행 중인 미션 | `Z`, `M` | `show_daily`, `show_missions` |
| 이벤트, 엑소콤프 | `SHIFT-E`, `X` | `show_events`, `show_exocomp` |
| 진영, 인벤토리 | `F`, `I` | `show_factions`, `show_inventory` |
| 연구, 고철 처리장 | `U`, `Y` | `show_research`, `show_scrapyard` |
| 정제소, Q의 재판 | `SHIFT-F`, `SHIFT-Q` | `show_refinery`, `show_qtrials` |
| 설정, 장교 | `SHIFT-S`, `SHIFT-O` | `show_settings`, `show_officers` |
| 장교 프리셋, 장교 교체 | `CTRL-O`, `ALT-O` | `show_officerpresets`, `show_officerswap` |
| 함선 관리, 함선 건조, 함선 교체 | `N`, `SHIFT-N`, `ALT-N` | `show_ships`, `show_shipconstruction`, `show_shipswap` |
| 휴전 방어막 선택 | `CTRL-S` | `show_shields` |
| 전투 보고서 | `SHIFT-B` | `show_battlelogs` |
| 검색창 포커스 | `CTRL-F` | `focus_search` |
| 단축키 힌트 전환 | `HOME` | `toggle_shortcut_hints` |

휴전 방어막 단축키는 선택 팝업만 엽니다. 사용할 방어막은 직접 고르세요.
함선 교체, 장교 교체, 장교 프리셋 단축키는 화면이 열릴 때 목적지 버튼을 기다립니다.
새 화면 단축키를 누르면 대기 중인 요청이 교체됩니다. 모드 단축키를 비활성화하거나 게임 기본 단축키를 선택하면 요청이 취소됩니다.

### 확장 조작

다음 조작은 기본값이 `true`인 `[control].hotkeys_extended`가 켜져 있어야 사용할 수 있습니다.

| 동작 | 기본값 | 설정 키 |
| --- | --- | --- |
| 동맹, 북마크 | `ALT-'`, `B` | `show_alliance`, `show_bookmarks` |
| 확대/축소 프리셋 1~5 저장 | `SHIFT-F1`~`SHIFT-F5` | `set_zoom_preset1`~`set_zoom_preset5` |
| 현재 배율을 기본값으로 저장 | `CTRL-=` | `set_zoom_default` |
| 미리보기 중 위치 찾기, 귀환 전환 | `CTRL-R`, `CTRL-T` | `toggle_preview_locate`, `toggle_preview_recall` |
| 기본, 플레이어, 스테이션, 적대, 함대 화물 전환 | `ALT-1`~`ALT-5` | `toggle_cargo_default`, `toggle_cargo_player`, `toggle_cargo_station`, `toggle_cargo_hostile`, `toggle_cargo_armada` |

동맹 지원, 동맹 함대, 조회 기능을 사용하려면 `[control].enable_experimental = true`도 설정해야 합니다.
기본 키는 각각 `SHIFT-'`, `CTRL-'`, `L`이며 설정 키는 `show_alliance_help`, `show_alliance_armada`, `show_lookup`입니다.

### 세션 및 진단

| 동작 | 기본값 | 설정 키 |
| --- | --- | --- |
| 모드 단축키 비활성화, 활성화 | `CTRL-ALT-MINUS`, `CTRL-ALT-=` | `set_hotkeys_disabled`, `set_hotkeys_enabled` |
| 설정 다시 읽기 | `CTRL-SHIFT-F6` | `reload_settings` |
| 게임 재시작 | `F9` | `restart` |
| 게임 종료 | `F10` | `quit` |
| 추적, 디버그, 정보 로그 | `CTRL-SHIFT-F7`, `CTRL-SHIFT-F9`, `CTRL-SHIFT-F8` | `log_trace`, `log_debug`, `log_info` |
| 경고, 오류, 로그 끄기 | `CTRL-SHIFT-F10`, `CTRL-SHIFT-F11`, `CTRL-SHIFT-F12` | `log_warn`, `log_error`, `log_off` |

단축키 활성화 및 비활성화 키는 단축키 모드 전환보다 먼저 확인됩니다.
전체 정의는 [\`shortcuts.def\`](https://github.com/STFC-Mod/mod/blob/dev/src/mod/shortcuts.def)에서 확인할 수 있습니다.

## 사용할 수 있는 키 이름

### 수정 키

| 수정 키 | 양쪽 키 | 왼쪽 키만 | 오른쪽 키만 |
| --- | --- | --- | --- |
| Shift | `SHIFT` | `LSHIFT` | `RSHIFT` |
| Control | `CTRL` | `LCTRL` | `RCTRL` |
| Alt | `ALT` | `LALT` | `RALT` |
| Windows | `WIN` | `LWIN` | `RWIN` |
| Command | `CMD` 또는 `APPLE` | `LCOM` 또는 `LAPPLE` | `RCOM` 또는 `RAPPLE` |

`ALTGR`은 AltGr을 지정합니다. macOS에서 `CTRL`은 Control을 뜻합니다. Command 키에는 `CMD`를 사용하세요.

### 문자, 숫자 및 기능 키

| 그룹 | 이름 |
| --- | --- |
| 문자 | `A`~`Z` |
| 숫자 행 | `0`~`9` |
| 기능 키 | `F1`~`F15` |
| 숫자 키패드 | `KEY0`~`KEY9` |
| 숫자 키패드 연산 키 | `KEYDIVIDE`, `KEYENTER`, `KEYEQUAL`, `KEYMINUS`, `KEYMULTI`, `KEYPERIOD`, `KEYPLUS`, `NUMLOCK` |

### 탐색 키 및 마우스

| 그룹 | 이름 |
| --- | --- |
| 화살표 | `LEFT`, `RIGHT`, `UP`, `DOWN` |
| 탐색 | `HOME`, `END`, `PGUP`, `PGDOWN`, `INSERT`, `DELETE` |
| 일반 키 | `BACKSPACE`, `ESCAPE`, `RETURN`, `SPACE`, `TAB` |
| 기타 키 | `BREAK`, `CAPS`, `CLEAR`, `HELP`, `MENU`, `PAUSE`, `PRINT`, `SCROLL`, `SYSREQ` |
| 마우스 버튼 | `MOUSE0`~`MOUSE6`. `MOUSE0`은 왼쪽, `MOUSE1`은 오른쪽, `MOUSE2`는 가운데 버튼입니다. |

### 문장 부호

`-`는 수정 키를 구분하는 데 사용되므로 빼기 키에는 `MINUS`를 사용하세요.
파이프 문자 `|`는 대체 키를 구분하므로 키로 지정할 수 없습니다.

그 밖에 사용할 수 있는 기호:

```text
_ , ; : ! ? . ' ( ) [ ] { } @ * / " \ & # % ` ^ + < = > ~ $
```

TOML의 큰따옴표 문자열에서 백슬래시와 큰따옴표는 이스케이프해야 합니다.
리터럴 문자열을 사용하면 이스케이프를 생략할 수 있습니다.

```toml
[shortcuts]
show_gifts = '\'
show_chat = '"'
```
