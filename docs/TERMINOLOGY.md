# 용어 및 번역 기준

게임 용어는 Scopely의 [한국어 도움말 센터](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/)에 실린 표기를 우선합니다.
공식 표기가 있는 용어는 아래 "확정 표기"대로만 쓰고, 같은 뜻의 다른 표기는 쓰지 않습니다.
모드에만 있는 UI 용어(확대/축소, 레이블, 북마크, 조회, 패치)는 이 저장소에서 정한 표기를 따릅니다.
설정 키·코드 식별자·설정값·플레이스홀더는 호환성을 위해 번역하지 않습니다.

## 번역 원칙

- 같은 뜻에는 표기 하나만 씁니다. 아래 표의 "쓰지 않는 표기"가 보이면 고칩니다.
- 공식 한국어 표기가 있으면 그대로 쓰고, 없으면 의미를 살려 옮기며 필요할 때 원문을 괄호로 병기합니다.
- 설정 파일 주석은 "~합니다"로 끝나는 설명문으로, 레이블·버튼은 짧은 명사형으로 씁니다.
- 치환한 뒤에는 받침에 따른 조사와 어미를 문장마다 확인합니다(`레이블이`, `확대/축소를`, `원정 팀을`).
- 새 표기를 정하면 먼저 이 문서의 표에 추가하고, 그다음 번역에 반영합니다.

## 모드 UI 표기

게임 공식 표기가 없어 이 저장소에서 정한 용어입니다.

| 영문 | 표기 | 쓰지 않는 표기 |
| --- | --- | --- |
| Zoom | 확대/축소 | 줌 |
| Fleet label | 레이블 | 이름표 |
| Bookmarks / Lookup | 북마크 / 조회 | 즐겨찾기 / 검색 화면 |
| Patches (Hooks) | 패치 | 후크 |
| Mirror / Mirror space | 미러 | 거울, 미러 우주선 |

값이 거리나 배율일 때는 `최대 확대/축소 거리`, `확대/축소 배율`, `F1 확대/축소 프리셋`처럼 뒤에 붙여 씁니다.
조사가 붙는 자리는 받침에 맞춰 다듬습니다(`패치가`, `베일 채팅이`, `레이블이`). 개발 문서에서 코드의 후킹을 설명할 때는 `후크`를 그대로 씁니다.
`Mirror`·`Mirror space`는 `미러`로 옮기고 `거울`은 쓰지 않습니다. Scopely 한국어 도움말의 [미러 우주](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7954-the-mirror-universe/) 표기에 따라 `Mirror Space Timer`는 `미러 우주 타이머`, 설명문은 `미러 우주의 남은 시간을 표시합니다.`로 씁니다(2026-12-24 결정). `미러 우주선`은 `우주선`으로 잘못 읽히므로 쓰지 않고 `미러 우주 함선`으로 씁니다.

## 게임 용어

| 영문 | 표기 | 쓰지 않는 표기 | 공식 한국어 참고 자료 |
| --- | --- | --- | --- |
| Star Trek Fleet Command | 스타트렉 플릿 커맨드 | — | [게임 플레이 안내](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/2943-how-do-i-play/) |
| Alliance | 동맹 | — | [동맹 및 함대](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/section/1604-alliances/) |
| Armada | 함대 | 아르마다 (`오픈 아르마다` 제외) | [함대](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/section/2209-armadas/) |
| Artifact / Artifact Gallery | 유물 / 유물 갤러리 | — | [유물 갤러리](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7270-artifact-gallery/) |
| Temporal Artifact | 시간 유물 | — | [시간 유물](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7867-temporal-artifacts/) |
| Temporal Disruptor | 시간 분열기 | 시간 교란기 | [시간 유물](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7867-temporal-artifacts/) |
| Away Team | 원정 팀 | 원정팀 | [원정 팀](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/5557-away-teams/) |
| Faction | 진영 | — | [진영](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/section/1606-factions/) |
| Reputation | 명성 | 평판, 레벨 | [명성 기준점](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7046-reputation-locks/) |
| Station | 스테이션 | 기지 | [게임 플레이 안내](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/2943-how-do-i-play/) |
| System | 행성계 | 성계 | [지도 내비게이션](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/3765-map-navigation/) |
| Galaxy | 은하계 | 은하 | [지도 내비게이션](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/3765-map-navigation/) |
| node | 노드 | 채굴 지점 | [채굴 방법](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/3736-mining-guide/) |
| Instant warp | 즉시 워프 | 즉시 점프, 순간 점프, 자동 점프 | [USS 벤전스](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/8379-the-u-s-s-vengeance/) |
| Veil Chat | 베일 채팅 | 장막 채팅 | [베일](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/8590-the-veil/) |
| Territory Capture / Takeover | 영역 장악 / 점령전 | — | [영역 장악](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/section/1640-territory-capture/) |
| Galactic Anomaly | 은하계 이상 현상 | — | [은하계 이상 현상](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/8973-galactic-anomalies/) |
| Peace Shield | 휴전 방어막 | 평화 보호막 | [영역 장악 개요](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/5180-territory-capture-overview/) |
| Base Raid | 기지 공격 | — | [동맹 및 함대](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/section/1604-alliances/) |
| Daily Goals / Claim All | 일일 목표 / 일괄 수령 | 일괄 획득, 전체 획득 | [미션 및 일일 목표 안내](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/3735-missions-daily-goals-guide/), [전초기지 통제 센터](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/8646-outpost-control-center/) |
| Mission | 미션 | — | [미션 및 일일 목표 안내](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/3735-missions-daily-goals-guide/) |
| Forbidden Tech | 금지된 기술 | — | [금지된 기술](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7317-forbidden-technology/) |
| Field Training | 현장 훈련 | — | [보이저](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/8441-voyager/) |
| Outposts | 전초 기지 | — | [싱글 전초 기지](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/8645-solo-outposts/) |
| Exocomp | 엑소콤프 | — | [엑소콤프](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/5621-exocomps/) |
| Q Trials | Q의 재판 | Q의 시련, 큐의 재판 | [Q의 재판](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7316-q-s-trials/) |
| Scrap Yard | 고철 처리장 | 해체장 | [고철 처리장](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/4612-scrapyard/) |
| Ship / Mining / Refinery | 함선 / 채굴 / 정제소 | — | [함선](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/section/1605-ships/), [정제소](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7038-refinery/) |

