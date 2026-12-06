# IL2CPP 바인딩 참고

<p align="center">
  <img src="https://repository-images.githubusercontent.com/693298224/6a87716f-3dbb-48a5-80e0-709e0a1ad133" alt="STFC Community Mod">
</p>

모드는 형식이 지정된 C++ 바인딩을 통해 생성된 IL2CPP 코드를 호출합니다.
바인딩은 처음 사용할 때 멤버를 조회하고 메타데이터 형식을 확인한 뒤 결과를 프로세스 동안 캐시합니다.
조회 전에 런타임을 초기화해야 합니다.

## 라이브러리 경계

| 계층 | 담당 기능 |
| --- | --- |
| `src/libs/il2cpp/` | 메타데이터, 호출, 문자열, 박싱, 할당, GC 핸들, 디투어. 엔진이나 게임에 의존하지 않습니다. |
| `src/libs/unity/` | UnityEngine, UI, TextMeshPro, 입력, MonoBehaviour 인스턴스 추적. 게임에 의존하지 않습니다. |
| `src/mod/game/` | 도메인별 헤더에 정의된 STFC 클래스 바인딩 |

기능 파일은 바인딩을 호출하지만 바인딩을 선언하거나 원시 `il2cpp_*` API를 사용하지 않습니다.
모든 IL2CPP 게임에서 사용할 도우미는 `il2cpp`에, 모든 Unity 게임에서 사용할 도우미는 `unity`에 둡니다.
IL2CPP 라이브러리는 모드 설정이나 로깅에 의존하지 않고 `il2cpp::SetErrorHandler`를 통해 오류를 보고합니다.

## 바인딩 구조

바인딩은 `il2cpp::Object`를 상속하는 빈 구조체입니다.
구조체 포인터는 관리 객체 자체를 가리킵니다. `Class`는 어셈블리, 네임스페이스, 관리 형식을 지정합니다.

```cpp
#include <il2cpp/il2cpp.h>

struct ShipView : il2cpp::Object {
  using Class = il2cpp::Class<"Assembly-CSharp", "Digit.Prime.Ships", "ShipView">;

  float Scale() { return Get<"Scale", float>(); }
  void SetScale(float scale) { Set<"Scale">(scale); }
  int32_t count() { return Field<"_count", int32_t>(); }
  void SetCount(int32_t count) { SetField<"_count">(count); }
  bool Select(int32_t index) { return Call<"Select", bool>(index); }
  bool TryPick(int32_t& slot) { return Call<"TryPick", bool(int32_t&)>(slot); }

  static ShipView* Current() { return Class::Get<"Current", ShipView*>(); }
};
```

접근자 이름은 관리 멤버 이름을 따릅니다. 필드는 앞의 `_` 또는 `m_`를 제거한 lowerCamel을 사용합니다(`_count`는 `count()`).
속성과 메서드는 PascalCase 이름을 유지합니다. setter는 `SetX` 형식으로 이름을 지정합니다.
관리 값을 변환하는 도우미는 PascalCase를 사용합니다. `Name()`은 `std::string`을 반환하고 `name()`은 원시
`Il2CppString*`를 반환합니다.
중첩 형식의 클래스 이름에는 `"Outer/Inner"`를 사용합니다.
고정 너비 숫자 형식으로 네이티브 ABI를 명시적으로 유지합니다.

| 관리 클래스 | 바인딩 |
| --- | --- |
| MonoBehaviour | `isActiveAndEnabled()`, `transform()`, `gameObject()`를 제공하는 `unity::Behaviour`를 상속합니다. |
| 다른 컴포넌트 | `unity::Component`를 상속합니다. |
| 정적 멤버만 사용 | `struct X { using Class = il2cpp::Class<...>; static ... };` |
| 후크 대상에만 사용 | `using X = il2cpp::Class<...>;` |
| 대응 열거형 | 관리 멤버 이름을 사용하는 `enum class X : int32_t`. 모드 자체 열거형은 `kCamelCase`를 사용합니다. |

## 멤버와 호출

