# macOS 런처 버전 확인

<p align="center">
  <img src="https://repository-images.githubusercontent.com/693298224/6a87716f-3dbb-48a5-80e0-709e0a1ad133" alt="STFC Community Mod">
</p>

`zig build launcher` 실행 후 다음 명령으로 확인하세요.

```sh
python3 scripts/verify-version-substitution.py zig-out/macOSLauncher.app/Contents/Info.plist
```

사용자 지정 `--prefix`를 사용한다면 해당 경로 아래의 plist 경로를 전달하세요.

`zig/launcher.zig`는 `src/mod/version.h`에서 `VERSION_MAJOR`, `VERSION_MINOR`, `VERSION_REVISION`, `VERSION_PATCH`를 읽습니다.
`src/launcher/macos/Info.plist.template`의 `${VERSION}`은 네 부분 버전 번호로, `${MACOS_MIN}`은 `zig/ctx.zig`의
`macos_min` 값으로 바꿉니다.
Zig는 캐시에 plist를 생성한 뒤 앱에 설치하며 원본 템플릿은 변경하지 않습니다.
버전이 일치하지 않거나 plist에 자리표시자가 남아 있으면 검사가 실패합니다.
