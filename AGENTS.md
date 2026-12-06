# 개발 에이전트 안내

<p align="center">
  <img src="https://repository-images.githubusercontent.com/693298224/6a87716f-3dbb-48a5-80e0-709e0a1ad133" alt="STFC Community Mod">
</p>

STFC Community Mod는 Windows와 macOS 데스크톱 기능을 추가하기 위해 Unity IL2CPP 게임에 후크를 설치합니다.
빌드와 테스트는 [기여 안내](CONTRIBUTING.md)를 참고하세요.
바인딩이나 후크를 변경하기 전에 [IL2CPP 참고 문서](docs/IL2CPP.md)를 읽으세요.

## 변경 범위 유지

- 작업과 관련된 파일만 스테이징하고 무관한 수정 및 생성된 아티팩트는 그대로 둡니다.
- 향후 기능에 사용될 수 있는 미사용 ID를 포함해 `src/mod/game/`의 클라이언트 열거형 목록을 보존합니다.
- C++ 또는 패치 작업을 마치기 전에 `git diff --check`와 변경에 가장 적합한 Zig 빌드를 실행합니다.
- 최종 변경에서 후크, 플랫폼 조건, 설정 기본값, 영어 설정 예제를 검토합니다.
- 하위 디렉터리에만 적용되는 규칙은 가까운 위치의 `AGENTS.md`에 기록합니다.

## 빌드 및 검사

프로젝트는 **Zig 0.16 또는 0.17**과 **C++23**을 사용합니다. 빌드 변경은 두 Zig 버전에서 동작해야 하며 버전별 차이는 `zig/compat.zig`에 있습니다.
빌드 정의는 `build.zig`와 `zig/`에 있습니다. 의존성 URL과 해시는 `build.zig.zon`에 고정되어 있습니다.
Windows는 MSVC ABI와 정적 CRT를 사용합니다.

핵심 모드를 변경한 경우 관련 플랫폼 빌드를 실행하세요.

```sh
zig build mods -Dtarget=aarch64-macos.14.6
zig build mods build-tests -Dtarget=x86_64-windows-msvc
```

네이티브 로직 테스트에는 게임이 필요하지 않습니다.

```sh
zig build test-il2cpp test-mod test-sync test-spud test-launcher
```