| 작업 | API |
| --- | --- |
| 인스턴스 속성 | `Get<"Name", T>()`, `Set<"Name">(value)` |
| 인스턴스 필드 | `Field<"_name", T>()`, `SetField<"_name">(value)` |
| 인스턴스 메서드 | `Call<"Name", R>(args...)` |
| 명시적 시그니처 | `Call<"Name", R(P...)>(args...)` |
| 정적 멤버 | `Class`를 통한 동일 작업 |

`R`의 기본값은 `void`입니다.
호출은 마지막 인자로 `MethodInfo*`를 전달해 네이티브 코드로 이동합니다. 가상 호출은 수신 객체에 따라 디스패치됩니다.
필드 읽기는 메타데이터 오프셋을 사용하고 쓰기는 런타임 setter를 사용하며 GC 쓰기 장벽도 적용합니다.

인자 형식으로 오버로드를 선택합니다.
`Foo::Class::TypeObject()`는 문자열 오버로드가 아닌 `System.Type` 오버로드를 선택합니다.
`std::ref(slot)`은 `ref` 또는 `out` 인자를 전달합니다.

명시적 `R(P...)` 시그니처는 인자를 `P`로 변환하고 축소 변환은 거부합니다.
`Call<"Select", void(int32_t)>(3)`은 정수 리터럴을 허용하지만 `int64_t` 변수는 거부합니다.
변환 검사는 forwarding 후 실행되므로 좁은 정수와 부동 소수점에는 `uint8_t{7}`, `1.0f`처럼 형식이 지정된 값을 사용해야 합니다.
`T&` 매개변수는 `std::ref` 없이 호출자의 변수를 직접 참조합니다.

### 메타데이터 검사

| C++ 형식 | 일치해야 하는 메타데이터 |
| --- | --- |
| 바인딩 클래스 포인터 | 선언한 클래스와 관련된 관리 참조. 이름이 지정된 바인딩, `Il2CppString*`, `Il2CppReflectionType*`를 포함합니다. |
| 형식이 지정되지 않은 포인터 | 관리 참조, `IntPtr`, `UIntPtr` 또는 비관리 포인터 |
| 정수 또는 열거형 | 크기가 같은 관리 정수 |
| `bool`, `float`, `double`, 구조체 | 종류와 크기가 일치해야 합니다. |

클래스나 멤버가 없거나 변경되면 한 번 보고합니다.
이후 호출은 아무 작업도 하지 않고 값 초기화된 결과를 반환합니다.
관리 예외는 바인딩 호출에서 처리하며 메서드당 한 번 보고하고 같은 기본 결과를 반환합니다.
따라서 예외가 후크를 타고 전파되어 게임 코드를 건너뛰지 않습니다.

수신 객체는 null이 아니어야 합니다. 게임이 반환한 포인터로 메서드를 호출하기 전에 null 여부를 확인하세요.

### 런타임 클래스와 컬렉션

`Class`가 없는 바인딩은 각 수신 객체의 런타임 클래스를 기준으로 조회하며 클래스와 스레드별로 캐시합니다.
이를 통해 `Widget<T>`, `MonoSingleton<T>`, `il2cpp::List<T>` 같은 제네릭 기반 클래스를 처리합니다.
관리 클래스가 클라이언트 빌드 사이에 이동한 경우 일부 게임 바인딩에서 이 형식을 사용합니다.
이 바인딩도 `src/mod/game/`에 둡니다.

`Object::HasMethod<F>(name)`은 호출하지 않고 런타임 클래스의 메서드 존재 여부를 확인합니다.
`CallOnField<"field", T, "Method", R>()`는 값 형식 필드에서 매개변수가 없는 메서드를 직접 호출합니다.

`il2cpp::List<T>`는 인덱스 읽기와 `Set`, `Add`, `RemoveAt`, `Clear`를 지원합니다.
반복자는 `Count`를 한 번 읽습니다. 반복 중에는 목록을 수정하지 마세요.
`il2cpp::Array<T>`는 관리 배열을 뷰로 제공하며 `Set`은 참조 쓰기 장벽을 적용합니다.

