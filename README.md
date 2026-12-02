<div align="center">

# miniRT

**광선과 물체의 교점을 직접 계산해 장면을 그리는 C 레이 트레이서 (42서울 팀 과제, 렌더링 코어 작업 저장소)**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![MiniLibX](https://img.shields.io/badge/MiniLibX-555555?style=flat-square)
![Ray Tracing](https://img.shields.io/badge/Ray_Tracing-6366F1?style=flat-square)
![42Seoul](https://img.shields.io/badge/42Seoul-팀_과제-000000?style=flat-square)
![score](https://img.shields.io/badge/score-125%25-2EA44F?style=flat-square)

</div>

> 팀 과제의 최종 제출본은 [team-miniRT/miniRT](https://github.com/team-miniRT/miniRT)에 있습니다. 이 저장소는 그중 제가 맡은 렌더링 부분(교점 계산, 조명, 그림자)을 먼저 만들고 실험한 작업 공간입니다(2024.06 ~ 2024.07).

> 동료 평가 코멘트: "원뿔을 최적화하기 위해 각뿔로 만드신 부분이 인상적이었습니다." (125%)

## 과제 소개

카메라에서 화면의 픽셀마다 광선을 쏘고, 그 광선이 처음 만나는 물체와 조명을 계산해 색을 정합니다. 외부 그래픽 라이브러리 없이 MiniLibX로 창을 띄우고 픽셀을 하나씩 찍습니다.

팀 저장소에서 완성한 내용은 다음과 같습니다.

- 평면, 구, 원기둥, 원뿔 방정식을 직접 유도해 광선과의 교점 계산
- 퐁 반사 모델, 하드 섀도우, 여러 색의 조명
- 보너스: 체커보드, 범프 맵
- `.rt` 장면 파일 파싱과 에러 처리
- 팀 컨벤션과 Git 브랜치 전략으로 협업

## 이 저장소에서 구현한 것

| 영역 | 파일 | 내용 |
|:--|:--|:--|
| 벡터 | `vector/` | 덧셈, 뺄셈, 스칼라 곱·나눗셈, 내적, 외적, 단위 벡터 |
| 카메라 | `ray/cam.c` | 1200×900 캔버스 비율에 맞춘 뷰포트와 왼쪽 아래 기준점 계산 |
| 교점 | `hit/hit.c` | 물체 목록을 돌며 가장 가까운 교점만 남김 (`tmax`를 교점 거리로 줄여 나감) |
| 구 | `sphere/sphere.c` | 2차 방정식 판별식(`half_b` 형태)으로 가까운 근부터 확인 |
| 평면 | `sphere/plane.c` | 법선과 상수항으로 평면을 표현하고 광선과 평행하면 제외 |
| 원기둥 | `sphere/cylinder.c` | 위아래 뚜껑은 평면 교점이 반지름 안에 있는지로, 옆면은 축 기준 판별식과 높이 범위로 판단 |
| 조명 | `ray/phong_light.c` | 주변광(ambient) + 난반사(diffuse) + 정반사(specular) |
| 그림자 | `ray/shadow.c` | 교점에서 광원까지 광선을 다시 쏴서 중간에 물체가 있으면 그 광원은 빼고 계산 |

### 고민한 점

- **자기 자신과 다시 부딪히는 문제.** 그림자 광선을 교점에서 바로 쏘면 부동소수점 오차로 같은 면과 다시 교차합니다. 시작점을 법선 방향으로 `EPSILON`(1e-6)만큼 띄워서 해결했습니다.
- **원기둥은 면이 셋.** 옆면과 뚜껑 두 개를 따로 계산하고, 뚜껑과 먼저 만나더라도 옆면을 한 번 더 확인해 더 가까운 교점을 고르게 했습니다.
- **가장 가까운 물체만 보이게.** 물체마다 교점을 구할 때 지금까지 찾은 가장 가까운 거리를 상한으로 넘겨서, 뒤에 가려진 물체는 자연스럽게 걸러지게 했습니다.

## 실행

macOS와 MiniLibX(`-framework OpenGL -framework AppKit`) 기준입니다.

```bash
make
./miniRT        # 창이 뜨고 장면이 그려짐, ESC나 창 닫기 버튼으로 종료
```

이 저장소의 장면은 `main.c`의 `scene_init()`에 코드로 정해져 있습니다(평면 하나, 원기둥 하나, 점광원 하나). `.rt` 파일을 읽는 기능은 팀 저장소에 있습니다.

## 파일 구조

```
mandatory/
├── main.c          장면 초기화, 픽셀마다 광선 계산 후 이미지에 출력
├── utile.c         키 입력, 창 닫기, 픽셀 쓰기
├── structor.h      벡터, 광선, 카메라, 물체, 장면 구조체
├── vector/         벡터 연산
├── ray/            카메라, 광선, 퐁 조명, 그림자
├── sphere/         구, 평면, 원기둥, 물체 리스트
└── hit/            가장 가까운 교점 찾기
```
