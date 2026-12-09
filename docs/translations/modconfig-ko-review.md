# STFC Mod Config 번역 워크숍 — 한국어 765건 점검·용어 통일 최종본 (스코플리 공식 표기 대조 반영)

- 점검 대상: https://dev.modconfig.pages.dev/translate/?lang=ko (Translation Workshop, `ko`)
- 점검일: 2026-12-09 (2차: 스코플리 공식 한국어 표기 대조 반영)
- 점검 범위: 페이지에 표시된 전체 **765개** 문자열 (고유 키 765개 — `common` 638 · `config` 90 · `temporal` 37)
- 이번 작업: 1차 점검 33건 + 사용자 확정 용어 9개에 더해, 스코플리 공식 한국어 도움말에서 확인한 게임 고유 용어 표기를 대조·반영

## 1. 요약

| 항목 | 결과 |
|---|---|
| 점검한 문자열 | 765개 |
| 최종 수정 | **139개** (18.2%) |
| ├ 1차 점검(용어와 무관) | 27개 |
| ├ 용어·표기 통일만 해당(1차와 겹치지 않음) | 106개 |
| └ 1차 + 용어·표기 통일 동시 적용 | 6개 |
| 그대로 둔 항목 | 626개 |
| 손대지 않은 39개 | 단축키 표기 37개(`CTRL-ALT-MINUS`, `F10`, `PGUP` 등) + 고유명사 `STFC Community Mod`, `HUD`. 사이트의 `Needs translation 39` 배지와 같은 항목이며 원문 유지가 맞습니다 |
| 변수(`{{...}}`) 검사 | 765개 전부 원문과 일치. 수정 139건도 플레이스홀더 그대로 보존(누락·깨짐 0건) |
| 용어 잔여 검사 | `성계`(행성계 제외)·`기지`(전초기지 제외)·`줌`·`이름표`·`즐겨찾기`·`검색 화면`·`시련`·`해체장`·`평화 보호막`·`장막`·`은하`(은하계 제외)·`채굴 지점`·`교란`·`구슬`·`원정팀`(붙여쓰기)·`삼지창`·`아이코니아`·`크룰무스`·`코스트` **0건** |
| 표기 검사 | 이중 공백·앞뒤 공백 0건, 원문의 따옴표 값(`"threshold"`, `"*"`) 보존 |

### 적용 용어별 항목 수

| 용어 | 확정 표기 | 적용 항목 |
|---|---|---|
| System | 행성계 | 19건 |
| Station | 스테이션 | 16건 |
| Zoom | 확대/축소 | 43건 |
| Fleet label | 레이블 | 10건 |
| Bookmarks/Lookup | 북마크 / 조회 화면 | 4건 |
| Q Trials | Q의 재판 | 3건 |
| Scrap Yard | 고철 처리장 | 2건 |
| Peace Shields | 휴전 방어막 | 2건 |
| Galaxy | 은하계 | 9건 |
| node | 노드 | 2건 |
| Away Team | 원정 팀 | 4건 |
| Temporal Disruptor | 시간 분열기 | 4건 |
| 시간 유물 이름 | 공식 표기 15종 기준 | 9건 |

항목 하나에 두 용어가 같이 들어간 경우(예: `Station Interior Zoom Scale` = 스테이션 + 확대/축소)가 있어 용어별 건수의 합은 전체 수정 건수보다 큽니다.

## 2. 참조한 스코플리 공식 한국어 자료

`startrekfleetcommand.com/ko/`는 현재 404라, 용어가 실제로 실린 공식 한국어 문서는 스코플리 고객지원(helpshift) 한국어판과 스토어 공식 문안입니다. 아래 문서에서 **본문에 실제로 적힌 표기**만 근거로 삼았습니다.

