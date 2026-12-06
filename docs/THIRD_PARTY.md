# 제3자 의존성

<p align="center">
  <img src="https://repository-images.githubusercontent.com/693298224/6a87716f-3dbb-48a5-80e0-709e0a1ad133" alt="STFC Community Mod">
</p>

`build.zig.zon`은 변경할 수 없는 URL과 Zig 콘텐츠 해시로 가져오는 라이브러리를 고정합니다.
Zig는 빌드 호스트에서 실행할 `protoc`만 가져옵니다.
소스나 바이너리를 배포할 때는 원본 라이선스와 고지 사항을 보존하세요.

## 가져오는 라이브러리

| 의존성 | 고정 버전 | 라이선스 또는 고지 | 용도 |
| --- | --- | --- | --- |
| [spdlog](https://github.com/gabime/spdlog) | 1.17.0 | MIT, 포함된 fmt 고지 | 로그 |
| [toml++](https://github.com/marzer/tomlplusplus) | 3.4.0 | MIT | 설정 |
| [JSON for Modern C++](https://github.com/nlohmann/json) | 3.12.0 | MIT | 동기화 |
| [protobuf](https://github.com/protocolbuffers/protobuf) | 35.1 | BSD-3-Clause | 경량 런타임 및 호스트용 `protoc` |
| 포함된 utf8_range | Protobuf 35.1 아카이브 | MIT | UTF-8 검증 |
| [Abseil](https://github.com/abseil/abseil-cpp) | 20250512.1 | Apache-2.0 | protobuf 런타임 |
| [CPR](https://github.com/libcpr/cpr) | 1.14.2 | MIT | HTTP 클라이언트 |
| [curl](https://github.com/curl/curl) | 8.21.0 | curl 라이선스 | Windows의 Schannel HTTPS, macOS의 Apple 시스템 libcurl |
| [zlib](https://github.com/madler/zlib) | 1.3.2 | Zlib | HTTP 압축 해제 |
| [Zydis](https://github.com/zyantific/zydis) | 4.1.0 | MIT | SPUD x86 디스어셈블 |
| [Zycore](https://github.com/zyantific/zycore-c) | 1.5.0 | MIT | Zydis 지원 |
| [Capstone](https://github.com/capstone-engine/capstone) | 6.0.0-Alpha5 | BSD-3-Clause 및 구성 요소별 고지 | ARM64 빌드에서만 사용하는 SPUD ARM64 디스어셈블 |
| [inifile-cpp](https://github.com/Rookfighter/inifile-cpp) | 7e49789411beba98ca2c98940c40f7ca7e4b23b5 | MIT | macOS 로더 |
| [librsync](https://github.com/librsync/librsync) | 2.3.4 | LGPL-2.1-or-later | 런처의 델타 패치 |

## 저장소에 포함된 소스

| 디렉터리 | 소스 및 변경 사항 |
| --- | --- |
| `third_party/spud` | SPUD `e4d0c78be89ef2587af33dd634ae5e8071935be7`. 수정하지 않은 `include/`, `src/`, MIT `LICENSE`. |
| `third_party/libil2cpp` | Unity IL2CPP SDK 헤더. 두 개의 sparsehash include가 공개 include 경로를 사용합니다. Unity별 고지 사항을 보존합니다. |
| `third_party/sparsehash/include/sparsehash` | BSD-3-Clause 고지 사항이 포함된 헤더 스냅샷. |

SPUD는 C++ 소스만 사용합니다. Clang이 후크 컨텍스트 레지스터를 인라인으로 읽으므로 MSVC 전용 MASM 도우미는 어셈블하지 않습니다.
빌드는 IL2CPP 헤더만 사용합니다.

macOS 런처는 시스템 libarchive를 사용하는 Apple의 `/usr/bin/tar`로 7z 업데이트를 풉니다.

## 생성 파일과 SDK

protobuf C++ 빌드는 전체 스키마에서 동기화 메시지 루트와 그 메시지가 사용하는 필드 형식을 선택합니다.
유지되는 메시지 디스크립터는 필드 번호와 옵션을 포함해 그대로 복사합니다.
Abseil 소스 매니페스트에는 지원 플랫폼의 protobuf-lite 링크 심볼과 각 플랫폼의 waiter 구현이 포함됩니다.
버전을 업데이트할 때 Windows, ARM64 macOS, Intel macOS 및 네이티브 테스트 링크를 다시 확인하세요.
로그 및 HTTP 소스는 헤더 파싱을 공유할 수 있도록 호환되는 단위로 컴파일합니다. macOS에서는 Abseil과 protobuf-lite도 묶어 컴파일합니다.
원본 소스 파일은 변경하지 않습니다.

macOS는 Apple 시스템 libcurl과 SDK 헤더를 링크합니다. curl 및 TLS 버전은 `build.zig.zon`이 아니라 macOS 업데이트를 따릅니다.
Windows는 고정된 curl 소스를 Schannel과 함께 컴파일합니다. 두 플랫폼 모두 OpenSSL을 빌드하지 않습니다.
Librsync는 저장소에 포함된 설정 헤더를 사용합니다.
일반 빌드에는 Perl, CMake, MASM이 필요하지 않습니다.

`zig/toolchains.zon`은 Windows SDK 아카이브를 별도로 고정합니다. 임시 URL은 커밋하지 않습니다.
macOS SDK 아카이브가 제공될 때까지 해당 버전 고정 값은 비어 있습니다.
아카이브 형식과 호스트 요구 사항은 [SDK 준비 안내](../CONTRIBUTING.md#provision-sdks)를 참고하세요.