`기지`는 Base(기지 공격)에만 쓰고, Station은 `스테이션`으로 씁니다.
`Armada`는 Scopely 한국어 도움말의 Armadas 섹션 글 12건 중 11건과 상위 분류 이름 `동맹 & 함대`가 `함대`를 쓰므로 `함대`로 통일했습니다(2026-12-19 결정). 게임 모드 이름인 `오픈 아르마다`만 공식 명칭대로 `아르마다`를 둡니다. modconfig 한국어 웹 번역의 `아르마다` 13건은 `docs/translations/modconfig-ko-fixes.json`(2026-12-19)에 `함대` 수정분으로 담았습니다.
`Reputation`은 공식 도움말 `명성 기준점`이 모든 문장에서 `명성`을 쓰고 `평판`·`레벨`은 쓰지 않으므로 `명성`으로 통일했습니다(2026-12-19 결정). 진영 명성 단계가 바뀔 때 뜨는 알림의 원문 `Faction Level Up`/`Faction Level Down`도 같은 계열이라 `진영 명성 상승`·`진영 명성 하락`으로 옮기고, 코드의 알림 제목(`src/mod/features/toasts.cc`)도 같은 표기로 맞췄습니다.
`Claim All`의 공식 도움말 표기는 `전체 획득`이지만, 모드 UI에서 쓰는 `수령`에 맞춰 `일괄 수령`으로 통일했습니다.
`Instant warp`의 원문 동작 이름은 `jump`이고 확정 표기는 `즉시 워프`입니다. 모드가 자동으로 고른 워프 동작을 행성계 경로 버튼에 미리 보여 주는 레이블은 `자동 워프`·`즉시 워프`로 적고 `자동 점프`는 쓰지 않습니다. 설정 키 `instant_warp_auto_jump`와 설정값 `"none"`/`"warp"`/`"jump"`는 코드 식별자이므로 그대로 둡니다.

## 시간 유물 명칭

시간 유물 이름은 Scopely 한국어 표기를 그대로 씁니다. 아래에 없는 유물은 공식 표기를 확인한 뒤 추가합니다.

| 영문 | 표기 | 공식 목록 |
| --- | --- | --- |
| The Great Eye of Ara | 아라의 위대한 눈 | 있음 |
| Orb of Prophecy | 예언의 구체 | 있음 |
| Orb of the Emissary | 사절의 구체 | 있음 |
| Orb of Time | 시간의 구체 | 있음 |
| Jaheelah | 자힐라 | 있음 |
| Nero's Trident | 네로의 트라이던트 | 있음 |
| Chroniton Sample | 크로니톤 샘플 | 있음 |
| La'an's 21st Century Watch | 라안의 21세기 시계 | 있음 |
| Temporal Observatory | 시간 관측소 | 있음 |
| Stone of Memory | 기억의 돌 | 있음 |
| Guardian of Forever | 영원의 수호자 | 있음 |
| Book of the Kosst Amojan | 코슷 아모잔의 책 | 있음 |
| Boreth Time Crystal | 보레스 시간 크리스탈 | 있음 |
| Iconian Gateway | 이코니언 게이트웨이 | 있음 |
| Krulmuth-B Portal | Krulmuth-B 포털 | 있음 |
| Janeway's Pocket Watch | 제인웨이의 회중시계 | 없음 |
| Krenim Time Weapon | 크레님 시간 무기 | 없음 |

