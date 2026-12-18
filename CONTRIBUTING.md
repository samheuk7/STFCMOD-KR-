# STFC Community Mod 기여 안내

이 저장소의 pull request는 **`main`**을 대상으로 합니다.
**Zig 0.16.0 또는 0.17.0**을 사용하고 저장소 루트에서 명령을 실행하세요. `build.zig.zon`은 0.16.0을 지정하며, anyzig 같은 버전 관리 도구는 이를 기본값으로 선택합니다.
Zig가 의존성을 내려받고 `build.zig.zon`의 해시를 확인합니다. 서브모듈이나 XMake 설치는 필요하지 않습니다.

## 플랫폼별 빌드

먼저 이 저장소를 복제합니다.

```sh
git clone https://github.com/samheuk7/STFCMOD-KR-.git stfcmod-kr
cd stfcmod-kr
```

### macOS

Xcode와 명령줄 도구를 설치한 다음 모드, 로더, Swift 런처를 빌드합니다.

```sh
zig build -Dtarget=aarch64-macos.14.6
zig build launcher -Dtarget=aarch64-macos.14.6
```

Intel Mac의 경우 `aarch64`를 `x86_64`로 바꾸세요.
두 대상 모두 macOS 14.6 이상이 필요합니다. 빌드에 사용할 최소 버전은 `zig/ctx.zig`의 `macos_min`에 지정되어 있습니다.
Swift 런처와 앱 에셋을 빌드하려면 Xcode가 설치된 macOS 호스트가 필요합니다.
C++ 모드와 로더는 SDK를 지정하면 다른 플랫폼에서도 크로스 컴파일할 수 있습니다.

macOS에서 유니버설 앱과 디스크 이미지를 패키징하려면 다음 명령을 실행하세요.

```sh
scripts/package-mac-app.sh release
scripts/create-mac-dmg.sh "zig-out/universal/release/STFC Community Mod.app"
```

`scripts/assemble-mac-app.sh`는 아키텍처별 설치 경로에서 서명된 번들을 만듭니다.
패키징 스크립트, 개발 도우미, CI는 모두 이 스크립트를 통해 패키징합니다.

macOS SDK가 있는 호스트에서 유니버설 모드와 로더만 빌드하려면 다음 명령을 실행하세요.

```sh
zig build macos-universal -Doptimize=ReleaseFast
```

개발 도우미는 한 아키텍처를 빌드하고 실행하거나 디버깅하며, 충돌 보고서를 표시합니다.

```sh
scripts/mac-build-test-debug.sh build -m debug
scripts/mac-build-test-debug.sh debug -m releasedbg
```

### Windows

고정된 MSVC 및 Windows SDK를 사용하려면 `STFC_WINDOWS_TOOLCHAIN_URL` 환경 변수에 아카이브 URL을 지정하세요.

```sh
zig build fetch-toolchains
zig build -Dtarget=x86_64-windows-msvc -Doptimize=ReleaseFast
python3 scripts/verify-windows-binary.py
```

