# AR_FloorSun

Android 휴대폰에서 AR 카메라와 3D 오브젝트 표시, 전면 카메라 기반 얼굴 추적을 실습하는 Unity 프로젝트입니다.

## 개발 환경

| 항목 | 버전 / 대상 |
| --- | --- |
| Unity Editor | 2022.3.62f2 |
| 실행 대상 | Android 휴대폰 |
| AR Foundation | 5.2.2 |
| ARCore XR Plugin | 5.2.2 |
| Universal Render Pipeline | 14.0.12 |

## 작업 씬

현재 빌드에 등록된 실습 씬은 `Assets/Settings/Project Configuration/SampleScene.unity`입니다.

주요 오브젝트는 다음과 같습니다.

| 오브젝트 | 역할 |
| --- | --- |
| AR Session | AR 세션을 관리합니다. |
| AR Session Origin | AR 카메라와 추적 오브젝트의 좌표 기준을 구성합니다. |
| AR Camera | 카메라 영상과 가상 오브젝트를 표시합니다. |
| Cube | 카메라 영상 위에 3D 오브젝트가 표시되는지 확인합니다. |

## 큐브 출력 확인

`Cube`는 SampleScene의 Hierarchy에 독립적인 오브젝트로 배치했습니다. 카메라 앞에서 보이도록 위치와 크기를 조정하고, Android 휴대폰에서 카메라 영상 위에 큐브가 표시되는 것을 확인했습니다.

이 과정은 씬에 배치한 오브젝트의 렌더링을 확인하는 실습입니다. 평면 인식이나 화면 터치에 따라 큐브를 생성하는 기능과는 구분합니다.

현재 얼굴 추적 실습 씬에서는 Cube를 비활성화한 상태입니다. 큐브 표시를 다시 확인하려면 Hierarchy에서 Cube를 활성화합니다.

## 전면 카메라 및 얼굴 추적 설정

1. Hierarchy에서 `AR Camera`를 선택합니다.
2. `AR Camera Manager > Facing Direction`을 `User`로 설정합니다.
3. `AR Session Origin`의 `AR Face Manager`를 활성화합니다.
4. `Face Prefab`에 `Assets/_BasicFaceFilter/Prefabs/ARDefaultFace.prefab`을 할당합니다.
5. `Maximum Face Count`를 `1`로 설정합니다.

Android 휴대폰에서 전면 카메라로 얼굴 영상이 출력되는 것을 확인했습니다. 카메라 영상 출력과 얼굴 추적 성공 여부는 별도로 확인해야 합니다.

얼굴이 감지되면 AR Face Manager가 연결된 프리팹을 생성하고 추적 정보를 갱신합니다. 얼굴 오브젝트를 직접 생성하거나 활성화하기 위한 별도 코드는 추가하지 않았습니다.

## 얼굴 프리팹과 머티리얼

`ARDefaultFace`의 주요 구성은 다음과 같습니다.

| 컴포넌트 | 역할 |
| --- | --- |
| AR Face | 감지된 얼굴의 추적 정보를 관리합니다. |
| AR Face Mesh Visualizer | 얼굴 데이터로 메시를 생성하고 갱신합니다. |
| Mesh Filter | 생성된 얼굴 메시를 렌더러에 제공합니다. |
| Mesh Renderer | 연결된 머티리얼로 얼굴 메시를 표시합니다. |
| Mesh Collider | 얼굴 메시 형태의 충돌을 처리합니다. |

Mesh Renderer에는 `Face Debug MAT`을 연결했습니다. 해당 머티리얼은 URP/Lit 셰이더를 사용하는 초록색 디버그용 머티리얼입니다.

### 얼굴 메시가 표시되지 않는 문제 수정

카메라 영상은 출력되지만 얼굴 메시가 보이지 않아 프리팹을 확인했습니다. 머티리얼은 연결되어 있었으나 **Mesh Filter가 누락되어 있었습니다.**

Mesh Collider는 충돌 처리용이므로 Mesh Filter의 렌더링 역할을 대신하지 않습니다. `ARDefaultFace.prefab`에 Mesh Filter를 추가해 메시를 표시할 수 있는 구성으로 수정했습니다.

Mesh Filter의 `Mesh` 항목은 편집 상태에서 비어 있어도 정상입니다. 얼굴 인식 시 AR Face Mesh Visualizer가 메시를 생성해 자동으로 연결합니다.

## Android 실행 및 확인

1. Unity Hub에서 Unity 2022.3.62f2로 프로젝트를 엽니다.
2. 패키지 로딩과 에셋 임포트가 완료될 때까지 기다립니다.
3. SampleScene을 열고 전면 카메라 설정과 Face Prefab 연결을 확인합니다.
4. Build Settings에서 Android를 선택하고 SampleScene이 빌드 목록에 포함되어 있는지 확인합니다.
5. ARCore 지원 휴대폰에 빌드·설치하고 카메라 권한을 허용합니다.
6. 얼굴을 카메라에 비추고 얼굴 메시가 표시되는지 확인합니다.

## 검증 상태

- Android 휴대폰에서 카메라 영상 위에 큐브가 표시되는 것을 확인했습니다.
- Android 휴대폰에서 전면 카메라로 얼굴 영상이 출력되는 것을 확인했습니다.
- AR Face Manager와 ARDefaultFace의 연결을 확인했습니다.
- ARDefaultFace에 누락된 Mesh Filter를 추가했습니다.
- **Mesh Filter 추가 후 얼굴 메시가 실제 휴대폰에서 표시되는지는 추가 검증이 필요합니다.**
