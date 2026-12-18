# Windows DLL 검증

<p align="center">
  <img src="https://repository-images.githubusercontent.com/693298224/6a87716f-3dbb-48a5-80e0-709e0a1ad133" alt="STFC Community Mod">
</p>

DLL의 식별 표시는 빌드 자체가 기록합니다. 빌드를 식별할 수는 있지만 진위를 증명하지는 않습니다.
아티팩트 증명은 정확한 파일 바이트를 워크플로 및 소스 커밋에 연결합니다.

## 증명이 있는 다운로드 확인

1. `version.dll`을 다운로드하고 압축을 풉니다.
2. 해당 아티팩트의 검토된 소스 커밋을 확인합니다.
3. 최신 GitHub CLI에서 아래 명령을 실행합니다. `EXPECTED_COMMIT`을 40자리 전체 커밋 SHA로 바꾸세요.

```sh
gh attestation verify version.dll \
  --repo STFC-Mod/mod \
  --signer-workflow STFC-Mod/mod/.github/workflows/ci.yaml \
  --source-ref refs/heads/main \
  --source-digest EXPECTED_COMMIT
```

정식 저장소는 `netniV/stfc-mod`에서 이전된 `STFC-Mod/mod`(GitHub 저장소 ID `693298224`)입니다.
이전 전에 증명된 아티팩트는 증명에 기록된 원래 저장소와 서명자 워크플로 식별 정보를 사용해 검증하세요.
저장소 이전으로 과거의 증명 내용이 바뀌거나 서명자 정책의 범위가 넓어지지는 않습니다.

검토된 `dev` 아티팩트에는 `--source-ref refs/heads/dev`를 사용하세요.
소스 ref와 다이제스트를 모두 검사해야 합니다.

검증에 성공하면 파일 다이제스트와 표시된 워크플로 및 소스 출처를 확인한 것입니다.
코드, 의존성, 빌드 환경 또는 동작이 안전하다는 뜻은 아니며 해당 아티팩트가 공식 릴리스가 되는 것도 아닙니다.

## 증명 정책

upstream [Build 워크플로](../.github/workflows/ci.yaml)는 `version.dll`에 증명을 생성하기 전에 포함된 표식을 확인합니다.
증명 작업은 `STFC-Mod/mod`의 보호된 `main` 또는 `dev`에 push된 경우에만 실행됩니다.
pull request, fork, 태그, 보호되지 않은 ref 및 다른 저장소는 대상이 아닙니다.
공식 증명으로 인정하려면 해당 워크플로가 조건에 맞게 실행되어 성공해야 합니다.

표식은 DLL 버전 리소스의 `Comments`에 있는 `stfc-identity-v1`입니다.
이 표식만으로 권한을 부여하거나 신뢰하지 마세요.

STFC Mod Bridge를 포함한 다운스트림 프로젝트는 증명이 확인된 upstream 아티팩트를 사용할 수 있고 증명 정책을 별도로 검토할 때까지
검토된 정확한 파일 크기 및 SHA-256 허용 목록을 유지해야 합니다.