캐시에 SDK가 없더라도 Windows x64 Visual Studio 개발자 셸에서는 설치된 SDK를 사용할 수 있습니다.
이 대체 경로는 매니페스트에 고정된 버전 대신 로컬 SDK를 사용합니다.
크로스 컴파일하려면 먼저 [SDK 아카이브](#provision-sdks)를 준비하세요.

### 빌드 결과물

| 결과물 | 위치 |
| --- | --- |
| Windows 프록시 DLL | `zig-out/bin/version.dll` |
| macOS 로더 | `zig-out/bin/stfc-community-mod-loader` |
| macOS dylib | `zig-out/lib/libstfc-community-mod.dylib` |
| Swift 런처 앱 | `zig-out/macOSLauncher.app` |
| 생성된 protobuf 코드와 포함 이미지 | `.zig-cache` |

Windows에서는 `version.dll`을 게임의 `prime.exe`와 같은 폴더에 복사하세요.
전체 절차는 [설치 안내](docs/INSTALL.md)를 참고하세요.
빌드 결과를 초기화하려면 `.zig-cache`와 `zig-out`을 삭제하세요. SDK를 재사용하려면 `.cache/toolchain`은 유지하세요.

## 빌드 옵션

기본 개발 빌드는 디버그 기호가 포함된 `ReleaseFast`(`releasedbg`)입니다. 최적화하지 않는 디버그 빌드에는
`-Doptimize=Debug`를 사용하세요. 배포 패키지에는 `-Dstrip=true`도 지정합니다.
Windows 릴리스 빌드는 링크 시간 최적화를 사용하며, `-Dlto=false`로 끌 수 있습니다.
Swift 런처는 하나의 모듈로 컴파일하고 네이티브 아카이브가 준비된 뒤 링크합니다.
Zig는 Git HEAD의 처음 여덟 문자를 모드 빌드 버전에 기록합니다. 베타/개발 버전(`VERSION_PATCH != 0`)은
이 SHA를 시작 로그에 포함하고, 안정 버전은 버전 번호만 사용합니다.
Git이 없는 소스 아카이브는 패키징 전에 CI가 기록할 수 있는 `src/mod/version.h`의 값을 사용합니다.
macOS `ReleaseFast` 빌드는 헤더 파싱을 공유하도록 기능 소스를 묶고 동기화 소스는 따로 컴파일합니다.
한 묶음은 하나의 번역 단위이므로 파일 범위 이름이 중복된 기능도 이 빌드에서 확인됩니다.
Zig는 Mach-O LTO를 지원하지 않으므로 macOS 빌드는 일반 최적화 컴파일을 사용합니다.

| 옵션 | 설명 |
| --- | --- |
| `-Dstrip=true` | 배포 패키지에서 디버그 기호를 제거합니다. |
| `-Dmoddbg=true` | `_MODDBG`를 정의합니다. 기본 디버그 로그를 활성화하고 동기화 요청 시간 제한을 끄며 진단 정보를 추가합니다. |
| `-Dbg_image=<file>` | 포함할 로딩 이미지를 지정합니다. |
| `-Duse_original_bg=true` | 게임의 로딩 배경을 유지합니다. |
| `-Dmacos-sdk=<path>` | 지정한 macOS SDK를 사용합니다. |
| `-Dtest-optimize=<mode>` | 테스트 픽스처의 기본 `Debug` 모드를 재정의합니다. 의존성에는 계속 `-Doptimize`를 사용합니다. |

`[patches]` 스위치는 모든 빌드에서 작동합니다.
라이브러리만 확인하려면 대상 플랫폼을 지정해 `zig build il2cpp`, `zig build unity` 또는 `zig build mods`를 실행하세요.
의존성 빌드 단계는 `dep-spud`, `dep-protobuf`, `dep-net`, `dep-spdlog`입니다.

<a id="run-checks-before-submitting"></a>
## 제출 전 검사

변경한 코드를 포맷하고 공백 오류를 확인하세요.

```sh
zig build fmt
git diff --check
```

`fmt`를 실행하려면 `clang-format`이 `PATH`에 있어야 합니다.
`src`와 `tests`의 C++, Zig 빌드 파일을 포맷하며 Objective-C++ `.mm` 파일은 건너뜁니다.

VS Code에서는 작업공간 권장 Zig 및 clangd 확장을 설치하세요. 작업공간 설정은 각각 `.clang-format`과
`zig fmt`를 사용해 C++ 및 Zig를 저장할 때 자동 포맷합니다.
**Tasks: Run Task → Format project**를 선택하면 프로젝트 전체에 `zig build fmt`를 실행합니다.
이 작업에는 `PATH`의 `zig`와 `clang-format`이 필요하며 Objective-C++은 저장 시 포맷하지 않습니다.

변경에 적합한 네이티브 테스트를 선택하세요.

| 명령 | 검사 범위 |
| --- | --- |
| `zig build test-il2cpp` | 형식화된 바인딩, 키보드 스냅샷, GC 핸들, Unity 인스턴스 추적 |
| `zig build test-mod` | 설정 파싱 및 다시 불러오기, 단축키, 텍스트 도우미, 영어 설정 예제, 동작 대기열 처리 |
| `zig build test-sync` | 와이어 픽스처, 재시도, 제거, 대상 변경, 세션 격리, 동시 업데이트 |
| `zig build test-spud` | x64 트램펄린 재배치 및 호출 전 RIP 상대 명령어 처리 |
| `zig build test-launcher` | Linux 또는 macOS의 실제 rsync 차분 처리, 손상된 패치, 누락 입력, 출력 오류 및 macOS의 7z 압축 해제 픽스처 |

이 테스트는 게임이나 플랫폼 SDK가 필요하지 않아 Linux에서 모두 실행할 수 있습니다. CI는 Linux와 macOS 두 아키텍처에서 실행합니다.
테스트는 해당 운영체제 및 아키텍처에서 실행해야 합니다.
Windows 테스트를 실행하지 않고 컴파일하려면 다음 명령을 사용하세요.

```sh
zig build mods build-tests -Dtarget=x86_64-windows-msvc
```

핵심 모드 변경을 제출하기 전에 대상 플랫폼 빌드도 실행하세요.
macOS 기능을 변경했다면 기능 소스 묶음의 이름 충돌을 확인할 수 있도록 `ReleaseFast`로 빌드하세요.

```sh
zig build mods -Dtarget=aarch64-macos.14.6 -Doptimize=ReleaseFast
```

`test-toolchains`는 SDK 준비와 Mach-O 아카이브 추출기를 확인합니다. `test-codegen`은 protobuf 메시지 선택을 확인합니다.
`test-deps`는 의존성 동작과 네트워킹을 검사합니다.
로컬 HTTPS 픽스처를 사용하려면 URL과 CA 파일을 전달하세요.

```sh
zig build test-deps -- https://localhost:port/ /path/to/ca.pem
```

엔드포인트는 `zig-network-ok`를 반환해야 합니다.
컴파일 및 가짜 런타임 테스트는 네이티브 후크 적합성이나 실제 게임에서의 동작을 검증하지 않습니다.

<a id="provision-sdks"></a>
## SDK 준비

`zig/toolchains.zon`에는 아카이브 버전, URL, 환경 변수 재정의, SHA-256 해시가 기록되어 있습니다.
Windows 아카이브는 해시로 고정되며 임시 다운로드 URL은 저장소에 포함하지 않습니다.
URL 대신 로컬 ZIP을 지정할 수도 있습니다.

```sh
zig build fetch-toolchains -Dtoolchain-archive=/path/to/windows-toolchain.zip
```

ZIP에는 다음 경로가 있어야 합니다.

```text
msvc/include
msvc/lib/x64
winsdk/include       # cppwinrt 포함
winsdk/lib/ucrt/x64
winsdk/lib/um/x64
```

가져오기 도구는 라이브러리 PDB를 유지하고 컴파일러 실행 파일은 건너뜁니다.
대소문자를 구분하는 파일 시스템에서는 SDK 헤더와 라이브러리 이름의 별칭을 추가합니다.
완료된 추출 결과를 교체하기 전에 아카이브를 검증합니다.
매니페스트, 추출기 버전 또는 아카이브 해시가 바뀌면 완료 표시가 무효화됩니다.

macOS SDK는 명시된 `-Dmacos-sdk` 경로, 캐시, 기본 `xcrun` 순서로 찾습니다.
SDK 아카이브를 가져오려면 먼저 `zig/toolchains.zon`에 버전, URL, 해시를 지정하세요.
`STFC_MACOS_SDK_URL`은 URL을 재정의합니다.

```sh
zig build fetch-toolchains -Dtoolchains=macos_sdk
zig build fetch-toolchains -Dtoolchains=windows_msvc,macos_sdk
```

프레임워크 심볼릭 링크를 보존하려면 최상위에 `MacOSX.sdk` 디렉터리 하나가 있는 `.tar.gz` 아카이브를 사용하세요.

## 코드 변경

소스 구성과 프로젝트 규칙은 [AGENTS.md](AGENTS.md)를 참고하세요.
[IL2CPP 바인딩 안내](docs/IL2CPP.md)에서 바인딩, 호출, 후크, 관리 객체의 수명을 확인할 수 있습니다.

기능별 후크, 단축키, 상태는 `src/mod/features/` 아래 해당 기능 파일에 둡니다.
게임 바인딩은 `src/mod/game/`에, 재사용 가능한 IL2CPP 및 Unity 코드는 라이브러리에 둡니다.
향후 기능에 필요할 수 있는 미사용 ID를 포함해 클라이언트 열거형 목록을 보존하세요.

설정과 기본값은 `config.h`와 `Config::Read`에 있습니다.
사용자 설정을 변경할 때는 영어 설정 예제도 업데이트하세요.
단축키 정의는 `src/mod/shortcuts.def`에 있으며, 기능 파일의 디스패치 순서와 컨텍스트 검사를 유지하세요.

<a id="repair-bindings-after-a-game-update"></a>
### 게임 업데이트 후 바인딩 복구

Il2CppDumper로 새 클라이언트의 덤프를 만든 다음 이전 덤프와 비교하세요.

```sh
python3 scripts/check-il2cpp-dump.py check /path/to/new/dump.cs --old /path/to/old/dump.cs
python3 scripts/check-il2cpp-dump.py diff /path/to/old/dump.cs /path/to/new/dump.cs
```

이 스크립트는 누락된 클래스, 멤버, 후크 대상과 static 여부 및 인자 개수 변경을 찾습니다.
시그니처를 확인하는 후크 조회와 `HasField`/`HasProperty` 검사도 추적하며, 로컬
`using Alias = Binding::Class;` 선언도 처리합니다.
텍스트를 비교하는 도구이므로 런타임 형식 검사와 게임 내 검증도 필요합니다.

`src/mod/game/proto`의 protobuf 스키마는 직접 작성합니다. 필드 형식이 틀리면 오류 없이 0이나
잘못된 값으로 디코딩될 수 있습니다. 확인하려면 `[config] dump_proto_schemas = true`로 설정하고 게임을 실행하세요.
모드가 클라이언트 자체 스키마를 `community_patch_proto_schemas.binpb`에 기록합니다. 그런 다음 비교합니다.

```sh
zig build check-proto -Dgame-schemas=/path/to/community_patch_proto_schemas.binpb
```

클라이언트와 형식 또는 개수가 다른 필드가 있으면 실패하고, 이름이 바뀌거나 누락된 필드를 표시합니다.
클라이언트 빌드는 Google.Protobuf 리플렉션에 필요한 멤버를 제거합니다. 따라서 모드가 스키마 바이트를 읽은 뒤
각 스키마의 초기화 과정에서 예외가 발생합니다. 로그에는 클래스당 한 번 기록되며 게임은 해당 스키마를 사용하지 않습니다.

### 데이터 동기화 코드의 책임

| 파일 | 책임 |
| --- | --- |
| `sync/sync.cc` | 게임 후크와 원시 응답 큐 |
| `sync/records.cc` | 게임 응답에서 정규화한 레코드 |
| `sync/state.cc` | 비교, 제거, 대상별 확인 응답 |
| `sync/upload.cc` | 세션, 레코드 저장소, 대상 작업자, HTTP 전송 |
| `sync/battlelogs.cc` | 전투 저널 가져오기 |
| `sync/journal.cc` | JSON 저널 구조로 재구성한 protobuf 전투 저널 |
| `sync/fleets.cc` | 클라이언트 함대 레코드: 게임 스레드의 슬롯 폴링, 상태 변경, 스냅샷, 지연 재조회 |

페이로드 구성과 HTTP 요청은 저장소 잠금 밖에서 실행합니다.
세션 세대 번호로 이전 응답이나 확인 응답이 새 로그인 상태를 바꾸지 못하게 합니다.
각 대상의 커서는 2xx 응답을 받은 뒤에만 진행합니다. 실패하면 1초 후 재시도하며, 간격은 최대 1분까지 지수적으로 늘어납니다.

첫 전체 목록은 `X-PRIME-SYNC: 2`를 설정하며 재시도에서도 이를 유지합니다.
전체 목록보다 먼저 전송된 변경분은 전체 기준 상태를 만들 수 없습니다.
삭제 기록은 시간 초과 전에 서버에 반영되었을 수 있는 업로드를 처리합니다.
확인되지 않은 새 항목이 1,024개가 되면 확인 응답을 받을 때까지 추가 항목 전송을 중지합니다.
이 항목들의 최신 값은 계속 유지합니다. 버전 카운터는 변경되지 않은 스트림을 건너뛰며 스냅샷은 레코드 페이로드를 공유합니다.

일반 범주는 비활성화되어 있어도 관찰된 상태를 유지하므로 새 대상에 기준 상태를 보낼 수 있습니다.
전투 기록 가져오기는 선택 기능입니다. 각 대상은 세션의 최근 기록 300개를 독립적으로 확인하며, 모드는 대상별로 마지막으로 확인된 기록 600개를
세션 간에 `community_patch_battlelogs.json`에 기억합니다(`-ccm` 프로필을 사용하면 파일명에 프로필이 반영됩니다).
재시작 또는 로그인 후에는 확인되지 않은 대상에만 기록을 다시 전송하며, `battlelogs`가 켜진 대상 중 기록을 받지 못한 곳이 있을 때만 게임 서버에 요청합니다.
URL이 바뀐 대상은 처음부터 다시 동기화하지만 URL은 같고 토큰만 바뀐 대상은 기록을 유지합니다.
파일을 삭제하면 다음 로그인 때 모든 기록을 다시 보냅니다. 더 최신 모드 버전이 기록한 파일은 수정하지 않고 무시하므로,
이전 모드는 파일을 삭제할 때까지 로그인할 때마다 기록을 다시 보냅니다.
클라이언트 함대 변경도 저널로 관리합니다. 상태 변경 하나마다 별도 항목을 만들고 순서대로 전송하며 이후 변경과 합치지 않습니다.
함대 스냅샷 항목은 최초 동기화로 전송합니다.
원시 응답 큐는 256개 항목을 보관하고 가득 차면 가장 오래된 항목을 버립니다.
동기화 테스트는 제어된 전송 결과를 사용하며 커뮤니티 서비스에 접속하지 않습니다.

### protobuf 메시지 추가

빌드는 `zig/deps/protobuf_roots.txt`의 진입 메시지와 그 메시지가 사용하는 필드 형식에 대한 C++ 코드를 생성합니다.
새 소비자가 필요로 하는 경우 정규화된 전체 메시지 이름을 이 파일에 추가하세요. 중첩 메시지와 맵 항목은 자동으로 포함됩니다.
스키마가 아직 컴파일되지 않았다면 `zig/protobuf.zig`의 소스 선택에 해당 `.pb.cc` 파일을 추가하세요.
전체 소스 스키마와 열거형 목록은 `src/mod/game/proto/`에 유지합니다.
`MyDeployedFleetsResponse`처럼 게임에 선언되지 않은 동기화 메시지는 `stfc.sync.proto`에 두어 게임 스키마를 다시 생성해도 유지되게 합니다.

선택기는 유지되는 메시지 디스크립터의 필드, 옵션, 와이어 번호를 바꾸지 않고 복사합니다.
선택 또는 스키마를 변경한 뒤에는 `zig build test-codegen test-sync`를 실행하세요.

## 의존성과 빌드 식별 정보 업데이트

[제3자 의존성 안내](docs/THIRD_PARTY.md)에 버전 고정, 라이선스, 소스 출처가 정리되어 있습니다.
가져오는 의존성을 업데이트하려면 `NAME`과 `IMMUTABLE_URL`을 패키지 이름과 아카이브 URL로 바꾸세요.

```sh
zig fetch --save=NAME IMMUTABLE_URL
```

소스와 설정 변경 사항을 검토한 뒤 지원되는 대상을 빌드하세요.
macOS는 Apple 시스템 libcurl을 사용하고 Windows는 고정된 curl을 Schannel과 함께 빌드합니다. 두 플랫폼 모두 OpenSSL을 빌드하지 않습니다.
Librsync는 저장소에 포함된 설정 파일을 사용합니다. 일반 빌드에는 Perl이나 CMake가 필요하지 않습니다.

Windows 빌드 식별 정보는 `-Dstfc_source_state_id`, `-Dstfc_base_commit`, `-Dstfc_build_invocation_id`,
`-Dstfc_build_channel`에서 가져옵니다. 예: `-Dstfc_build_channel=local`.
값에는 ASCII 영문자, 숫자, `._:+/-`를 1~160자 사용할 수 있습니다.
이 값들은 DLL 버전 리소스의 `stfc-identity-v1` 표식을 구성하며, CI는 `scripts/verify-windows-binary.py --identity`로 확인합니다.
CI 아티팩트 이름은 upstream Windows 증명 및 macOS 릴리스 작업과 호환되게 유지하세요.
[Windows DLL 검증](docs/WINDOWS_DLL_PROVENANCE.md)과 [런처 버전 생성](docs/VERSION_SUBSTITUTION.md)도 참고하세요.