### Unity 내부 호출

Unity 바인딩은 엔진 내부 호출에 함수 지역 정적 `il2cpp::ICall<Signature>` 객체를 사용합니다.
예를 들어 `unity::Input`은 `UnityEngine.Input::GetKeyInt(UnityEngine.KeyCode)`에 바인딩합니다.
처음 사용할 때 조회합니다. 호출이 없으면 한 번 보고하고 값 초기화된 결과를 반환합니다.
다른 대체 경로가 필요할 때는 `operator bool`로 사용 가능 여부를 확인하세요.

## 후크

모든 후크는 설치 함수마다 하나씩 생성하는 `il2cpp::HookSet`을 통해 설치합니다. 각 후크를 `IL2CPP_STAGE(set, method,
hook)`으로 등록하고 IL2CPP export 같은 네이티브 함수는 `IL2CPP_STAGE_AT(set, address, hook)`으로 등록한 뒤 `Commit()`을 호출하세요.
후크 이름은 `Class_Method_Hook` 형식을 따릅니다. 첫 번째 매개변수는 `auto original`, 수신 객체는 `_this`입니다.

```cpp
#include <il2cpp/hook.h>

void ShipView_Select_Hook(auto original, ShipView* _this, int32_t index)
{
  original(_this, index);
}

bool InstallShipView()
{
  il2cpp::HookSet hooks("ShipView");
  IL2CPP_STAGE(hooks, ShipView::Class::Method("Select", 1), ShipView_Select_Hook);
  return hooks.Commit();
}
```

하나의 집합은 SPUD 트랜잭션으로 설치되므로 모든 후크가 설치되거나 하나도 설치되지 않습니다. 메서드가 없거나 주소가
null이면 `Commit()`은 아무것도 설치하지 않습니다. 중간 단계가 실패하면 앞선 단계도 취소되므로 집합의 나머지 후크 없이
일부 후크만 실행되지 않습니다. `Commit()`은 설치 여부를 반환하며 설치 함수도 이를 반환해 모드가 기능 상태를 보고하게 합니다.
SPUD는 진입 및 종료 호출 수를 계산하는 분리 가능한 후크만 등록합니다. 커밋된 후크는 분리되어 프로세스가 끝날 때까지 유지됩니다.

모든 실패는 라이브러리가 `[IL2CPP] <set> not installed: <why>` 형식으로 보고합니다. 메서드를 찾지 못한 조회도 그 이름을 기록합니다.
기능은 후크 성공이나 실패를 별도로 로그에 남기지 않습니다.
여러 기능이 공유하는 후크는 별도 집합에 두고 함수 지역 정적 객체에서 한 번 커밋합니다.

SPUD는 한 함수의 디투어를 안전하게 연결하므로 두 후크가 같은 네이티브 코드를 대상으로 삼을 수 있습니다.
다만 동일 메서드가 생성 코드를 공유하면 한 메서드의 후크가 다른 메서드의 수신 객체에 대해서도 실행될 수 있습니다.
대상이 같은 본문을 공유할 수 있음을 기능이 알고 있다면 `il2cpp::DetourTarget`, 즉 SPUD가 패치하는 주소를 비교하고
공유 본문에 후크를 한 번만 설치하세요.

| 조회 | 선택 기준 |
| --- | --- |
| `Class::Method("Select")` | 이름, 인자 개수 무관 |
| `Class::Method("Select", 1)` | 이름과 매개변수 개수 |
| `Class::Method("Select", {"System.Int32"})` | 관리 매개변수 형식 이름 |
| `Class::Method<void(int32_t)>("Select")` | `this`를 제외한 전체 인스턴스 시그니처 |
| `Class::StaticMethod<void(int32_t)>("Select")` | 클래스 생성자를 실행하지 않는 전체 정적 시그니처 |

