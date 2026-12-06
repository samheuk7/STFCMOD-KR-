# 모드 설치

한국어 소스 변경이 포함된 별도 바이너리는 아직 배포하지 않습니다. 이 저장소의 한국어 런처 문구와 Windows 알림 변경을 사용하려면
이 저장소의 소스를 빌드해야 합니다. 빌드 방법은 [기여 안내](../CONTRIBUTING.md)를 참고하세요.

원본 모드를 설치하려면 [upstream 릴리스 목록](https://github.com/STFC-Mod/mod/releases/)에서 빌드를 다운로드하세요.
**Assets**를 펼쳐 파일을 확인합니다. 버전이 표시된 ZIP과 표시되지 않은 ZIP에는 같은 파일이 들어 있습니다.

릴리스 버전이 게임 업데이트와 호환되지 않으면
[upstream 릴리스 목록](https://github.com/STFC-Mod/mod/releases/)에서 최신 수정 버전을 확인하세요.

플랫폼을 선택하세요: [Windows](#install-on-windows), [macOS](#install-on-macos) 또는 [Wine](#install-under-wine).

<a id="install-on-windows"></a>
## Windows에 설치

기존 모드 파일을 교체하기 전에 게임을 종료하세요.

1. `stfc-community-mod.zip`을 다운로드하고 압축을 풀어 `version.dll`을 꺼냅니다.
2. `prime.exe`가 있는 게임 폴더를 엽니다.
3. `version.dll`을 `prime.exe`와 같은 폴더에 둡니다.
4. 게임을 실행합니다. 모드가 로드되면 `community_patch.log`가 생성되고, 설정 파일이 없을 경우 새로 만들어집니다.
5. 기본값을 변경하려면 [설정 변경](#change-settings)을 참고하세요.

일반적인 게임 폴더 경로:

```text
C:\Games\Star Trek Fleet Command\Star Trek Fleet Command\default\game
```

게임이 다른 위치에 설치되어 있다면 [Windows 게임 폴더 찾기](#find-the-windows-game-folder)를 참고하세요.
`version.dll`을 공식 런처 폴더에 두지 마세요. 런처와 게임 업데이트가 작동하지 않을 수 있습니다.

검증된 다운로드인지 확인하려면
[Windows DLL 검증 안내](https://github.com/STFC-Mod/mod/blob/dev/docs/WINDOWS_DLL_PROVENANCE.md)를 참고하세요.

<a id="install-on-macos"></a>
## macOS에 설치

현재 소스 빌드는 **macOS 14.6 이상**이 필요합니다.
다운로드한 릴리스의 요구 사항도 확인하세요.

1. `stfc-community-mod-installer.dmg`를 다운로드합니다.
2. DMG를 열고 **STFC Community Mod**를 **Applications**로 드래그합니다.
3. **STFC Community Mod**를 엽니다. macOS가 앱 실행을 차단하면 **시스템 설정 > 개인정보 보호 및 보안 > 그래도 열기**를 선택합니다.
4. 이 런처에서 게임을 실행합니다. 메시지가 나타나면 모드에 필요한 권한을 추가하기 위해 게임의 서명을 다시 하도록 허용합니다.
5. 기본값을 변경하려면 [설정 변경](#change-settings)을 참고하세요.

게임을 실행할 때마다 Community Mod 런처를 사용하세요. 공식 런처에서 게임을 시작하면 모드가 로드되지 않습니다.
게임 업데이트로 필요한 권한이 제거될 수 있으며, 이 경우 Community Mod 런처가 다시 서명하도록 요청할 수 있습니다.

<a id="install-under-wine"></a>
## Wine에서 설치

Windows용 모드를 사용하고 [Windows 설치 절차](#install-on-windows)를 따르세요.
게임 폴더는 Wine 프리픽스 안에 있으며, 보통 다음 경로에 있습니다.

```text
drive_c/Games/Star Trek Fleet Command/Star Trek Fleet Command/default/game
```

`winecfg` 또는 런처의 실행 환경 설정에서 `version` DLL 재정의를 **native, then builtin**으로 설정하세요.
게임을 실행하기 전에 다음 환경 변수를 설정할 수도 있습니다.

```sh
export WINEDLLOVERRIDES="version.dll=n,b"
```

<a id="change-settings"></a>
## 설정 변경

**`community_patch_settings.toml`**을 편집하세요. 나머지 파일은 프로그램이 생성하는 출력 파일입니다.

| 파일 | 용도 |
| --- | --- |
| `community_patch_settings.toml` | 사용자 설정입니다. 없는 키에는 기본값이 사용됩니다. |
| `community_patch_runtime.vars` | 기본값을 포함해 파싱된 설정 값입니다. 이 파일을 편집해도 적용되지 않습니다. |
| `community_patch.log` | 시작 정보, 설정 오류 및 진단 로그입니다. |

기본적으로 이 파일들은 Windows와 Wine에서는 `prime.exe`가 있는 폴더에 생성됩니다.

#### macOS

```zsh
~/Library/Preferences/com.stfcmod.startrekpatch
```

#### Windows

```cmd
C:\Games\Star Trek Fleet Command\Star Trek Fleet Command\default\game
```

주석이 포함된 설정을 사용하려면 예제 파일을 해당 폴더에 복사하고 이름을 `community_patch_settings.toml`로 지정하세요.
기존 설정 파일을 교체하기 전에 백업하세요. 영어 예제는 현재 코드와 동기화되며 번역본은 최신 설정을 반영하지 못할 수 있습니다.

[설정 예제](EXAMPLE_SETTINGS.md)를 참고하세요.

파일을 저장하면 설정을 다시 읽습니다. 수동으로 다시 읽으려면 `CTRL-SHIFT-F6`을 누르세요.
`[patches]` 항목을 변경한 경우 게임을 완전히 재시작해야 합니다.

게임 안에서 설정을 바꿔도 TOML 파일에는 저장되지 않습니다.
예외는 함선 도크에서 Shift+클릭으로 함선을 고정하거나 고정을 해제하는 동작이며,
이 경우 설정 파일의 `[ui]` 아래 `pinned_ships` 행만 다시 기록됩니다.

<a id="fix-installation-problems"></a>
## 설치 문제 해결

먼저 로그와 런타임 설정 값을 확인하세요.

| 문제 | 확인할 내용 |
| --- | --- |
| Windows에서 모드 로그가 없음 | 실행 중인 게임의 `prime.exe` 옆에 `version.dll`을 두었는지 확인하세요. DLL의 **속성 > 일반 > 차단 해제**도 확인하세요. |
| macOS에서 모드가 로드되지 않음 | **STFC Community Mod**로 게임을 시작하고 권한 복구 요청을 승인하세요. |
| Wine에서 모드가 로드되지 않음 | `version` DLL 재정의가 `n,b`인지 확인하세요. |
| 설정이 적용되지 않음 | 섹션, 철자, 값의 유형을 확인하세요. `community_patch_runtime.vars`와 로그의 파싱 오류를 확인하세요. |

<a id="find-the-windows-game-folder"></a>
### Windows 게임 폴더 찾기

1. 게임을 시작하고 **작업 관리자**를 엽니다.
2. 게임 프로세스를 찾습니다. 필요하면 프로세스 그룹을 펼칩니다.
3. `prime.exe`를 마우스 오른쪽 버튼으로 클릭하고 **파일 위치 열기**를 선택합니다.
4. 해당 폴더에 `prime.exe`가 있는지 확인한 다음 DLL을 설치하기 전에 게임을 종료합니다.

### macOS 설정 폴더 열기

Finder에서 `Command-Shift-G`를 누르고 다음 경로를 입력하세요.

```text
~/Library/Preferences/com.stfcmod.startrekpatch
```

Finder에서 `Library` 폴더를 숨긴 경우에도 이 방법으로 열 수 있습니다.
런처에 **게임 미설치**와 게임 버전 `00`이 표시되면 게임 설치 경로나 버전을 읽지 못한 것입니다.
공식 Scopely 런처로 게임을 다시 설치한 뒤 Community Mod 런처를 다시 여세요.
모드 런처를 다시 설치할 필요는 없습니다.

추가 지원이 필요하면 [이 저장소의 이슈](https://github.com/samheuk7/STFCMOD-KR-/issues)를 이용하세요.