`구슬`, `표본`, `관문`, `수정` 같은 표기는 쓰지 않습니다.

## 고유 이름 표기

| 원문 | 표기 | 공식 한국어 참고 | 비고 |
| --- | --- | --- | --- |
| Kir'Shara | Kir'Shara | [Kir'shara artifact](https://scopely.helpshift.com/hc/ko/19-star-trek-fleet-command/faq/7921-kir-shara-artifact/) | 한국어 도움말 문서 제목과 본문이 영문(`Kir'shara artifact`)이라 공식 한국어 표기는 확인되지 않습니다. 문서·설정 예제는 원문 표기 `Kir'Shara`(곧은 아포스트로피)로 통일했습니다(2026-12-19). modconfig 한국어 웹 번역의 `키르샤라` 6건은 다음 제출 때 맞출 후보로 남깁니다. |

## 배너·토스트 이벤트 분류

설정 사이트의 `bannerTypes`(설정에서 끄거나 Windows 알림으로 받을 배너 종류)와 `src/mod/features/toasts.cc`의 알림 제목을 2026-12-19에 39건 전수 대조해 한쪽 표기로 맞췄습니다.

- 알림 제목은 사용자가 실제로 보는 이름이므로 설정 사이트의 배너 이름을 알림 제목에 맞춥니다.
- 다만 전투 결과 4종(`Victory`, `ArmadaBattleWon`, `TakeoverVictory`, `AssaultVictory`)의 알림 제목에 붙는 느낌표(`!`)는 설정 사이트의 배너 이름에서는 뺍니다.
- 원문에 더 충실한 설정 사이트 표기(예: `Incoming Armada Attack` → `함대 공격 임박`, `Arena Time Left` → `아레나 남은 시간`)는 알림 제목 쪽을 고쳐 맞췄습니다.
- `Standard`는 알림 제목 `알림`에 맞춰 사이트의 `표준`을 `알림`으로 바꿨습니다.
- `Event`(→ `Tournament`), `DiplomacyUpdated`, `JoinedTakeover`, `CompetitorJoinedTakeover`, `AbandonedTerritory`, `Achievement`, `WarchestProgress`, `WarchestFull`은 알림 제목에 맞춰 사이트 표기를 고쳤습니다.

| `bannerTypes` 키 | 원문 | 설정 사이트 배너 이름 | 알림 제목(`toasts.cc`) | 비고 |
| --- | --- | --- | --- | --- |
| `Standard` | Standard | 알림 | 알림 | 일치 |
| `FactionWarning` | Faction Warning | 진영 경고 | 진영 경고 | 일치 |
| `FactionLevelUp` | Faction Level Up | 진영 명성 상승 | 진영 명성 상승 | 일치 |
| `FactionLevelDown` | Faction Level Down | 진영 명성 하락 | 진영 명성 하락 | 일치 |
| `FactionDiscovered` | Faction Discovered | 진영 발견 | 진영 발견 | 일치 |
| `IncomingAttackFaction` | Incoming Faction Attack | 진영 공격 임박 | 진영 공격 임박 | 일치 |
| `FleetBattle` | Fleet Battle | 함대 전투 | 함대 전투 | 일치 |
| `Victory` | Victory | 승리 | 승리! | 배너 이름은 느낌표를 뺀 형태 |
| `Defeat` | Defeat | 패배 | 패배 | 일치 |
| `Event` | Event | 이벤트 진행 상황 | 이벤트 진행 상황 | 일치 |
| `ArmadaCreated` | Armada Created | 함대 생성 | 함대 생성 | 일치 |
| `ArmadaCanceled` | Armada Canceled | 함대 취소 | 함대 취소 | 일치 |
| `ArmadaIncomingAttack` | Incoming Armada Attack | 함대 공격 임박 | 함대 공격 임박 | 일치 |
| `ArmadaBattleWon` | Armada Battle Won | 함대 승리 | 함대 승리! | 배너 이름은 느낌표를 뺀 형태 |
| `ArmadaBattleLost` | Armada Battle Lost | 함대 패배 | 함대 패배 | 일치 |
| `DiplomacyUpdated` | Diplomacy Updated | 외교 관계 변경 | 외교 관계 변경 | 일치 |
| `JoinedTakeover` | Joined Takeover | 영역 장악 참여 | 영역 장악 참여 | 일치 |
| `CompetitorJoinedTakeover` | Competitor Joined Takeover | 경쟁 동맹 영역 장악 참여 | 경쟁 동맹 영역 장악 참여 | 일치 |
| `AbandonedTerritory` | Abandoned Territory | 영역 포기 | 영역 포기 | 일치 |
| `TakeoverVictory` | Takeover Victory | 점령전 승리 | 점령전 승리! | 배너 이름은 느낌표를 뺀 형태 |
| `TakeoverDefeat` | Takeover Defeat | 점령전 패배 | 점령전 패배 | 일치 |
| `TreasuryProgress` | Treasury Progress | 금고 진행 상황 | 금고 진행 상황 | 일치 |
| `TreasuryFull` | Treasury Full | 금고 가득 참 | 금고 가득 참 | 일치 |
| `Achievement` | Achievement | 업적 달성 | 업적 달성 | 일치 |
| `AssaultVictory` | Assault Victory | 습격 승리 | 습격 승리! | 배너 이름은 느낌표를 뺀 형태 |
| `AssaultDefeat` | Assault Defeat | 습격 패배 | 습격 패배 | 일치 |
| `ChallengeComplete` | Challenge Complete | 도전 완료 | 도전 완료 | 일치 |
| `ChallengeFailed` | Challenge Failed | 도전 실패 | 도전 실패 | 일치 |
| `StrikeHit` | Strike Hit | 공격 성공 | 공격 성공 | 일치 |
| `StrikeDefeat` | Strike Defeat | 공격 실패 | 공격 실패 | 일치 |
| `WarchestProgress` | Warchest Progress | 전리품 상자 진행 상황 | 전리품 상자 진행 상황 | 일치 |
| `WarchestFull` | Warchest Full | 전리품 상자 가득 참 | 전리품 상자 가득 참 | 일치 |
| `PartialVictory` | Partial Victory | 부분 승리 | 부분 승리 | 일치 |
| `ArenaTimeLeft` | Arena Time Left | 아레나 남은 시간 | 아레나 남은 시간 | 일치 |
| `ChainedEventScored` | Chained Event Scored | 연속 이벤트 득점 | 연속 이벤트 득점 | 일치 |
| `FleetPresetApplied` | Fleet Preset Applied | 함대 프리셋 적용 | 함대 프리셋 적용 | 일치 |
| `SurgeWarmUpEnded` | Surge Warm-up Ended | 서지 준비 종료 | 서지 준비 종료 | 일치 |
| `SurgeHostileGroupDefeated` | Surge Hostile Group Defeated | 서지 적 그룹 격파 | 서지 적 그룹 격파 | 일치 |
| `SurgeTimeLeft` | Surge Time Left | 서지 남은 시간 | 서지 남은 시간 | 일치 |

2026-12-19 대조 결과 39건 중 35건이 글자까지 같고, 4건(느낌표를 뺀 전투 결과)만 배너 이름과 알림 제목이 느낌표 하나만 다릅니다.
이어 2026-12-19에는 사용자 결정에 따라 `StrikeHit`·`StrikeDefeat`의 `타격 성공`·`타격 패배`를 `공격 성공`·`공격 실패`로 통일했습니다. `src/mod/features/toasts.cc`와 설정 사이트의 `bannerTypes`를 같은 표기로 맞춥니다.

## 공식 표기가 확인되지 않은 이벤트 분류

다음 항목은 모드가 표시하는 알림 카테고리입니다. 공식 도움말에서 동일한 이벤트 분류 표기를 찾지 못해 의미 중심으로 옮겼습니다.

| 원문 이벤트 분류 | 이 저장소의 번역 | 참고 |
| --- | --- | --- |
| Treasury | 금고 | 의미 중심 번역 |
| Warchest | 전리품 상자 | 의미 중심 번역 |
| Surge | 서지 | 음역 |
| Dynamic Crisis | 동적 위기 | 의미 중심 번역 |

이 항목들은 잠정 번역이며 게임 클라이언트의 공식 한국어 명칭과 다를 수 있습니다.

## 코드 표기

한국어 문서·설정 예제·modconfig 번역에 이어 코드까지 같은 표기로 맞췄습니다. `src/mod/features/instant_warp.cc`가 행성계 경로 버튼 레이블로 직접 덮어쓰는 문자열도 `워프`·`즉시 워프`입니다(78행 주석, 164·167행). `점프`는 코드에서도 쓰지 않고, 설정 키 `instant_warp_auto_jump`와 설정값 `"none"`/`"warp"`/`"jump"`만 코드 식별자라 그대로 둡니다.