| 용어 | 공식 문서(한국어) | 문서에 적힌 표기 |
|---|---|---|
| System | [지도 내비게이션](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/3765-map-navigation/), [채굴 방법](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/3736-mining-guide/), [영역 장악 개요](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/5180-territory-capture-overview/) | 행성계 |
| Station | [어떻게 플레이하나요?](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/2943-how-do-i-play/), 영역 장악 개요 | 스테이션 |
| node | [채굴 방법](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/3736-mining-guide/) | 광산 노드, 노드 |
| Away Team | [원정 팀](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/5557-away-teams/) | 원정 팀, 원정 팀 임무 |
| Q Trials | [Q의 재판](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7316-q-s-trials/) | Q의 재판, 재판, 재판의 종 |
| Scrap Yard | [신규 건물: 고철 처리장](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/4612-scrapyard/) | 고철 처리장 |
| Peace Shields | [영역 장악 개요](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/5180-territory-capture-overview/) | 휴전 방어막 |
| Veil / Veil Chat | [장막(본문은 베일)](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/8590-the-veil/) | 베일, 베일 채팅 |
| Armada | [오픈 아르마다](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/8739-open-armadas/), [Armadas 섹션](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/section/2209-armadas/) | 아르마다(신규 문서) / 함대(구 문서) — 혼용 |
| Exocomp | [엑소콤프](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/5621-exocomps/) | 엑소콤프 |
| Outposts | [싱글 전초 기지](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/8645-solo-outposts/) | 전초 기지 |
| Forbidden Tech | [Q의 재판](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7316-q-s-trials/) | 금지된 기술 |
| Claim(수령) | [전초기지 통제 센터](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/8646-outpost-control-center/) | 수령 |
| Instant Warp | [USS 벤전스](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/8379-the-u-s-s-vengeance/) | 즉시 워프 |
| Temporal Artifacts / Temporal Disruptor | [시간 유물](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7867-temporal-artifacts/) | 시간 유물, 시간 분열기, 아래 유물 15종 |
| Galaxy | 위 문서들 + [Google Play 한국어 스토어 문안](https://play.google.com/store/apps/details?id=com.scopely.startrek&hl=ko) | 은하계 |
| (보조) 공식 한국어 랜딩 | [startrekfleetcommand.com/officers-ko](https://startrekfleetcommand.com/officers-ko/download/) | 용어 정보 없음(문구 2줄) |

보조 확인: 스코플리 공식 Google Play 한국어 스토어 문안에도 `행성계`, `스테이션`, `함대`, `은하계`가 같은 뜻으로 쓰입니다.

## 3. 사용자 지정 9개 용어와 공식 표기 대조

| # | 사용자 지정 | 최종 반영 | 스코플리 공식 한국어 | 판단 |
|---|---|---|---|---|
| 1 | 행성계 | 행성계 | 행성계 | 일치 |
| 2 | 스테이션 | 스테이션 | 스테이션 | 일치 |
| 3 | 확대/축소 | 확대/축소 | 해당 없음(모드 전용 UI) | 사용자 지정 유지 |
| 4 | 레이블 | 레이블 | 해당 없음(모드 전용 UI) | 사용자 지정 유지 |
| 5 | 북마크 | 북마크 | 해당 없음(모드 전용 UI) | 사용자 지정 유지 |
| 6 | 조회 | 조회 | 해당 없음(모드 전용 UI) | 사용자 지정 유지 |
| 7 | 즉시 워프 | 즉시 워프 | 즉시 워프 | 일치 |
| 8 | 수령 | 수령 | 수령(전초기지 통제 센터 문서 `이를 수령해야 합니다`) | 일치 |
| 9 | Q의 재판 | Q의 재판 | **Q의 재판** | **차이 — 사용자 지정 유지, §7-1 참고** |

9개 중 8개는 공식 표기와 같거나 모드 전용 용어입니다. 유일한 차이는 `Q Trials`로, 공식 한국어 문서 제목·본문은 모두 `Q의 재판`입니다. 사용자가 콕 집어 정한 `Q의 재판`을 그대로 두었고, 바꾸려면 해당 3건만 고치면 됩니다(§7-1).

## 4. 용어 확정표 (공식 대조 후)

| # | 영문 | 최종 표기 | 이전 표기(워크숍) | 적용 | 공식 대조 |
|---|---|---|---|---|---|
| 1 | System | **행성계** | 성계 | 19건 | 일치 |
| 2 | Station | **스테이션** | 기지 | 16건 | 일치 (`Outposts`의 전초기지는 별개 용어) |
| 3 | Zoom | **확대/축소** | 줌 | 43건 | 모드 전용 |
| 4 | Fleet label | **레이블** | 이름표 | 10건 | 모드 전용 |
| 5 | Bookmarks / Lookup | **북마크 / 조회** | 즐겨찾기 / 검색 화면 | 4건 | 모드 전용 |
| 6 | Instant warp | **즉시 워프** (유지) | 즉시 워프 | 0건(1차 수정만) | 일치 |
| 7 | Bulk claim | **수령** (유지) | 수령 | 0건(1차 수정만) | 일치 |
| 8 | Q Trials | **Q의 재판** | Q의 시련 | 3건 | **불일치(공식 Q의 재판)** — 사용자 지정 유지 |
| 9 | Scrap Yard | **고철 처리장** | 해체장 | 2건 | 일치 |
| 10 | Peace Shields | **휴전 방어막** | 평화 보호막 | 2건 | 일치 |
| 11 | Veil Chat | **베일 채팅** (유지) | 베일 채팅 | 0건 | 일치(공식 베일) — 직전 안의 `장막`은 철회 |
| 12 | Galaxy | **은하계** | 은하 | 9건 | 일치 |
| 13 | node | **노드** | 채굴 지점 | 2건 | 일치(광산 노드/노드) |
| 14 | Away Team | **원정 팀** | 원정팀 | 4건 | 일치(띄어쓰기 포함) |
| 15 | Temporal Disruptor | **시간 분열기** | 시간 교란기 | 4건 | 일치 |
| 16 | 시간 유물 이름 | **공식 15종 표기** | 구슬·표본·관문 등 | 9건 | 일치 |
| 17 | Armada | **아르마다** (유지) | 아르마다 | 0건 | 공식 혼용(아르마다/함대) — §7-2 |
| 18 | Exocomp / Outposts / Forbidden Tech | **엑소콤프 / 전초기지 / 금지된 기술** (유지) | 같음 | 0건 | 일치 |

### 시간 유물 이름 17개 대조

| 키 | 영문 | 이전(워크숍) | 최종 | 공식 한국어 |
|---|---|---|---|---|
| `kosst` | Book of the Kosst Amojan | 코스트 아모잔의 책 | **코슷 아모잔의 책** | 코슷 아모잔의 책 |
| `boreth` | Boreth Time Crystal | 보레스 시간 수정 | **보레스 시간 크리스탈** | 보레스 시간 크리스탈 |
| `chroniton` | Chroniton Sample | 크로니톤 표본 | **크로니톤 샘플** | 크로니톤 샘플 |
| `guardian` | Guardian Of Forever | 영원의 수호자 | **영원의 수호자(유지)** | 영원의 수호자 |
| `iconian` | Iconian Gateway | 아이코니아 관문 | **이코니언 게이트웨이** | 이코니언 게이트웨이 |
| `jaheelah` | Jaheelah | 자힐라 | **자힐라(유지)** | 자힐라 |
| `janeway` | Janeway's Pocket Watch | 제인웨이의 회중시계 | **제인웨이의 회중시계(유지)** | 공식 목록에 없음 |
| `krenim` | Krenim Time Weapon | 크레님 시간 무기 | **크레님 시간 무기(유지)** | 공식 목록에 없음 |
| `krulmuth` | Krulmuth-B Portal | 크룰무스-B 포털 | **Krulmuth-B 포털** | Krulmuth-B 포털 |
| `laan` | La'an's 21st Century Watch | 라안의 21세기 시계 | **라안의 21세기 시계(유지)** | 라안의 21세기 시계 |
| `nero` | Nero's Trident | 네로의 삼지창 | **네로의 트라이던트** | 네로의 트라이던트 |
| `orb_prophecy` | Orb Of Prophecy | 예언의 구슬 | **예언의 구체** | 예언의 구체 |
| `orb_emissary` | Orb of the Emissary | 사절의 구슬 | **사절의 구체** | 사절의 구체 |
| `orb_time` | Orb Of Time | 시간의 구슬 | **시간의 구체** | 시간의 구체 |
| `stone` | Stone Of Memory | 기억의 돌 | **기억의 돌(유지)** | 기억의 돌 |
| `observatory` | Temporal Observatory | 시간 관측소 | **시간 관측소(유지)** | 시간 관측소 |
| `great_eye` | The Great Eye of Ara | 아라의 위대한 눈 | **아라의 위대한 눈(유지)** | 아라의 위대한 눈 |

## 5. 조사·어미 점검

단순 치환으로 끝내지 않고 받침 변화에 따른 조사와 문맥 어미를 항목별로 확인했습니다.

| 교체 | 받침 변화 | 확인한 조사 | 실제 문장 예 |
|---|---|---|---|
| 성계 → 행성계 | 없음 → 없음 | 로 / 에 그대로 | `행성계로 이동`, `지정한 배율로 행성계에 진입합니다` |
| 기지 → 스테이션 | 없음 → 있음(ㄴ) | 의 (을/를·이/가·으로 해당 없음) | `선택한 함선/스테이션의 보상을 항상 표시합니다` |
| 줌 → 확대/축소 | 있음 → 없음 | 를 | `사용자 지정 확대/축소를 끕니다` |
| 이름표 → 레이블 | 없음 → 있음(ㄹ) | 이 | `레이블이 더 먼 거리까지 표시됩니다` |
| 은하 → 은하계 | 없음 → 없음 | 로 | `은하계로 이동` |
| 해체장 → 고철 처리장 | 있음 → 있음(ㅇ) | 으로 | `고철 처리장으로 이동` |
| 평화 보호막 → 휴전 방어막 | 있음 → 있음(ㄱ) | 을 / 으로 | `휴전 방어막 선택 팝업을 엽니다`, `휴전 방어막으로 이동` |
| Q의 시련 → Q의 재판 | 있음 → 있음(ㄴ) | 으로 | `Q의 재판으로 이동` |
| 원정팀 → 원정 팀 | 띄어쓰기만 | 은/는·이/가 해당 없음(명사 단독) | `원정 팀 표시`, `원정 팀 임무 데이터를 동기화할지 설정합니다` |
| 채굴 지점 → 노드 | 있음(ㅁ) → 없음 | 가 | `함선 또는 노드 미리보기 표시 중 위치 찾기를 차단합니다` (주어 `미리보기`에 붙는 `가`) |
| 시간 교란기 → 시간 분열기 | 동일(없음) | 가/를 그대로 | `보유 유물을 기준으로 시간 분열기 수를 계산합니다` |
| 구슬 → 구체 | 있음(ㄹ) → 없음 | 명사 단독(조사 없음) | `예언의 구체`, `시간의 구체`, `사절의 구체` |

또한 `확대/축소`는 그대로 붙이면 어색한 곳을 문맥에 맞춰 다듬었습니다.

| 대상 | 처리 | 최종 표기 |
|---|---|---|
| 값이 거리인 항목 | `최대 줌`·`최소 줌` → 거리임을 드러냄 | `최대 확대/축소 거리`, `최소 확대/축소 거리` |
| 배율 항목 | `줌 배율` → `확대/축소 배율` 계열로 | `확대/축소 배율`, `행성계 기본 확대/축소 배율` |
| 프리셋·후크·임계값 | 그대로 이어 붙임 | `F1 확대/축소 프리셋`, `확대/축소 후크`, `확대/축소 임계값` |
| 하위 그룹명 | 명사형 유지 | `확대/축소`, `확대/축소 및 프리셋`, `함대 레이블` |
| 이름표 설명문 | 설정 파일 주석 문장으로 정리 | `행성계 화면에서 플레이어 함대에 표시할 레이블 상세도입니다` |
| 표 머리글 | 짧은 명사 유지 | `분열기`(Disruptors 열) |

## 6. 전체 변경 목록 (139건)

용어가 겹친 항목은 대표 묶음 한 곳에만 실었습니다(유형 열에 함께 적음). 표의 건수 합이 위 용어별 건수와 다른 이유입니다.

### 6.1 1차 점검 수정 (용어와 무관) — 27건

공식 대조 — 1차 33건 중 용어·표기와 무관한 27건

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 1 | `common:fields.control.primary_requires_visible_target.label` | Require Visible Primary Target | 기본 동작에 보이는 대상 필요 | **보이는 기본 대상만 허용** | 1차 — 'Primary Target'을 '기본 동작'으로 옮겨 뜻이 뒤바뀜. 대상이 화면에 보일 때만 기본 동작을 허용한다는 뜻 |
| 2 | `common:fields.audio.alert_victory.description` | Optional notification sound; none disables the alert. Requires Toast Banner Hooks. | 알림 소리를 선택합니다. none은 알림을 끕니다. 토스트 배너 후크가 필요합니다. | **선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 후크가 필요합니다.** | 1차 — 'none은 알림을 끕니다'가 영어 값에 조사를 붙인 문장. 값이 설정값임을 살려 'none으로 설정하면'(내보낸 파일 주석과 통일) |
| 3 | `common:fields.audio.alert_defeat.description` | Optional notification sound; none disables the alert. Requires Toast Banner Hooks. | 알림 소리를 선택합니다. none은 알림을 끕니다. 토스트 배너 후크가 필요합니다. | **선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 후크가 필요합니다.** | 1차 — 위와 동일(같은 문장 5곳 중복) |
| 4 | `common:fields.audio.alert_armada_created.description` | Optional notification sound; none disables the alert. Requires Toast Banner Hooks. | 알림 소리를 선택합니다. none은 알림을 끕니다. 토스트 배너 후크가 필요합니다. | **선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 후크가 필요합니다.** | 1차 — 위와 동일 |
| 5 | `common:fields.audio.alert_armada_battle_won.description` | Optional notification sound; none disables the alert. Requires Toast Banner Hooks. | 알림 소리를 선택합니다. none은 알림을 끕니다. 토스트 배너 후크가 필요합니다. | **선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 후크가 필요합니다.** | 1차 — 위와 동일 |
| 6 | `common:fields.audio.alert_armada_battle_lost.description` | Optional notification sound; none disables the alert. Requires Toast Banner Hooks. | 알림 소리를 선택합니다. none은 알림을 끕니다. 토스트 배너 후크가 필요합니다. | **선택적 알림음입니다. none으로 설정하면 알림이 비활성화됩니다. 토스트 배너 후크가 필요합니다.** | 1차 — 위와 동일 |
| 7 | `common:exportComments.reportTo` | these to: | 다음으로 신고해 주세요: | **다음 채널로 제보해 주세요:** | 1차 — '다음으로'가 '다음 항목으로'로 읽혀 지시 대상이 흐림. 주석의 '다음 채널로 제보해 주세요'와 통일 |
| 8 | `common:exportComments.broughtToYouBy` | Today's configuration file is brought to you by the letter {{letter}} and the number {{number}} | 오늘의 설정 파일은 문자 {{letter}} 및 숫자 {{number}}와 함께합니다 | **오늘의 설정 파일은 알파벳 {{letter}}과 숫자 {{number}}를 주제로 만들어졌습니다** | 1차 — 'letter'를 '문자'로 옮겨 뜻이 흐려지고 '…와 함께합니다'가 주어와 호응하지 않음 |
| 9 | `common:exportComments.generatedBy` | This configuration file was generated by https://modconfig.pages.dev | 이 설정 파일은 https://modconfig.pages.dev 에서 생성되었으며 | **이 설정 파일은 https://modconfig.pages.dev에서 생성되었으며** | 1차 — URL 뒤 조사는 붙여 씀(내보낸 파일 주석 표기와 통일) |
| 10 | `common:fields.buffs.use_out_of_dock_power.label` | Use Out of Dock Power | 정박 중에도 출항 전투력 사용 | **도크 밖 전투력 사용** | 1차 — 'Out of Dock Power'를 '출항 전투력'으로 옮겼으나 이 게임 기준은 '도크 밖 전투력' |
| 11 | `common:fields.buffs.use_out_of_dock_power.description` | This is the option to always show out of dock power for ships when they are docked. Defaults to false | 함선이 정박 중일 때도 출항 상태의 전투력을 항상 표시합니다. 기본값은 false입니다. | **함선이 도크에 정박해 있을 때도 도크 밖 전투력을 항상 표시합니다. 기본값은 false입니다.** | 1차 — 같은 이유로 '출항 상태의 전투력' → '도크 밖 전투력' |
| 12 | `common:fields.patches.thinqueueprotectionhooks.label` | Thin Queue Protection Hooks | 간소 대기열 보호 후크 | **대기열 부족 보호 후크** | 1차 — 'thin queue'는 '간소한 대기열'이 아니라 대기열이 거의 빈 상태를 뜻함 |
| 13 | `common:fields.patches.thinqueueprotectionhooks.description` | Enable protection for thin action queues. | 간소 동작 대기열 보호를 활성화합니다. | **동작 대기열이 비어 가는 상황에 대한 보호를 활성화합니다.** | 1차 — 같은 이유. 원문 뜻을 살려 다시 씀 |
| 14 | `common:fields.shortcuts.toggle_instant_warp.description` | Cycle instant-warp auto-confirm between none, warp, and jump | 즉시 워프 자동 확인을 없음, 워프, 점프 순서로 전환합니다. | **즉시 워프 자동 확인을 none, warp, jump 순서로 전환합니다.** | 1차 — 이 값들은 설정 파일에 그대로 들어가는 열거값인데 여기서만 한글로 옮겨 같은 값을 다루는 다른 항목과 어긋남 |
| 15 | `common:fields.shortcuts.show_events_native.label` | Go to Events (Native) | 이벤트로 이동 (기본) | **이벤트로 이동 (게임 기본)** | 1차 — '(Native)'는 모드 단축키가 아니라 게임 자체 단축키라는 뜻인데 '(기본)'만으로는 기본값으로 읽힘 |
| 16 | `common:fields.shortcuts.show_events_native.description` | Go to Events (Native) | 이벤트로 이동 (기본) | **이벤트로 이동 (게임 기본)** | 1차 — 위와 동일 |
| 17 | `common:fields.sync.tech.description` | Do you want to sync owned forbidden tech data? | 보유 금지된 기술 데이터를 동기화할지 설정합니다. | **보유 중인 금지된 기술 데이터를 동기화할지 설정합니다.** | 1차 — '보유 금지된 기술'이 문법적으로 호응하지 않음('보유한' + '금지된 기술' 겹침) |
| 18 | `common:fields.ui.daily_bulk_claim_factions.label` | Bulk Claim Factions | 일괄 수령 진영 | **일괄 수령할 진영** | 1차 — 명사만 이어 붙여 무엇을 하는 진영인지 읽히지 않음. 다른 항목의 '~할' 방식과 통일 |
| 19 | `config:bannerTypes.IncomingAttackFaction` | Incoming Faction Attack | 진영 공격 접근 | **진영 공격 임박** | 1차 — 'Incoming … Attack'을 '공격 접근'으로 옮겨 뜻이 모호함 → '임박' |
| 20 | `config:bannerTypes.ArmadaIncomingAttack` | Incoming Armada Attack | 아르마다 공격 접근 | **아르마다 공격 임박** | 1차 — 위와 동일 |
| 21 | `common:version.changes.1_1_5_0.comments` | Added optional generated-file comments and remembered the selected preference. | 생성 파일의 선택적 주석 및 선택 사항 기억 기능을 추가했습니다. | **생성 파일의 선택적 주석과 선택한 설정을 기억하는 기능을 추가했습니다.** | 1차 — 'remembered the selected preference'를 '선택 사항 기억'으로 옮겨 주석인지 설정인지 읽히지 않음 |
| 22 | `common:fields.graphics.free_resize.label` | Free Resize | 자유로운 크기 조절 | **자유 크기 조절** | 1차 — 같은 기능의 패치 항목이 '자유 크기 조절 후크'라 용어가 어긋남 |
| 23 | `common:fields.patches.revealconfirmhooks.label` | Reveal Confirmation Hooks | 노출 확인 후크 | **공개 확인 후크** | 1차 — 같은 페이지에서 'Reveal'을 '상자 공개'로 옮기고 있어 '노출'과 어긋남 |
| 24 | `common:fields.control.select_timer.description` | Double-tap window in ms for 1-8 ship select/locate. Lower = faster, higher = slower. Default 500 | 함선 1~8 선택/위치 찾기의 두 번 누르기 간격입니다. 낮을수록 빠릅니다. 기본값은 500ms입니다. | **함선 1~8 선택/위치 찾기의 두 번 누르기 간격입니다. 낮을수록 빠르고 높을수록 느립니다. 기본값은 500ms입니다.** | 1차 — 원문의 'higher = slower'가 빠져 값의 방향을 한쪽만 알 수 있음 |
| 25 | `common:fields.ui.auto_confirm_reveal_ability.description` | Skip the Excelsior Decloaking Deflector confirmation popup. | 엑셀시어 은폐 해제 디플렉터 확인 창을 건너뜁니다. | **엑셀시어 은폐 해제 디플렉터 확인 팝업을 건너뜁니다.** | 1차 — 원문은 popup인데 '창'으로 옮겼고, 같은 popup을 다른 항목에서는 '팝업'으로 옮겨 표기가 갈림 |
| 26 | `common:fields.ui.instant_warp_auto_jump.description` | Comma-separated ship hull names to always instant jump; use "*" for all ships or leave blank for none | 항상 즉시 점프할 함선 선체 이름을 쉼표로 구분하세요. 모든 함선은 "*", 없으면 빈칸을 사용하세요. | **항상 즉시 점프할 함선 선체 이름을 쉼표로 구분하세요. 모든 함선에 적용하려면 "*", 사용하지 않으려면 비워 두세요.** | 1차 — '모든 함선은 "*", 없으면 빈칸을 사용하세요'가 서술어 없이 끊겨 읽기 어려움. 내보낸 파일 주석 문장으로 통일 |
| 27 | `common:fields.ui.instant_warp_auto_warp.description` | Comma-separated ship hull names to always regular warp; use "*" for all ships or leave blank for none | 항상 일반 워프할 함선 선체 이름을 쉼표로 구분하세요. 모든 함선은 "*", 없으면 빈칸을 사용하세요. | **항상 일반 워프할 함선 선체 이름을 쉼표로 구분하세요. 모든 함선에 적용하려면 "*", 사용하지 않으려면 비워 두세요.** | 1차 — 위와 동일 |

### 6.2 System → 행성계 — 17건

공식 대조 — 공식 한국어 도움말 표기 `행성계`

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 28 | `common:fields.graphics.default_system_zoom.label` | Default System Zoom | 기본 성계 줌 | **행성계 기본 확대/축소 배율** | System→행성계 + Zoom→확대/축소 — 성계→행성계, 줌→확대/축소. 값이 배율이므로 "배율"을 붙여 명사형으로 마무리 |
| 29 | `common:fields.graphics.default_system_zoom.description` | Set to 0.0 to disable custom zoom; enter system at specified zoom otherwise | 0.0은 사용자 지정 줌을 끕니다. 그 외에는 지정한 줌으로 성계에 진입합니다. | **0.0은 사용자 지정 확대/축소를 끕니다. 그 외에는 지정한 배율로 행성계에 진입합니다.** | System→행성계 + Zoom→확대/축소 — 성계→행성계, 줌→확대/축소. 설정 파일 주석의 "지정한 배율로 행성계에 진입"과 통일 |
| 30 | `common:fields.graphics.keyboard_zoom_speed.description` | This controls the zoom speed when using Q/E in System View, defaults to 350 | 성계 화면에서 Q/E를 사용할 때의 줌 속도입니다. 기본값은 350입니다. | **행성계 화면에서 Q/E를 사용할 때의 확대/축소 속도입니다. 기본값은 350입니다.** | System→행성계 + Zoom→확대/축소 — 성계→행성계, 줌→확대/축소 |
| 31 | `common:fields.graphics.system_pan_momentum.label` | System Pan Momentum | 성계 이동 관성 | **행성계 이동 관성** | System→행성계 — System Pan → 행성계 이동 |
| 32 | `common:fields.graphics.system_pan_momentum.description` | Controls the system pan momentum speed. Defaults to 0.4 | 성계 화면 이동의 관성 속도입니다. 기본값은 0.4입니다. | **행성계 화면 이동의 관성 속도입니다. 기본값은 0.4입니다.** | System→행성계 — 성계→행성계 |
| 33 | `common:fields.graphics.system_pan_momentum_falloff.label` | System Pan Momentum Falloff | 성계 이동 관성 감소 | **행성계 이동 관성 감소** | System→행성계 — System Pan → 행성계 이동 |
| 34 | `common:fields.graphics.system_zoom_preset_1.description` | Zoom preset F1 for system view | 성계 화면의 F1 줌 프리셋입니다. | **행성계 화면의 F1 확대/축소 프리셋입니다.** | System→행성계 + Zoom→확대/축소 — 성계→행성계, 줌→확대/축소 |
| 35 | `common:fields.graphics.system_zoom_preset_2.description` | Zoom preset F2 for system view | 성계 화면의 F2 줌 프리셋입니다. | **행성계 화면의 F2 확대/축소 프리셋입니다.** | System→행성계 + Zoom→확대/축소 — 성계→행성계, 줌→확대/축소 |
| 36 | `common:fields.graphics.system_zoom_preset_3.description` | Zoom preset F3 for system view | 성계 화면의 F3 줌 프리셋입니다. | **행성계 화면의 F3 확대/축소 프리셋입니다.** | System→행성계 + Zoom→확대/축소 — 성계→행성계, 줌→확대/축소 |
| 37 | `common:fields.graphics.system_zoom_preset_4.description` | Zoom preset F4 for system view | 성계 화면의 F4 줌 프리셋입니다. | **행성계 화면의 F4 확대/축소 프리셋입니다.** | System→행성계 + Zoom→확대/축소 — 성계→행성계, 줌→확대/축소 |
| 38 | `common:fields.graphics.system_zoom_preset_5.description` | Zoom preset F5 for system view | 성계 화면의 F5 줌 프리셋입니다. | **행성계 화면의 F5 확대/축소 프리셋입니다.** | System→행성계 + Zoom→확대/축소 — 성계→행성계, 줌→확대/축소 |
| 39 | `common:fields.graphics.ui_scale_ship.description` | This specifies the amount to scale the ship models in System View, 1.0 being default | 성계 화면의 함선 모델 크기 배율입니다. 기본값은 1.0입니다. | **행성계 화면의 함선 모델 크기 배율입니다. 기본값은 1.0입니다.** | System→행성계 — System을 행성계로 통일 |
| 40 | `common:fields.graphics.zoom.description` | This controls the maximum zoom distance in System View. Default is 5000. Higher values increase label distance | 성계 화면의 최대 줌 거리입니다. 기본값은 5000입니다. 값이 높을수록 이름표 표시 거리가 늘어납니다. | **행성계 화면의 최대 확대/축소 거리입니다. 기본값은 5000입니다. 값이 높을수록 레이블이 더 먼 거리까지 표시됩니다.** | System→행성계 + Zoom→확대/축소 + Fleet label→레이블 — 성계→행성계, 줌→확대/축소, 이름표→레이블. 설정 파일 주석 문장으로 정리 |
| 41 | `common:fields.shortcuts.show_system.label` | Go to System | 성계로 이동 | **행성계로 이동** | System→행성계 — 성계→행성계 (받침 없음 → "로") |
| 42 | `common:fields.shortcuts.show_system.description` | Go to System | 성계로 이동 | **행성계로 이동** | System→행성계 — 성계→행성계 (받침 없음 → "로") |
| 43 | `common:fields.shortcuts.ui_scaleshipdown.label` | System Ship Scale Down | 성계 함선 배율 감소 | **행성계 함선 배율 감소** | System→행성계 — 성계→행성계 |
| 44 | `common:fields.shortcuts.ui_scaleshipup.label` | System Ship Scale Up | 성계 함선 배율 증가 | **행성계 함선 배율 증가** | System→행성계 — 성계→행성계 |

### 6.3 Station → 스테이션 — 16건

공식 대조 — 공식 한국어 도움말 표기 `스테이션`

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 45 | `common:fields.graphics.interior_zoom_scale.label` | Station Interior Zoom Scale | 기지 내부 줌 배율 | **스테이션 내부 확대/축소 배율** | Station→스테이션 + Zoom→확대/축소 — 기지→스테이션, 줌→확대/축소 |
| 46 | `common:fields.graphics.interior_zoom_scale.description` | Station-interior zoom-out multiplier; 1 preserves native behavior. Default 2. | 기지 내부 축소 배율입니다. 1은 게임의 기본 동작을 유지합니다. 기본값은 2입니다. | **스테이션 내부에서 축소할 때 적용할 배율입니다. 1은 게임의 기본 동작을 유지합니다. 기본값은 2입니다.** | Station→스테이션 — 기지→스테이션. 설정 파일 주석 문장으로 정리 |
| 47 | `common:fields.patches.interiorzoomhooks.label` | Station Interior Zoom Hooks | 기지 내부 줌 후크 | **스테이션 내부 확대/축소 후크** | Station→스테이션 + Zoom→확대/축소 — 기지→스테이션, 줌→확대/축소 |
| 48 | `common:fields.patches.interiorzoomhooks.description` | Enable station-interior zoom hooks. | 기지 내부 줌 후크를 활성화합니다. | **스테이션 내부 확대/축소 후크를 활성화합니다.** | Station→스테이션 + Zoom→확대/축소 — 기지→스테이션, 줌→확대/축소 |
| 49 | `common:fields.shortcuts.show_stationexterior.label` | Station Exterior | 기지 외부 | **스테이션 외부** | Station→스테이션 — 기지→스테이션 |
| 50 | `common:fields.shortcuts.show_stationexterior.description` | Station Exterior | 기지 외부 | **스테이션 외부** | Station→스테이션 — 기지→스테이션 |
| 51 | `common:fields.shortcuts.show_stationinterior.label` | Station Interior | 기지 내부 | **스테이션 내부** | Station→스테이션 — 기지→스테이션 |
| 52 | `common:fields.shortcuts.show_stationinterior.description` | Station Interior | 기지 내부 | **스테이션 내부** | Station→스테이션 — 기지→스테이션 |
| 53 | `common:fields.shortcuts.toggle_cargo_station.label` | Toggle Station cargo preview | 기지 화물 미리보기 전환 | **스테이션 화물 미리보기 전환** | Station→스테이션 — 기지→스테이션 |
| 54 | `common:fields.shortcuts.toggle_cargo_station.description` | Whether to show Station cargo by default | 기지 화물을 기본으로 표시할지 전환합니다. | **스테이션 화물을 기본으로 표시할지 전환합니다.** | Station→스테이션 — 기지→스테이션 |
| 55 | `common:fields.ui.show_armada_cargo.description` | Set to true to always show the rewards for selected ships/stations | true로 설정하면 선택한 함선/기지의 보상을 항상 표시합니다. | **true로 설정하면 선택한 함선/스테이션의 보상을 항상 표시합니다.** | Station→스테이션 — 기지→스테이션 |
| 56 | `common:fields.ui.show_cargo_default.description` | Set to true to always show the rewards for selected ships/stations | true로 설정하면 선택한 함선/기지의 보상을 항상 표시합니다. | **true로 설정하면 선택한 함선/스테이션의 보상을 항상 표시합니다.** | Station→스테이션 — 기지→스테이션 |
| 57 | `common:fields.ui.show_hostile_cargo.description` | Set to true to always show the rewards for selected ships/stations | true로 설정하면 선택한 함선/기지의 보상을 항상 표시합니다. | **true로 설정하면 선택한 함선/스테이션의 보상을 항상 표시합니다.** | Station→스테이션 — 기지→스테이션 |
| 58 | `common:fields.ui.show_player_cargo.description` | Set to true to always show the rewards for selected ships/stations | true로 설정하면 선택한 함선/기지의 보상을 항상 표시합니다. | **true로 설정하면 선택한 함선/스테이션의 보상을 항상 표시합니다.** | Station→스테이션 — 기지→스테이션 |
| 59 | `common:fields.ui.show_station_cargo.label` | Show Station Cargo | 기지 화물 표시 | **스테이션 화물 표시** | Station→스테이션 — 기지→스테이션 |
| 60 | `common:fields.ui.show_station_cargo.description` | Set to true to always show the rewards for selected ships/stations | true로 설정하면 선택한 함선/기지의 보상을 항상 표시합니다. | **true로 설정하면 선택한 함선/스테이션의 보상을 항상 표시합니다.** | Station→스테이션 — 기지→스테이션 |

### 6.4 Zoom → 확대/축소 — 31건

공식 대조 — 모드 전용 UI 용어(사용자 확정)

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 61 | `common:fields.graphics.zoom_label_player_threshold.description` | Normalized zoom crossover used when player fleet label detail is "threshold"; 0 is always compact and 1 is always expanded | 상세도가 threshold일 때 전환할 정규화된 줌 값입니다. 0은 항상 간략히, 1은 항상 자세히 표시합니다. | **상세도가 "threshold"일 때 전환할 정규화된 확대/축소 값입니다. 0은 항상 간략히, 1은 항상 자세히 표시합니다.** | Zoom→확대/축소 + 1차 수정 유지 — 1차 수정(따옴표 복원) 유지 + 용어·표기 통일 |
| 62 | `common:fields.graphics.zoom_label_non_player_threshold.description` | Normalized zoom crossover used when non-player fleet label detail is "threshold"; 0 is always compact and 1 is always expanded | 상세도가 threshold일 때 전환할 정규화된 줌 값입니다. 0은 항상 간략히, 1은 항상 자세히 표시합니다. | **상세도가 "threshold"일 때 전환할 정규화된 확대/축소 값입니다. 0은 항상 간략히, 1은 항상 자세히 표시합니다.** | Zoom→확대/축소 + 1차 수정 유지 — 1차 수정(따옴표 복원) 유지 + 용어·표기 통일 |
| 63 | `common:dropdownOptionDescriptions.fleetLabelDetail.threshold` | Switch from expanded to compact at the configured zoom threshold | 설정한 줌 임계값에서 자세한 표시를 간략한 표시로 전환 | **설정한 확대/축소 임계값에서 자세한 표시를 간략한 표시로 전환** | Zoom→확대/축소 — 줌 임계값→확대/축소 임계값 |
| 64 | `common:fields.graphics.haven_zoom.label` | Maximum Haven Zoom | 헤이븐 최대 줌 | **헤이븐 최대 확대/축소 거리** | Zoom→확대/축소 — 최대 줌→최대 확대/축소 거리(거리 값이므로 "거리" 유지) |
| 65 | `common:fields.graphics.keyboard_zoom_speed.label` | Keyboard Zoom Speed | 키보드 줌 속도 | **키보드 확대/축소 속도** | Zoom→확대/축소 — 줌→확대/축소 |
| 66 | `common:fields.graphics.system_zoom_preset_1.label` | F1 Zoom Preset | F1 줌 프리셋 | **F1 확대/축소 프리셋** | Zoom→확대/축소 — 줌→확대/축소 |
| 67 | `common:fields.graphics.system_zoom_preset_2.label` | F2 Zoom Preset | F2 줌 프리셋 | **F2 확대/축소 프리셋** | Zoom→확대/축소 — 줌→확대/축소 |
| 68 | `common:fields.graphics.system_zoom_preset_3.label` | F3 Zoom Preset | F3 줌 프리셋 | **F3 확대/축소 프리셋** | Zoom→확대/축소 — 줌→확대/축소 |
| 69 | `common:fields.graphics.system_zoom_preset_4.label` | F4 Zoom Preset | F4 줌 프리셋 | **F4 확대/축소 프리셋** | Zoom→확대/축소 — 줌→확대/축소 |
| 70 | `common:fields.graphics.system_zoom_preset_5.label` | F5 Zoom Preset | F5 줌 프리셋 | **F5 확대/축소 프리셋** | Zoom→확대/축소 — 줌→확대/축소 |
| 71 | `common:fields.graphics.use_presets_as_default.description` | After using a zoom preset it will be set as default zoom | 줌 프리셋을 사용하면 해당 값을 기본 줌으로 설정합니다. | **확대/축소 프리셋을 사용하면 해당 배율을 기본값으로 설정합니다.** | Zoom→확대/축소 — 줌→확대/축소, "기본 줌"→"기본값"(설정 파일 주석과 통일) |
| 72 | `common:fields.graphics.zoom.label` | Maximum Zoom | 최대 줌 | **최대 확대/축소 거리** | Zoom→확대/축소 — Maximum Zoom은 거리 값 → "최대 확대/축소 거리" |
| 73 | `common:fields.patches.havenzoomhooks.label` | Haven Zoom Hooks | 헤이븐 줌 후크 | **헤이븐 확대/축소 후크** | Zoom→확대/축소 — 줌→확대/축소 |
| 74 | `common:fields.patches.havenzoomhooks.description` | Enable Haven zoom hooks. | 헤이븐 줌 후크를 활성화합니다. | **헤이븐 확대/축소 후크를 활성화합니다.** | Zoom→확대/축소 — 줌→확대/축소 |
| 75 | `common:fields.patches.zoomhooks.label` | Zoom Hooks | 줌 후크 | **확대/축소 후크** | Zoom→확대/축소 — 줌→확대/축소 |
| 76 | `common:fields.shortcuts.set_zoom_default.label` | Set default zoom | 기본 줌 설정 | **기본 확대/축소 설정** | Zoom→확대/축소 — 줌→확대/축소 |
| 77 | `common:fields.shortcuts.set_zoom_preset1.label` | Set zoom preset F1 | F1 줌 프리셋 설정 | **F1 확대/축소 프리셋 설정** | Zoom→확대/축소 — 줌→확대/축소 |
| 78 | `common:fields.shortcuts.set_zoom_preset2.label` | Set zoom preset F2 | F2 줌 프리셋 설정 | **F2 확대/축소 프리셋 설정** | Zoom→확대/축소 — 줌→확대/축소 |
| 79 | `common:fields.shortcuts.set_zoom_preset3.label` | Set zoom preset F3 | F3 줌 프리셋 설정 | **F3 확대/축소 프리셋 설정** | Zoom→확대/축소 — 줌→확대/축소 |
| 80 | `common:fields.shortcuts.set_zoom_preset4.label` | Set zoom preset F4 | F4 줌 프리셋 설정 | **F4 확대/축소 프리셋 설정** | Zoom→확대/축소 — 줌→확대/축소 |
| 81 | `common:fields.shortcuts.set_zoom_preset5.label` | Set zoom preset F5 | F5 줌 프리셋 설정 | **F5 확대/축소 프리셋 설정** | Zoom→확대/축소 — 줌→확대/축소 |
| 82 | `common:fields.shortcuts.zoom_max.label` | Zoom max | 최대 줌 | **최대 확대/축소 거리** | Zoom→확대/축소 — 줌→확대/축소 |
| 83 | `common:fields.shortcuts.zoom_min.label` | Zoom min | 최소 줌 | **최소 확대/축소 거리** | Zoom→확대/축소 — 줌→확대/축소. 거리 값이므로 "거리"를 붙여 "최대" 항목과 짝을 맞춤 |
| 84 | `common:fields.shortcuts.zoom_preset1.label` | Zoom preset F1 | F1 줌 프리셋 | **F1 확대/축소 프리셋** | Zoom→확대/축소 — 줌→확대/축소 |
| 85 | `common:fields.shortcuts.zoom_preset2.label` | Zoom preset F2 | F2 줌 프리셋 | **F2 확대/축소 프리셋** | Zoom→확대/축소 — 줌→확대/축소 |
| 86 | `common:fields.shortcuts.zoom_preset3.label` | Zoom preset F3 | F3 줌 프리셋 | **F3 확대/축소 프리셋** | Zoom→확대/축소 — 줌→확대/축소 |
| 87 | `common:fields.shortcuts.zoom_preset4.label` | Zoom preset F4 | F4 줌 프리셋 | **F4 확대/축소 프리셋** | Zoom→확대/축소 — 줌→확대/축소 |
| 88 | `common:fields.shortcuts.zoom_preset5.label` | Zoom preset F5 | F5 줌 프리셋 | **F5 확대/축소 프리셋** | Zoom→확대/축소 — 줌→확대/축소 |
| 89 | `common:fields.shortcuts.zoom_reset.label` | Reset zoom | 줌 초기화 | **확대/축소 초기화** | Zoom→확대/축소 — 줌→확대/축소 |
| 90 | `config:subgroups.graphics.zoom` | Zoom | 줌 | **확대/축소** | Zoom→확대/축소 — 하위 그룹 이름 통일 |
| 91 | `config:subgroups.shortcuts.zoom_presets` | Zoom & Presets | 줌 및 프리셋 | **확대/축소 및 프리셋** | Zoom→확대/축소 — 하위 그룹 이름 통일 |

### 6.5 Fleet label → 레이블 — 9건

공식 대조 — 모드 전용 UI 용어(사용자 확정)

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 92 | `common:dropdownOptionDescriptions.fleetLabelDetail.compact` | Always show compact fleet labels | 항상 간략한 함대 이름표 표시 | **항상 간략한 함대 레이블 표시** | Fleet label→레이블 — 이름표→레이블 |
| 93 | `common:dropdownOptionDescriptions.fleetLabelDetail.expanded` | Always show long fleet labels | 항상 자세한 함대 이름표 표시 | **항상 자세한 함대 레이블 표시** | Fleet label→레이블 — 이름표→레이블 |
| 94 | `common:fields.graphics.zoom_label_non_player_detail.label` | Non-player Fleet Label Detail | 비플레이어 함대 이름표 상세도 | **비플레이어 함대 레이블 상세도** | Fleet label→레이블 — 이름표→레이블 |
| 95 | `common:fields.graphics.zoom_label_non_player_detail.description` | Label detail shown for non-player and unknown fleets in System View | 성계 화면에서 비플레이어 및 알 수 없는 함대 이름표에 표시할 정보량입니다. | **행성계 화면에서 비플레이어 및 알 수 없는 함대에 표시할 레이블 상세도입니다.** | Fleet label→레이블 + System→행성계 — 이름표→레이블, 성계→행성계 |
| 96 | `common:fields.graphics.zoom_label_non_player_threshold.label` | Non-player Fleet Label Threshold | 비플레이어 함대 이름표 임계값 | **비플레이어 함대 레이블 임계값** | Fleet label→레이블 — 이름표→레이블 |
| 97 | `common:fields.graphics.zoom_label_player_detail.label` | Player Fleet Label Detail | 플레이어 함대 이름표 상세도 | **플레이어 함대 레이블 상세도** | Fleet label→레이블 — 이름표→레이블 |
| 98 | `common:fields.graphics.zoom_label_player_detail.description` | Label detail shown for player fleets in System View | 성계 화면에서 플레이어 함대 이름표에 표시할 정보량입니다. | **행성계 화면에서 플레이어 함대에 표시할 레이블 상세도입니다.** | Fleet label→레이블 + System→행성계 — 이름표→레이블, 성계→행성계, 설정 파일 주석 문장으로 정리 |
| 99 | `common:fields.graphics.zoom_label_player_threshold.label` | Player Fleet Label Threshold | 플레이어 함대 이름표 임계값 | **플레이어 함대 레이블 임계값** | Fleet label→레이블 — 이름표→레이블 |
| 100 | `config:subgroups.graphics.fleet_labels` | Fleet Labels | 함대 이름표 | **함대 레이블** | Fleet label→레이블 — 하위 그룹 이름 통일 |

### 6.6 Bookmarks → 북마크 / Lookup → 조회 — 4건

공식 대조 — 모드 전용 UI 용어(사용자 확정)

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 101 | `common:fields.shortcuts.show_bookmarks.label` | Show Bookmarks | 즐겨찾기 표시 | **북마크 표시** | Bookmarks→북마크 — 즐겨찾기→북마크 |
| 102 | `common:fields.shortcuts.show_bookmarks.description` | Show Bookmarks | 즐겨찾기 표시 | **북마크 표시** | Bookmarks→북마크 — 즐겨찾기→북마크 |
| 103 | `common:fields.shortcuts.show_lookup.label` | Show bookmark lookup screen | 즐겨찾기 검색 화면 표시 | **북마크 조회 화면 표시** | Bookmarks→북마크 + Lookup→조회 — 즐겨찾기→북마크, 검색 화면→조회 화면 |
| 104 | `common:fields.shortcuts.show_lookup.description` | ⚠️ EXPERIMENTAL: Shows the bookmark->lookup screen | ⚠️ 실험 기능: 즐겨찾기 검색 화면을 표시합니다. | **⚠️ 실험 기능: 북마크 조회 화면을 표시합니다.** | Bookmarks→북마크 + Lookup→조회 — 즐겨찾기→북마크, 검색 화면→조회 화면. 설정 파일 주석의 "북마크->조회 화면"과 통일 |

### 6.7 Q Trials → Q의 재판 — 3건

공식 대조 — 공식 한국어 도움말 표기는 `Q의 재판` — 사용자 지정 `Q의 재판` 유지(§7-1)

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 105 | `common:fields.shortcuts.show_qtrials.label` | Go to Q Trials | Q의 시련으로 이동 | **Q의 재판으로 이동** | Q Trials→Q의 재판 — Q의 시련→Q의 재판 |
| 106 | `common:fields.shortcuts.show_qtrials.description` | Go to Q Trials | Q의 시련으로 이동 | **Q의 재판으로 이동** | Q Trials→Q의 재판 — Q의 시련→Q의 재판 |
| 107 | `common:fields.ui.hud_q_trials.label` | Q Trials | Q의 시련 | **Q의 재판** | Q Trials→Q의 재판 — Q의 시련→Q의 재판 |

### 6.8 Scrap Yard → 고철 처리장 — 2건

공식 대조 — 공식 한국어 도움말 표기 `고철 처리장`

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 108 | `common:fields.shortcuts.show_scrapyard.label` | Go to Scrap Yard | 해체장으로 이동 | **고철 처리장으로 이동** | Scrap Yard→고철 처리장 — 해체장→고철 처리장 (받침 있음 → "으로") |
| 109 | `common:fields.shortcuts.show_scrapyard.description` | Go to Scrap Yard | 해체장으로 이동 | **고철 처리장으로 이동** | Scrap Yard→고철 처리장 — 해체장→고철 처리장 |

### 6.9 Peace Shields → 휴전 방어막 — 2건

공식 대조 — 공식 한국어 도움말 표기 `휴전 방어막`

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 110 | `common:fields.shortcuts.show_shields.description` | Open the Peace Shield selection popup | 평화 보호막 선택 창을 엽니다. | **휴전 방어막 선택 팝업을 엽니다.** | Peace Shields→휴전 방어막 + 1차 수정 유지 — 1차 수정(팝업 표기) 유지 + 용어·표기 통일 |
| 111 | `common:fields.shortcuts.show_shields.label` | Go to Shields (Peace Shields) | 평화 보호막으로 이동 | **휴전 방어막으로 이동** | Peace Shields→휴전 방어막 — 평화 보호막→휴전 방어막 |

### 6.10 Galaxy → 은하계 — 9건

공식 대조 — 공식 한국어 도움말 표기 `은하계`

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 112 | `common:fields.shortcuts.show_galaxy_native.label` | Go to Galaxy (Native) | 은하로 이동 (기본) | **은하계로 이동 (게임 기본)** | Galaxy→은하계 + 1차 수정 유지 — 1차 수정(게임 기본) 유지 + 용어·표기 통일 |
| 113 | `common:fields.shortcuts.show_galaxy_native.description` | Go to Galaxy (Native) | 은하로 이동 (기본) | **은하계로 이동 (게임 기본)** | Galaxy→은하계 + 1차 수정 유지 — 1차 수정(게임 기본) 유지 + 용어·표기 통일 |
| 114 | `common:fields.graphics.galactic_anomaly_timer.label` | Galactic Anomaly Timer | 은하 이상 현상 타이머 | **은하계 이상 현상 타이머** | Galaxy→은하계 — 은하 이상 현상→은하계 이상 현상 |
| 115 | `common:fields.graphics.galactic_anomaly_timer.description` | Show the remaining Galactic Anomaly time below Help All, Engage, and Claim | 모두 돕기, 교전, 수령 아래에 은하 이상 현상의 남은 시간을 표시합니다. | **모두 돕기, 교전, 수령 아래에 은하계 이상 현상의 남은 시간을 표시합니다.** | Galaxy→은하계 — 은하 이상 현상→은하계 이상 현상 |
| 116 | `common:fields.patches.galacticanomalytimerhooks.label` | Galactic Anomaly Timer Hooks | 은하 이상 현상 타이머 후크 | **은하계 이상 현상 타이머 후크** | Galaxy→은하계 — 은하 이상 현상→은하계 이상 현상 |
| 117 | `common:fields.shortcuts.show_galaxy.label` | Go to Galaxy | 은하로 이동 | **은하계로 이동** | Galaxy→은하계 — 은하→은하계 (받침 없음 → "로") |
| 118 | `common:fields.shortcuts.show_galaxy.description` | Go to Galaxy | 은하로 이동 | **은하계로 이동** | Galaxy→은하계 — 은하→은하계 |
| 119 | `common:fields.ui.disable_galaxy_chat.label` | Disable Galaxy Chat | 은하 채팅 비활성화 | **은하계 채팅 비활성화** | Galaxy→은하계 — 은하 채팅→은하계 채팅 |
| 120 | `common:fields.ui.disable_galaxy_chat.description` | Change to true to remove Galaxy Chat from the game | true로 설정하면 게임에서 은하 채팅을 제거합니다. | **true로 설정하면 게임에서 은하계 채팅을 제거합니다.** | Galaxy→은하계 — 은하 채팅→은하계 채팅 |

### 6.11 node → 노드 — 2건

공식 대조 — 공식 한국어 도움말 표기 `광산 노드` / `노드`

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 121 | `common:fields.ui.disable_preview_locate.description` | Stop locate working when ship or node previews are displayed | 함선 또는 채굴 지점 미리보기 표시 중 위치 찾기를 차단합니다. | **함선 또는 노드 미리보기 표시 중 위치 찾기를 차단합니다.** | node→노드 — 채굴 지점→노드. 공식 한국어 도움말 "채굴 방법"이 광산 노드/노드로 표기 |
| 122 | `common:fields.ui.disable_preview_recall.description` | Stop recall working when ship or node previews are displayed | 함선 또는 채굴 지점 미리보기 표시 중 귀환을 차단합니다. | **함선 또는 노드 미리보기 표시 중 귀환을 차단합니다.** | node→노드 — 채굴 지점→노드. 공식 한국어 도움말 "채굴 방법"이 광산 노드/노드로 표기 |

### 6.12 Away Team → 원정 팀 — 4건

공식 대조 — 공식 한국어 도움말 표기 `원정 팀`

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 123 | `common:fields.sync.away_assignments.label` | Away Assignments | 원정 임무 | **원정 팀 임무** | Away Team→원정 팀 + 1차 수정 유지 — 1차 수정(원정팀 임무) 유지 + 용어·표기 통일 |
| 124 | `common:fields.shortcuts.show_awayteam.label` | Show Away Team | 원정팀 표시 | **원정 팀 표시** | Away Team→원정 팀 — 원정팀→원정 팀. 공식 한국어 도움말 문서 제목·본문이 "원정 팀" |
| 125 | `common:fields.shortcuts.show_awayteam.description` | Show Away Team | 원정팀 표시 | **원정 팀 표시** | Away Team→원정 팀 — 원정팀→원정 팀. 공식 한국어 도움말 문서 제목·본문이 "원정 팀" |
| 126 | `common:fields.sync.away_assignments.description` | Do you want to sync away team assignment data? | 원정팀 임무 데이터를 동기화할지 설정합니다. | **원정 팀 임무 데이터를 동기화할지 설정합니다.** | Away Team→원정 팀 — 원정팀→원정 팀. 공식 한국어 도움말 문서 제목·본문이 "원정 팀" |

### 6.13 Temporal Disruptor → 시간 분열기 — 4건

공식 대조 — 공식 한국어 도움말 표기 `시간 분열기`

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 127 | `temporal:artifacts.columns.disruptors` | Disruptors | 교란기 | **분열기** | Temporal Disruptor→시간 분열기 — Disruptors → 분열기(표 머리글이라 짧게). 공식 표기 "시간 분열기" |
| 128 | `temporal:page.title` | Temporal Disruptor Calculator | 시간 교란기 계산기 | **시간 분열기 계산기** | Temporal Disruptor→시간 분열기 — Temporal Disruptor 공식 한국어 표기는 "시간 분열기"(시간 교란기 아님) |
| 129 | `temporal:page.description` | Calculate Temporal Disruptors from your artifact inventory. | 보유 유물을 기준으로 시간 교란기 수를 계산합니다. | **보유 유물을 기준으로 시간 분열기 수를 계산합니다.** | Temporal Disruptor→시간 분열기 — 시간 교란기→시간 분열기. 공식 한국어 도움말 "시간 유물" |
| 130 | `temporal:summary.total` | Total TD: | 총 시간 교란기: | **총 시간 분열기:** | Temporal Disruptor→시간 분열기 — Total TD → 총 시간 분열기. 공식 표기 "시간 분열기" |

### 6.14 시간 유물 이름 → 공식 표기 — 9건

공식 대조 — 공식 한국어 도움말 `시간 유물` 문서의 유물 이름 15종

| # | 키 | 영문 원문 | 기존 번역 | 최종 번역 | 유형 및 사유 |
|---|---|---|---|---|---|
| 131 | `temporal:artifacts.names.boreth` | Boreth Time Crystal | 보레스 시간 수정 | **보레스 시간 크리스탈** | 유물 이름→공식 표기 — 공식 한국어 "보레스 시간 크리스탈"(시간 수정 아님) |
| 132 | `temporal:artifacts.names.chroniton` | Chroniton Sample | 크로니톤 표본 | **크로니톤 샘플** | 유물 이름→공식 표기 — 공식 한국어 "크로니톤 샘플"(표본 아님) |
| 133 | `temporal:artifacts.names.iconian` | Iconian Gateway | 아이코니아 관문 | **이코니언 게이트웨이** | 유물 이름→공식 표기 — 공식 한국어 "이코니언 게이트웨이"(아이코니아 관문 아님) |
| 134 | `temporal:artifacts.names.kosst` | Book of the Kosst Amojan | 코스트 아모잔의 책 | **코슷 아모잔의 책** | 유물 이름→공식 표기 — 공식 한국어 "코슷 아모잔의 책"(코스트 아모잔의 책 아님) |
| 135 | `temporal:artifacts.names.krulmuth` | Krulmuth-B Portal | 크룰무스-B 포털 | **Krulmuth-B 포털** | 유물 이름→공식 표기 — 공식 한국어는 고유명사 "Krulmuth-B"를 그대로 두고 "포털" |
| 136 | `temporal:artifacts.names.nero` | Nero's Trident | 네로의 삼지창 | **네로의 트라이던트** | 유물 이름→공식 표기 — 공식 한국어 "네로의 트라이던트"(삼지창 아님) |
| 137 | `temporal:artifacts.names.orb_emissary` | Orb of the Emissary | 사절의 구슬 | **사절의 구체** | 유물 이름→공식 표기 — 공식 한국어 "사절의 구체"(구슬 아님) |
| 138 | `temporal:artifacts.names.orb_prophecy` | Orb Of Prophecy | 예언의 구슬 | **예언의 구체** | 유물 이름→공식 표기 — 공식 한국어 "예언의 구체"(구슬 아님) |
| 139 | `temporal:artifacts.names.orb_time` | Orb Of Time | 시간의 구슬 | **시간의 구체** | 유물 이름→공식 표기 — 공식 한국어 "시간의 구체"(구슬 아님) |

## 7. 판단이 갈리거나 손대지 않은 항목

1. **Q Trials — 공식 `Q의 재판` ↔ 사용자 지정 `Q의 재판`** (3건). 공식 한국어 문서 제목·본문은 모두 `Q의 재판`입니다. 사용자가 직접 정한 `Q의 재판`을 그대로 반영했습니다. 바꾸려면 `show_qtrials.label/description`(→ `Q의 재판으로 이동`)과 `hud_q_trials.label`(→ `Q의 재판`) 3건만 교체하면 됩니다.
2. **Armada → 아르마다 유지**. 공식 문서는 혼용입니다 — 신규 문서(`오픈 아르마다`)는 `아르마다`, 구 문서(`함대에 대하여`, `함대 대상`, `편대 함대`)는 `함대`입니다. 이 게임에서 Fleet도 `함대`라 `함대`로 옮기면 `플레이어 함대`(Fleet)와 충돌하므로 `아르마다`를 유지했습니다. 공식이 `함대`로 통일되면 13건을 일괄 교체하면 됩니다.
3. **Veil → 베일 유지**. 공식 문서 본문이 `베일`, `베일 채팅`입니다(문서 제목만 기계번역인 `장막`). 직전 안에 있던 `장막 채팅` 변경 2건은 철회했습니다.
4. **Haven → 헤이븐 유지** (12건). 공식 Google Play 한국어 업데이트 문안은 `신규 행성 기지 Haven`, 고객지원 문서 목록은 `행성 기지`로, 한글 정식 명칭이 확정되지 않았습니다. 커뮤니티·국내 공략에서 통용되는 `헤이븐`을 유지했습니다.
5. **Discovery → 디스커버리 유지** (1건, `auto_confirm_discovery.label`). 원문 설명이 `This setting is not used`라 무엇을 가리키는지 확정할 수 없고, 공식 표기도 확인되지 않았습니다.
6. `common:fields.ui.hud_*.description` 5건 — 워크숍은 `auto, show 또는 hide`, 설정 파일 주석은 같은 항목을 `auto, always 또는 never`로 설명합니다. 실제 허용값(원본 스키마) 확인이 필요해 현행 유지.
7. `common:dropdownOptions.soft` — `부드러운 소리`. 알림음 종류 이름인지 확인 필요.
8. `Janeway's Pocket Watch`(제인웨이의 회중시계), `Krenim Time Weapon`(크레님 시간 무기) — 공식 `시간 유물` 문서의 15종 목록에 없어 공식 표기를 확인하지 못했습니다.
9. `Exocomp`(엑소콤프), `Outposts`(전초기지), `Forbidden Tech`(금지된 기술)는 워크숍 표기가 이미 공식과 같아 변경하지 않았습니다. `전초 기지`처럼 공식이 띄어 쓰는 자리도 있으나 문서 제목은 `전초기지 통제 센터`라 붙여쓰기를 유지했습니다.

## 8. 파일과 적용 방법

| 파일 | 내용 |
|---|---|
| [`modconfig-ko-fixes.json`](modconfig-ko-fixes.json) | 최종 수정 139건. 사이트 `Download JSON`과 동일 포맷(`_meta` + `translations` 중첩 구조, 바뀐 잎만) |
| [`modconfig-ko-review.md`](modconfig-ko-review.md) | 이 문서 |
| `modconfig-ko-all.json` | 765개 전체 추출본(키·영문 원문·현재 번역). 참고용이므로 저장소 미포함 |

워크숍 화면에는 번역 diff를 불러오는 기능이 없습니다(내보내기만 있음). 따라서 이 파일은 (1) 워크숍에서 항목을 직접 입력해 반영하거나, (2) 번역 유지보수자에게 그대로 전달하는 용도입니다. 외부로 전송·제출한 것은 없습니다.

### 검증

`modconfig-ko-fixes.json`에 대해 아래 항목을 확인했고 **오류 0건**입니다. 점검에 쓴 스크립트는 저장소에 포함하지 않았습니다.

| 점검 항목 | 결과 |
|---|---|
| JSON 문법 | 정상 |
| `_meta.changedStrings`(139)와 실제 변경 잎 수 일치 | 일치 |
| 변경한 키가 원본 `en` 항목에 존재 | 전부 존재 |
| `{{...}}` 플레이스홀더가 원문과 일치 | 일치(누락·깨짐 0건) |
| 원문 따옴표 값(`"threshold"`, `"*"`) 보존 | 보존 |
| 용어 잔여(§1 표의 17종) | 0건 |
| 이 문서의 건수와 일치 | 일치 |

```
_meta 형식 예시
{
  "_meta": { "format": "stfc-mod-config-translation-diff", "version": 1, "locale": "ko",
             "language": "한국어", "baseLocale": "en", "generatedAt": "...", "changedStrings": 139 },
  "translations": { "common": { "fields": { "graphics": { "zoom": { "label": "최대 확대/축소 거리" } } } } }
}
```
