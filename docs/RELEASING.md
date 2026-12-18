# 릴리스 생성

<p align="center">
  <img src="https://repository-images.githubusercontent.com/693298224/6a87716f-3dbb-48a5-80e0-709e0a1ad133" alt="STFC Community Mod">
</p>

현재 체크아웃에는 `scripts/release-tag-hook.sh`에서 설치하는 `reference-transaction` 후크가 있습니다.
체크아웃한 브랜치가 버전 정책에 맞지 않거나 대상 커밋을 포함하지 않으면 `v*` 태그 생성이나 이동을 거부합니다.
잘못 만든 태그의 삭제는 허용합니다. Git 후크를 사용하는 GUI 도구에도 동일하게 적용됩니다.
현재 `samheuk7/STFCMOD-KR-` 저장소에는 `main` 브랜치만 있습니다. 따라서 이 저장소에서는 안정 버전 태그만 만들 수 있으며,
아래 표의 `dev` 항목은 해당 브랜치를 별도로 만들었을 때만 적용됩니다.

새로 복제한 저장소에 설치하려면 기존 후크를 보존해야 하는지 먼저 확인한 뒤 다음 명령을 실행하세요.

```sh
cp scripts/release-tag-hook.sh "$(git rev-parse --git-path hooks)/reference-transaction"
chmod +x "$(git rev-parse --git-path hooks)/reference-transaction"
```

먼저 릴리스 PR을 `main` 또는 `dev`에 병합합니다. 해당 브랜치로 전환해 `origin`의 최신 내용을 가져온 뒤,
push로 실행되는 Build 워크플로가 성공할 때까지 기다립니다. 그런 다음 태그를 만듭니다.

```sh
bash scripts/create-release-tag.sh v1.1.10.0
git push origin refs/tags/v1.1.10.0
```

이 스크립트는 기능 브랜치, 분리된 체크아웃, 추적 중인 변경 사항, 원격에 게시된 최신 커밋과 다른 로컬 브랜치를 거부합니다.
주석이 포함된 태그를 로컬에서 만들지만 원격으로 push하지는 않습니다.

| 버전 | 필요한 브랜치 |
| --- | --- |
| 짝수 RELEASE를 사용하는 `vMAJOR.MINOR.RELEASE.0` (예: `v1.1.10.0`) | `main` |
| 0이 아닌 PATCH를 사용하는 숫자 버전 (예: `v1.1.10.1`, `v1.1.11.1`) | `dev` |
| 알파 또는 베타 버전 (예: `v10.1.11.beta.1`) | `dev` |
| 홀수 RELEASE에 PATCH가 0인 버전 (예: `v1.1.11.0`) 또는 그 외 형식 | 거부 |

세 번째 숫자의 짝수/홀수로 브랜치를 결정하며 메이저 및 마이너 버전과는 무관합니다.
후크, 태그 생성 스크립트, 워크플로는 같은 버전 정책을 사용합니다.
워크플로는 태그 커밋이 필요한 원격 브랜치에서 도달 가능하고 해당 브랜치의 push로 실행된 Build가 성공했는지 확인합니다.
PR 빌드만 성공한 경우는 충분하지 않습니다.

격리된 저장소에서 버전 정책과 Git 후크를 확인하려면 `python3 tests/release_tags.py`를 실행하세요.

태그는 브랜치가 아니라 커밋을 가리킵니다. `git tag`를 직접 실행하면 생성 스크립트는 건너뛰지만 설치된
후크가 검사합니다. GitHub에서 태그를 만들면 로컬 후크를 거치지 않습니다. 잘못된 태그를 push하면 워크플로가
릴리스 게시를 막지만 태그를 생성하지 못하게 하거나 삭제하지는 않습니다. 이전 워크플로 버전을 가리키는 태그에는
해당 버전의 검사도 적용됩니다.

서버 측 제어를 위해 `v*` 태그 GitHub 규칙 집합에서 **Restrict creations**를 설정하고 지정된 릴리스 관리자나 자동화만
우회하도록 허용하세요. 관리자는 검증된 태그 생성 절차를 사용해야 합니다. 규칙 집합은 커밋을 포함하는 브랜치가 아니라
태그 생성 권한을 제한합니다.
