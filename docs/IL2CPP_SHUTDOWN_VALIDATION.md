# macOS 런타임 종료 후크 검증

<p align="center">
  <img src="https://repository-images.githubusercontent.com/693298224/6a87716f-3dbb-48a5-80e0-709e0a1ad133" alt="STFC Community Mod">
</p>

검사한 클라이언트: `1.000.53284` (`100053284`), 2026년 11월 14일 확인.
GameAssembly.dylib SHA-256: `a17be3929bc7545b2537093586d971ad800fe9ef4fe15a22063936b731491108`.

게임 종료 시 `exit -> __cxa_finalize_ranges -> il2cpp::GcHandle::~GcHandle ->
il2cpp::gc::GCHandle::Free` 경로가 런타임의 핸들 테이블이 이미 해제된 뒤에도 실행되었습니다.
종료 후크는 런타임이 해제되기 전에 네이티브 핸들 연산을 비활성화합니다. 이는 프로세스 종료 시 동작하며,
프로세스 내 재로드 보호 장치는 핸들을 비활성화하지 않습니다.

| 아키텍처 | Export | Export 크기 | Runtime::Shutdown 본문 | 본문 크기 |
| --- | --- | --- | --- | --- |
| arm64 | `0x493b6c` | 4바이트 | `0x500230` | 620바이트 |
| x86_64 | `0x472d00` | 16바이트 | `0x4f1ee0` | 608바이트 |

두 export 모두 SPUD의 아키텍처별 절대 패치에 필요한 크기보다 작습니다(ARM64 최대 32바이트,
Intel은 명령 경계에 맞춰 반올림한 24바이트). 코드는 ARM64 `b` 명령 또는 Intel의
`push rbp; mov rbp, rsp; pop rbp; jmp rel32` 래퍼를 검증하고 따라간 뒤 실제 본문에 후크를 등록합니다.
클라이언트 주소를 코드에 고정하지 않습니다. SPUD는 런타임에 확인된 대상을 로드된 이미지의 함수 경계와 대조합니다.

ARM64 본문은 스택 할당, 레지스터 저장, ADRP 로드로 시작하고 Intel 본문은 레지스터 저장, 스택 할당,
RIP 상대 로드로 시작합니다. 두 본문 모두 재배치에 충분한 크기입니다.
래퍼가 바뀌거나 본문이 거부되면 GC 핸들 해제가 보호되지 않은 채 진행되는 대신 진단 메시지와 함께 모드 시작이 실패합니다.

이 검증은 두 macOS 아키텍처에서 정적 후크 크기 적합성만 확인합니다. 게임 내 종료 동작이나 Windows는 검증하지 않았습니다.