이름으로 조회할 때 클래스 자체에 메서드가 없으면 기반 클래스의 메서드를 대신 찾습니다.
해당 메서드에 후크를 설치하면 모든 하위 클래스의 기반 메서드가 디투어됩니다. 필요한 경우 `Method::Info()->klass`를 확인하세요.
`Class::HasField<"_name", T>()`와 `Class::HasProperty<"Name", T>()`는 객체를 읽지 않고 멤버 존재 여부를 확인합니다.
값이 0으로 읽힐 때 게임 동작을 실행하게 되는 후크에만 사용하세요. 멤버가 없으면 이미 보고됩니다.

게임 메서드마다 디투어를 하나만 설치하고, 기능별 처리는 그 디투어에서 분기하는 방식을 우선하세요.

SPUD는 패치 전에 Windows에서는 이미지의 unwind 테이블, macOS에서는 함수 시작 목록을 사용해 대상 크기를 측정하고
본문으로 바로 점프하는 진입점은 따라갑니다. 패치 크기보다 대상이 작으면 거부하고 SPUD 사유를 집합에 보고합니다.
설치 함수에서 SPUD, 라이브러리, 덤프 검사기가 이미 수행하는 검사를 반복하지 마세요.
게임 업데이트로 바인딩을 복구할 때는 `dump.cs`에 나온 게임 시그니처와 일치시킵니다.
런타임 근거가 있을 때만 숨겨진 `MethodInfo*` 처리를 변경하세요.

## 객체와 수명

| API | 동작 |
| --- | --- |
| `il2cpp::New<T>(args...)` | 메모리를 할당하고 일치하는 생성자를 실행합니다. |
| `il2cpp::Allocate<T>()` | 매개변수 없는 생성자의 생성 코드가 없는 클래스에 생성자를 실행하지 않고 메모리를 할당합니다. |
| `NewString`, `ToUtf8`, `Equals` | 관리 문자열을 만들거나 변환하거나 비교합니다. |
| `ToString` | 임의의 객체를 관리 문자열로 변환합니다. |
| `Box` | 기본 형식을 박싱합니다. |
| `Nullable<T>` | 값 형식 `System.Nullable<T>`입니다. |
| `Is<T>`, `As<T>` | 바인딩 클래스에 대해 수신 객체 형식을 확인하거나 캐스팅합니다. |
| `InvokeBound` | 단일 캐스트 델리게이트 메서드를 직접 실행합니다. 관리 예외는 호출자에게 전파되어 대체 경로를 사용할 수 있습니다. |
| `NewDelegate` | 필요하면 네이티브 리다이렉트를 지정해 정적 메서드에 델리게이트를 연결합니다. |

GC는 네이티브 스택을 검사하므로 지역 변수의 관리 포인터는 계속 추적됩니다.
C++ 정적 변수나 힙 객체에 저장하는 포인터는 `GcHandle::Strong` 루트가 필요합니다.
런타임 종료 전에 루트를 해제하세요. 루트 해제가 Unity 네이티브 리소스를 파괴하지는 않습니다.

`unity::Track<T>()`은 후크 설치 시점부터 해당 클래스와 하위 클래스의 인스턴스를 추적합니다.
그보다 먼저 생성된 인스턴스는 찾을 수 없습니다.
`unity::Newest<T>()`는 가장 최근에 추적된 인스턴스를 반환합니다.
`unity::Instances<T>()`는 생성 순서대로 대여 포인터 스냅샷을 보유합니다.
이 포인터는 현재 프레임의 게임 스레드에서 사용하세요.

라이브러리에서는 `<il2cpp/api.h>`를 통해 원시 SDK를 사용할 수 있습니다.
macOS에서 `il2cpp::Initialize`는 로드된 GameAssembly 이미지에서 export를 찾습니다.
Windows는 저장소에 포함된 import 라이브러리를 사용합니다.

테스트와 플랫폼 빌드는 [기여자 검사 안내](../CONTRIBUTING.md#run-checks-before-submitting)를 참고하고,
덤프 비교 명령은 [바인딩 복구 안내](../CONTRIBUTING.md#repair-bindings-after-a-game-update)를 참고하세요.