`test-spud`는 x64 전용이며 `test-launcher`는 Linux 또는 macOS가 필요합니다.
검사 범위 및 SDK 요구 사항은 [기여자 검사 안내](CONTRIBUTING.md#run-checks-before-submitting)를 참고하세요.
빌드 결과는 `zig-out`, 생성 소스는 `.zig-cache`, SDK는 `.cache/toolchain`을 사용합니다.

## 소스 구성

| 경로 | 담당 기능 |
| --- | --- |
| `src/libs/il2cpp/` | 범용 런타임 바인딩, 호출, 문자열, GC 핸들, 디투어 |
| `src/libs/unity/` | Unity 코어, UI, TextMeshPro, 입력, 인스턴스 추적 |
| `src/mod/mod.h`, `mod.cc` | 시작, 기능 설치, 프레임 처리 |
| `src/mod/config.h`, `config.cc` | 형식이 지정된 설정, 기본값, 파싱, 다시 읽기 |
| `src/mod/file.h`, `file.cc` | 설정, vars, 로그 경로, 명령줄 플래그 |
| `src/mod/shortcuts.h`, `shortcuts.cc`, `shortcuts.def` | 키 조합 파싱 및 매칭, 동작, 기본값, 계층, 별칭 |
| `src/mod/features/` | 기능 도메인별 후크, 단축키, 상태 |
| `src/mod/game/` | 도메인별 헤더로 구성된 STFC 바인딩 |
| `src/mod/game/proto/` | 동기화용 Protobuf 정의 |
| `src/mod/sync/` | 응답 처리, 레코드, 확인 응답, 업로드, 전투 저널, 함대 상태 |
| `src/mod/text.h`, `features/toast_text.h` | 테스트에서 사용하는 게임 비의존 텍스트 도우미 |
| `src/platform/` | Windows 프록시 DLL, macOS dylib 진입점, macOS 로더 |
| `src/launcher/macos/` | 업데이트, 권한, 게임 실행을 위한 Swift 런처 |
| `tests/` | 제어된 런타임, 모드, 동기화, 디투어, 런처 테스트 |
| `zig/`, `third_party/` | 빌드 로직과 저장소에 포함된 의존성 |
| `docs/`, `scripts/` | 사용자 안내, 설정 예제, 릴리스 및 검증 도구 |

기능은 동작을 담당하고 바인딩은 게임 접근을 담당합니다.
재사용 가능한 IL2CPP 또는 Unity 도우미는 해당 라이브러리에 둡니다.
기능 파일에서 바인딩을 선언하거나 원시 `il2cpp_*` API를 호출하지 않습니다.
의존성 고정 정보와 고지 사항은 [제3자 의존성 안내](docs/THIRD_PARTY.md)를 참고하세요.

## 기능 추가 또는 변경

1. `src/mod/features/`의 도메인 파일을 확장하거나 기능 목적을 나타내는 이름의 파일을 추가합니다. 너무 작은 파일은 합칩니다.
2. 설치 함수는 비공개로 유지합니다. `const Feature kXxx{"Xxx", &Config::Patches::group, InstallXxx};` 같은 디스크립터를 노출합니다.
   `InstallXxx`는 기능 설치 여부를 반환하며 보통 `return hooks.Commit();`을 사용합니다. 기능 자체 사유로 설치를 거부할 때는
   먼저 해당 태그로 이유를 로그에 남깁니다. 라이브러리는 누락된 메서드와 실패한 디투어를 보고합니다.
3. 디스크립터를 `features/features.h`에 선언하고 파일별 그룹을 유지하면서 `mod.cc`의 `kFeatures`에 추가합니다.
4. 새 후크 그룹에는 기본값이 `true`인 `[patches]` 멤버를 추가하고 `Config::Read`에서 읽습니다.

단축키만 사용하는 도우미에는 디스크립터가 필요하지 않습니다.
프레임 기능은 디스크립터의 네 번째 멤버로 프레임 함수를 지정하고 비활성화된 경우 즉시 반환합니다.
`mod.cc`는 기능을 설치, 건너뜀, 미설치 상태로 로그에 남기며 설치된 기능의 프레임 작업만 실행합니다.
한 플랫폼에서만 설치할 수 있는 기능은 `#if _WIN32`로 다른 플랫폼의 `features.h` 및 `kFeatures`에서 제외합니다.

어떤 후크를 설치할지는 `[patches]` 키만 결정합니다. 충돌이나 클라이언트 변경에 대비한 이 스위치는 게임 재시작 후 적용됩니다.
기능 설정은 `[ui]`, `[graphics]`, `[audio]` 등의 섹션에 둡니다.
기능이 비활성화되어 있어도 후크는 설치합니다. 각 후크가 현재 설정을 확인하고 비활성화된 경우 비용을 최소화해 `original`을 호출합니다.

각 기능 파일은 다음 구조를 따릅니다.

- 파일 상단 주석에 담당 설정을 적고 프로젝트 헤더, `game/`, 라이브러리, 표준 라이브러리 순으로 include합니다.
- 상태, 도우미, 후크를 익명 네임스페이스에 두고 마지막에 `Install<Descriptor>()`를 둡니다. 섹션에는 `// --- X ---` 형식을 사용합니다.
- `features.h`에서 노출하는 함수와 디스크립터를 파일 끝에 둡니다.

macOS 릴리스 빌드는 기능 파일 네 개를 하나의 번역 단위로 컴파일합니다. 파일 범위 이름에는 기능별 이름
(`recovery_installed`, `InstallPinnedShips`)을 사용하고 `installed`, `Enabled`, `Install` 같은 일반 이름은 사용하지 않습니다.

## 후크 및 프레임 작업

- 각 설치 함수는 디스크립터 이름을 딴 `il2cpp::HookSet` 하나에 후크를 등록한 뒤 커밋합니다.
  `Class::Method` 조회에는 `IL2CPP_STAGE`를 사용하고 네이티브 export에는 `IL2CPP_STAGE_AT`을 사용합니다.
- 콜백은 `Class_Method_Hook` 형식으로 이름을 짓고 첫 번째 인자는 `auto original`, 수신 객체는 바인딩 형식의 `_this`로 둡니다.
- `_this`와 `unity::Instances` 항목은 null이 아니므로 확인하지 않습니다. 그 외 게임 포인터는 수신 객체가 null이 아니도록
  메서드 호출 전에 확인합니다. 게임이 보고한 개수나 크기를 임의로 제한하지 않습니다.
- 후크가 값 형식 또는 열거형 매개변수를 읽으면 `Method<R(P...)>` 또는 `StaticMethod<R(P...)>`를 사용합니다.
- 두 기능이 공유하는 후크는 별도 집합에 두고 두 기능이 호출하는 함수 지역 정적 객체에서 한 번 커밋합니다.
- SPUD는 이미지 unwind 또는 함수 시작 테이블을 기준으로 각 대상을 측정하고 패치 공간이 부족하면 거부합니다.
  집합이 그 사유를 보고합니다. SPUD, 라이브러리, 덤프 검사기가 이미 하는 검사를 설치 함수에서 반복하지 않습니다.
- 게임에서 확인한 시그니처는 `dump.cs`와 일치시킵니다. 숨겨진 `MethodInfo*` 처리는 런타임 근거가 있을 때만 변경합니다.
- `ScreenManager.Update` 후크는 `mod.cc` 하나만 유지합니다. 키를 읽는 다른 후크는 먼저 `unity::Key::Poll()`을 호출해야 합니다.

라이브러리는 누락된 멤버, 시그니처 변경, 디투어 실패를 보고합니다. 기능은 후크 성공이나 실패를 로그에 남기지 않습니다.
집합은 하나의 SPUD 트랜잭션이므로 모든 후크가 설치되거나 전부 설치되지 않습니다. 따라서 기능 전체가 함께 설치되거나
설치되지 않으며 실행 중인 후크는 같은 집합의 다른 후크도 설치되었다고 가정할 수 있습니다.
기본적으로 필드나 속성을 미리 확인하지 않습니다. 누락된 멤버는 보고되고 값은 0으로 읽히며, 덤프 검사기가 릴리스 전에
변경을 확인합니다. `HasField` 및 `HasProperty`는 0으로 읽힌 값에 따라 게임 내 동작을 수행할 수 있는 드문 후크에 사용합니다.

바인딩에서 관리 예외를 처리하므로 후크에 포괄적 catch가 필요하지 않습니다. 예외를 호출자에게 전달해 게임 자체 경로로
대체할 수 있는 `il2cpp::InvokeBound` 주변에서만 예외를 잡으세요.

기능 로그는 디스크립터 이름으로 시작합니다. 예: `spdlog::info("[PinnedShips] ...")`.
모드가 변경했거나 수행하지 못한 내용을 기록하되 반복되는 항목은 한 번만 로그에 남깁니다.

프레임 틱은 입력을 확인하고 설정 변경을 감지한 다음 설치된 기능의 프레임 함수를 실행하고 단축키를 디스패치합니다.
프레임 안에서 후크가 실행되는 순서는 고정되어 있지 않습니다. 입력 확인 전의 읽기는 이전 프레임의 입력을 반환합니다.

## 설정 및 단축키

`Config::Get()`은 게임 스레드에서만 호출할 수 있습니다. 필요한 위치에서 호출하세요. 다시 읽을 때 객체가 교체되므로 참조를 보관하지 않습니다.
백그라운드 동기화 작업자는 변경할 수 없는 `Config::Sync::Get()` 스냅샷을 보관합니다.
`Config::Parse`는 파일이나 실행 중인 바인딩에 접근하지 않고 TOML 테이블을 읽습니다.

설정을 변경할 때:

1. `config.h`에 TOML 키와 같은 이름의 섹션 멤버를 추가하고 기본값을 지정합니다.
2. `Config::Read`에서 `r.Read(section, key, member)`로 읽습니다.
3. [영어 예제](docs/configuration/example_community_patch_settings_en.toml)를 업데이트합니다. 번역은 요청이 있을 때만 갱신합니다.
4. `zig build test-mod`를 실행해 설정 읽기 코드와 영어 예제가 일치하는지 확인합니다.

접미사가 없는 예제는 번역본을 안내하는 포인터입니다. 새 설정을 추가할 때 이 파일은 변경하지 않습니다.
동작, TOML 키, 기본값, 선택 등급, 별칭은 `shortcuts.def`에 둡니다.
기능 파일은 디스패치 순서와 컨텍스트 검사를 유지합니다.

## 코드 및 문서 작성 방식

- `zig build fmt`로 `.clang-format` 규칙을 적용합니다. 들여쓰기 2칸, 열 제한 120자, Linux 중괄호, 정렬된 선언을 사용하며 `.mm` 파일은 건너뜁니다.
- 고정 너비 숫자 형식을 사용합니다. `#if _WIN32`, `#if !_WIN32`, `#if __APPLE__`처럼 범위가 좁은 플랫폼 조건을 우선합니다.
- `spdlog`로 로그를 기록합니다. 버전 구성 요소는 `src/mod/version.h`의 `VERSION_MAJOR`, `VERSION_MINOR`, `VERSION_REVISION`, `VERSION_PATCH`입니다.
- 사용자 및 개발 문서는 한국어로 간결하고 명확하게 작성합니다. 기술 용어와 코드 식별자는 원문을 유지하고 문단은 짧게 씁니다.

이 저장소의 변경 및 pull request 대상 브랜치는 `main`입니다. 원본 `STFC-Mod/mod`에서는 `main`이 안정 릴리스 브랜치이고 `dev`가 개발 브랜치입니다.
