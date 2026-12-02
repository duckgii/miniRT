<div align="center">

# miniRT

**광선과 물체의 교점을 직접 계산해 장면을 그리는 C 레이 트레이서 (42서울 팀 과제, 렌더링 코어 작업 저장소)**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![MiniLibX](https://img.shields.io/badge/MiniLibX-555555?style=flat-square)
![Ray Tracing](https://img.shields.io/badge/Ray_Tracing-6366F1?style=flat-square)
![42Seoul](https://img.shields.io/badge/42Seoul-팀_과제-000000?style=flat-square)
![score](https://img.shields.io/badge/score-125%25-2EA44F?style=flat-square)

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/demo-07_all.png" width="80%" alt="팀 miniRT 렌더링 결과">

</div>

> 팀 과제의 최종 제출본은 [team-miniRT/miniRT](https://github.com/team-miniRT/miniRT)에 있습니다. 이 저장소는 그중 제가 맡은 렌더링 부분(교점 계산, 조명, 그림자)을 먼저 만들고 실험한 작업 공간입니다(2024.06 ~ 2024.07).

> 동료 평가 코멘트: "원뿔을 최적화하기 위해 각뿔로 만드신 부분이 인상적이었습니다." (125%)

## 과제 소개

카메라에서 화면의 픽셀마다 광선을 쏘고, 그 광선이 처음 만나는 물체와 조명을 계산해 색을 정합니다. 외부 그래픽 라이브러리 없이 MiniLibX로 창을 띄우고 픽셀을 하나씩 찍습니다.

팀 저장소에서 완성한 내용은 다음과 같습니다.

- 평면, 구, 원기둥 방정식을 직접 유도해 광선과의 교점 계산. 원뿔은 삼각형 면 여러 개로 만든 각뿔로 근사
- 퐁 반사 모델, 하드 섀도우, 여러 색의 조명
- 보너스: 체커보드, 지구 텍스처와 노멀 맵(범프 맵), 픽셀당 4점 안티에일리어싱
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

## 실행 가이드

두 부분으로 나눴습니다. A는 이 저장소(장면이 코드에 고정된 렌더링 프로토타입), B는 `.rt` 파일을 읽는 팀 최종본입니다. 터미널 화면은 GitHub Actions macOS 러너(macOS 26, Apple clang 21)에서 실제로 실행한 결과입니다.

### 준비물

| 항목 | 내용 |
|:--|:--|
| 운영체제 | macOS (Makefile이 `-framework OpenGL -framework AppKit`으로 링크) |
| 컴파일러 | Xcode Command Line Tools. 없으면 `xcode-select --install` |
| 그래픽 라이브러리 | MiniLibX (macOS용 `minilibx_opengl`). 42 클러스터 맥에는 이미 깔려 있습니다 |

개인 맥이라면 MiniLibX를 먼저 설치합니다.

```bash
git clone https://github.com/Db1zz/minilibx_opengl.git
cd minilibx_opengl && make
sudo mkdir -p /usr/local/lib /usr/local/include
sudo cp libmlx.a /usr/local/lib/ && sudo cp mlx.h /usr/local/include/
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/fr-04-mlx-install.png" width="720" alt="MiniLibX 설치">

설치 과정을 캡처와 함께 더 자세히 보려면 [fract_ol 실행 가이드 2단계](https://github.com/duckgii/fract_ol#2단계-minilibx-설치-개인-맥만)를 참고하세요.

### A. 이 저장소 (렌더링 프로토타입)

**A-1. 코드 받기**

```bash
git clone https://github.com/duckgii/miniRT.git
cd miniRT
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/m-01-clone.png" width="720" alt="git clone">

**A-2. 빌드**

```bash
make
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/m-02-make.png" width="720" alt="make">

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/m-03-ls.png" width="720" alt="실행 파일 확인">

**A-3. 실행**

```bash
./miniRT
```

인자는 받지 않습니다. 장면은 `mandatory/main.c`의 `scene_init()`에 코드로 정해져 있습니다.

| 물체 | 값 |
|:--|:--|
| 카메라 | 원점 (0, 0, 0), 화면 1200×900 |
| 평면 | 점 (0, -9, 0), 법선 (0, 1, 0), 색 (0, 0.5, 0.5) |
| 원기둥 | 중심 (0, 0, -10), 축 (0, 1, 0), 높이 10, 반지름 4, 색 (0, 0.5, 0.5) |
| 점광원 | (0, 10, 0), 흰색, 밝기 0.5 |
| 주변광 | 흰색 × 0.1 |

1200×900 창이 뜨고 아래 장면이 그려집니다. 원기둥 위 뚜껑에 광원의 반사광이 맺히고, 바닥 평면에는 원기둥 그림자가 생깁니다. 아무 물체에도 맞지 않은 광선은 하늘색 그라데이션 배경이 됩니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a04fa35c86e0162ba1294caddbfdf684c1cf9d25/out/miniRT/img/rt-scene.png" width="720" alt="miniRT 렌더링 결과">

`ESC`(키코드 53)나 창 닫기 버튼으로 끝냅니다. CI에서 `ESC`를 보냈을 때 프로세스가 끝나는 것도 확인했습니다.

**A-4. 정리**

```bash
make fclean
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/m-04-fclean.png" width="720" alt="make fclean">

### B. 팀 최종본 (`.rt` 장면 파일)

**B-1. 코드 받기와 빌드**

```bash
git clone https://github.com/team-miniRT/miniRT.git team-miniRT
cd team-miniRT
make
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/t-01-clone.png" width="720" alt="팀 저장소 clone">

최신 Apple clang(21)에서는 `get_cone_data.c`의 `frist` 변수가 "값만 넣고 쓰지 않는 변수"로 잡혀 `-Werror` 때문에 빌드가 멈춥니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/t-02-make.png" width="720" alt="make 오류">

코드를 고치지 않고 `-Werror`만 빼서 빌드합니다. `-Imlx`는 Makefile의 원래 값이라 그대로 둡니다.

```bash
make CFLAGS='-Imlx -Wall -Wextra'
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/t-02b-make-cflags.png" width="720" alt="CFLAGS 바꿔 빌드">

보너스(안티에일리어싱, 텍스처)는 `make bonus CFLAGS='-Imlx -Wall -Wextra'`로 빌드합니다. 실행 파일 이름은 똑같이 `miniRT`입니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/t-03-make-bonus.png" width="720" alt="make bonus">

**B-2. `.rt` 파일 형식**

한 줄에 요소 하나를 씁니다. 좌표와 벡터는 `x,y,z`, 색은 `R,G,B`(0~255)입니다. `#`으로 시작하는 줄은 주석입니다.

| 요소 | 형식 | 예 |
|:--|:--|:--|
| 주변광 (1개) | `A 밝기 색` | `A 0.2 255,255,255` |
| 카메라 (1개) | `C 위치 방향 시야각` | `C 0,0,-20 0,0,1 70` |
| 점광원 (1개 이상) | `L 위치 밝기 [색]` | `L -15,15,-15 0.7 255,255,255` |
| 구 | `sp 중심 지름 색 [CHECKER 또는 EARTH]` | `sp 0,0,10 12 255,60,60` |
| 평면 | `pl 점 법선 색` | `pl 0,-6,0 0,1,0 200,200,200` |
| 원기둥 | `cy 중심 축 지름 높이 색` | `cy -8,0,10 0,1,0 6 12 0,128,255` |
| 원뿔 | `cone 중심 축 지름 높이 색` | `cone -8,0,10 0,1,0 8 12 255,200,0` |
| 삼각형 | `tri 점1 점2 점3 색` | `tri 0,0,0 1,0,0 0,1,0 255,0,0` |

구 뒤에 `CHECKER`를 붙이면 체커보드 무늬, `EARTH`를 붙이면 `xpm_files/earth.xpm` 텍스처와 `earthnormal.xpm` 노멀 맵이 입혀집니다. 텍스처 경로가 상대 경로라서 저장소 루트에서 실행해야 합니다.

**B-3. 장면 렌더링**

```bash
./miniRT 장면파일.rt
```

1920×1080 창이 뜨고, 계산이 끝나면 한 번에 그림이 나타납니다. 아래는 모두 보너스 빌드로 렌더링한 결과입니다.

아래 7개는 이 가이드를 위해 만든 장면 파일입니다. 기능을 하나씩 보여 주도록 골랐습니다. 실행 결과를 보면 x 좌표가 클수록 화면 왼쪽에 놓이니, 장면을 직접 만들 때 참고하세요.

#### 1. 구와 평면

빨간 구 하나와 바닥 평면입니다. 위쪽 점광원 때문에 구에 정반사 하이라이트가 생기고, 바닥에는 그림자가 떨어집니다.

```
A 0.2 255,255,255
C 0,0,-20 0,0,1 70
L -15,15,-15 0.7 255,255,255
sp 0,0,10 12 255,60,60
pl 0,-6,0 0,1,0 200,200,200
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/demo-01_sphere.png" width="720" alt="1. 구와 평면">

#### 2. 원기둥

세워 둔 파란 원기둥과 축을 `1,1,0`으로 기울인 주황 원기둥입니다. 옆면과 위아래 뚜껑이 모두 그려집니다.

```
A 0.2 255,255,255
C 0,4,-25 0,0,1 70
L -15,20,-10 0.7 255,255,255
cy -8,0,10 0,1,0 6 12 0,128,255
cy 8,0,10 1,1,0 6 12 255,160,0
pl 0,-6,0 0,1,0 220,220,220
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/demo-02_cylinder.png" width="720" alt="2. 원기둥">

#### 3. 원뿔

축이 y인 원뿔과 축이 x인 원뿔입니다. 팀 구현은 원뿔을 옆면 삼각형 4개(`CONE_N 4`)로 이루어진 각뿔로 근사해서, 결과도 사각뿔 모양으로 나옵니다.

```
A 0.2 255,255,255
C 0,4,-25 0,0,1 70
L -15,20,-10 0.7 255,255,255
cone -8,0,10 0,1,0 8 12 255,200,0
cone 8,0,10 1,0,0 8 12 0,200,120
pl 0,-6,0 0,1,0 220,220,220
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/demo-03_cone.png" width="720" alt="3. 원뿔">

#### 4. 여러 색 조명

빨강, 파랑, 초록 점광원 세 개를 켰습니다. 구 표면이 조명 방향마다 다른 색을 받고, 바닥 그림자도 조명별로 갈라집니다.

```
A 0.1 255,255,255
C 0,4,-25 0,0,1 70
L -20,15,-5 0.6 255,0,0
L 20,15,-5 0.6 0,0,255
L 0,20,-15 0.3 0,255,0
sp 0,0,10 12 255,255,255
pl 0,-6,0 0,1,0 255,255,255
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/demo-04_multi_light.png" width="720" alt="4. 여러 색 조명">

#### 5. 체커보드 (보너스)

구 뒤에 `CHECKER`를 붙이면 체커보드 무늬가 입혀집니다. 옆은 일반 구입니다.

```
A 0.2 255,255,255
C 0,4,-25 0,0,1 70
L -15,20,-10 0.7 255,255,255
sp -8,0,10 12 255,255,255 CHECKER
sp 8,0,10 12 255,80,80
pl 0,-6,0 0,1,0 200,200,200
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/demo-05_checker.png" width="720" alt="5. 체커보드 (보너스)">

#### 6. 텍스처와 범프 맵 (보너스)

구 뒤에 `EARTH`를 붙이면 `earth.xpm` 텍스처와 `earthnormal.xpm` 노멀 맵이 입혀집니다. 비스듬히 비추는 조명에 산맥의 요철이 드러납니다.

```
A 0.15 255,255,255
C 0,0,-25 0,0,1 70
L -25,10,-10 0.8 255,255,255
sp 0,0,10 20 255,255,255 EARTH
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/demo-06_earth_bump.png" width="720" alt="6. 텍스처와 범프 맵 (보너스)">

#### 7. 모두 한 장면에

구, 원기둥, 원뿔, 체커보드 구, 평면, 조명 두 개를 한 장면에 넣었습니다. 카메라를 살짝 아래로 향하게 했습니다(`0,-0.15,1`). CI에서 렌더링에 약 2분 50초 걸렸습니다.

```
A 0.15 255,255,255
C 0,6,-30 0,-0.15,1 70
L -20,25,-10 0.6 255,255,255
L 20,15,-15 0.4 255,220,180
pl 0,-6,0 0,1,0 210,210,210
sp -12,0,10 12 255,60,60
cy 0,0,15 0,1,0 7 12 0,128,255
cone 12,0,10 0,1,0 9 12 255,200,0
sp 4,-3,0 6 255,255,255 CHECKER
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/demo-07_all.png" width="720" alt="7. 모두 한 장면에">

#### 저장소에 들어 있는 장면 파일

팀 저장소 루트의 `.rt` 파일을 그대로 렌더링했습니다. `#`으로 시작하는 줄은 주석이라 무시됩니다.

**`a.rt`** 초록 주변광, 자홍색 평면 위의 체커보드 구입니다.

<details>
<summary>`a.rt` 내용 보기</summary>

```
A 0.1 0,255,0
C 0,0,-10 0,0,1 70
L 0,10,10 0.7 255,255,255
#L -3,-15,10 0.5 255,0,0
#L -5,10,0 0.2 0,255,0
 pl 0,-5,0 0,1,0 255,0,255
# pl 0,-5.5,30 0,0,1 30,120,0
 sp -3,1,10 3 255,255,255 CHECKER
#sp 0,5,10 4 100,20,255
#sp 0,0,10 3 0,255,0
#sp 3,1,10 3 255,255,255 EARTH
#cy 5,2,5 1,1,1 10 5 255,0,255
#cy -5,1,5 0,1,0 5.2 5.42 255,0,255
# cone 0,1,10 1,1,1 3 4 255,255,255
#cone 6,1,40 1,-1,1 3 4 250,250,250
```
</details>

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/repo-a.png" width="720" alt="`a.rt`">

**`cam_test.rt`** 카메라가 -z 방향을 보는지 확인하는 장면입니다. 흰 구 하나가 보입니다.

<details>
<summary>`cam_test.rt` 내용 보기</summary>

```
A 0.2 255,255,255
C 0,0,0 0,0,-1 70
L 0,0,0 0.7 255,255,255
#sp 0,0,40 20 255,0,0
sp 0,0,-40 20 255,255,255
#sp -40,0,0 20 0,255,0
#sp 40,0,0 20 0,0,255
#cone 0,-40,0 0,0,-1 20 20 0,0,250
#cone 0,40,0 0,-1,0  20 20 255,0,0
```
</details>

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/repo-cam_test.png" width="720" alt="`cam_test.rt`">

**`cones.rt`** 원기둥·원뿔 줄은 모두 주석이고, 빨간 구 9개가 3×3으로 놓여 있습니다. 광원이 카메라와 같은 자리에 있습니다.

<details>
<summary>`cones.rt` 내용 보기</summary>

```
A 0.2 255,255,255
C 0,0,0 0,0,1 70
# L 5,0,0 0.5 255,255,255
L 0,0,0 0.5 255,255,255
# pl 0,-4,-4 0,1,0 255,255,255
# sp 7,0,40 10 255,255,255 EARTH
# cy 10,10,40       0,0,1 5 5 0,255,0
# cy 0,10,40        0,1,0 5 5 0,255,0
# cy -10,10,40      1,0,0 5 5 0,255,0
# cy 10,0,40       0,0,-1 5 5 0,255,0
# cy 0,0,40        0,-1,0 5 5 0,255,0
# cy -10,0,40      -1,0,0 5 5 0,255,0
# cy 10,-10,40       1,0,1 5 5 0,255,0
# cy 0,-10,40        1,1,0 5 5 0,255,0
# cy -10,-10,40      0,1,1 5 5 0,255,0

# cone 10,10,40        0,0,1   5 5  0,255,0
# cone 0,10,40         0,1,0   5 5  0,255,0
# cone -10,10,40       1,0,0   5 5  0,255,0
# cone 10,0,40         1,1,1   5 5   0,255,0
# cone 0,0,40          0,-1,0  5 5  0,255,0
# cone -10,0,40       -1,0,0   5 5  0,255,0
# cone 10,-10,40       1,0,1   5 5  0,255,0
# cone 0,-10,40        1,1,0   5 5  0,255,0
# cone -10,-10,40      0,0,-1  5 5  0,255,0
# sp 0,0,40 20 255,0,0
sp 10,10,40     3  255,0,0
sp 0,10,40      3  255,0,0
sp -10,10,40    3  255,0,0
sp 10,0,40      3  255,0,0
sp 0,0,40       3  255,0,0
sp -10,0,40     3  255,0,0
sp 10,-10,40    3  255,0,0
sp 0,-10,40     3  255,0,0
sp -10,-10,40   3  255,0,0
```
</details>

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/repo-cones.png" width="720" alt="`cones.rt`">

**`two_lights.rt`** 이름과 달리 켜져 있는 조명은 하나(`L -15,0,0`)입니다. 기울어진 초록 원기둥과 원뿔(사각뿔)이 보입니다.

<details>
<summary>`two_lights.rt` 내용 보기</summary>

```
A 0.2 255,255,255
C 0,0,0 0,0,1 70
# L 5,0,0 0.5 255,255,255
L -15,0,0 0.5 255,255,255
# pl 0,-4,-4 0,1,0 255,255,255
# sp 7,0,40 10 255,255,255 EARTH
cy    7,0,40    1,1,1 10     10 0,255,0
cone -7,0,40    0,1,0 10     10 0,255,0
```
</details>

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/71cd2db921e6f9a770df599550a5f31828cd23cb/out/team-miniRT/img/repo-two_lights.png" width="720" alt="`two_lights.rt`">

저장소의 `b.rt`는 카메라 방향이 `0,0,0`이라 렌더링되지 않고 에러로 끝납니다. 아래 B-4의 마지막 화면이 그 결과입니다.


**B-4. 잘못된 입력**

파일 이름, 확장자, 파일 내용이 잘못되면 `miniRT: ` 뒤에 원인을 출력하고 끝납니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/err-01-noarg.png" width="720" alt="인자 없음"><br>
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/err-02-ext.png" width="720" alt="확장자"><br>
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/err-03-nofile.png" width="720" alt="없는 파일"><br>
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/err-04-badline.png" width="720" alt="좌표 모자람"><br>
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/err-05-nocam.png" width="720" alt="카메라 없음"><br>
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/err-06-twoamb.png" width="720" alt="주변광 두 개"><br>
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/err-07-unknown.png" width="720" alt="모르는 요소"><br>
<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/err-08-brt.png" width="720" alt="b.rt">

어떤 줄이 문제인지(`sphere`, `camera`, `ambient light` 등)는 정확히 나오지만, 뒤의 설명이 `Resource temporarily unavailable`로 나오는 경우가 있습니다. `rt_error_handler()`가 `errno`가 0이 아니면 준비한 메시지 대신 `strerror(errno)`를 출력하는데, 창을 띄우는 과정에서 `errno`에 남은 값이 찍힌 것입니다. 위 화면은 CI(Linux)에서 찍었고, macOS 러너에서 인자 없이 실행했을 때는 아래처럼 `Operation not permitted`가 나왔습니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/a3d8525c62cf4f7b2ea06dd02459b9ca97cee1af/out/gfx-term/miniRT/t-05-noarg.png" width="720" alt="macOS 인자 없음">


### 자주 나는 문제

| 증상 | 원인과 해결 |
|:--|:--|
| `fatal error: 'mlx.h' file not found` | MiniLibX가 설치되지 않았습니다. 준비물의 설치 명령을 먼저 실행합니다. |
| `variable 'frist' set but not used [-Werror,...]` (팀 저장소) | 최신 clang의 경고가 `-Werror`로 오류가 된 것입니다. `make CFLAGS='-Imlx -Wall -Wextra'`로 빌드합니다. |
| `EARTH` 구에서 `get_img_files` 오류 | 텍스처를 `./xpm_files/`에서 찾으므로 저장소 루트에서 실행합니다. |

### 실행 화면은 어떻게 찍었나

- 터미널 화면은 GitHub Actions macOS 러너에서 위 명령을 그대로 실행한 출력입니다.
- macOS 러너 화면은 1024×768이라 1200×900, 1920×1080 창이 잘립니다. 아래가 macOS 러너에 실제로 뜬 창입니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/82d2e8a3f588cbcdbcf167f13486e258346d6842/out/miniRT/mac/rt-scene.png" width="600" alt="macOS 러너 화면">

- 그래서 렌더링 결과 이미지는 GitHub Actions Ubuntu 러너의 가상 디스플레이(Xvfb)에서 찍었습니다. 저장소 코드는 그대로 두고, CI 안에서만 Linux용 MiniLibX([42Paris/minilibx-linux](https://github.com/42Paris/minilibx-linux))로 링크를 바꿔 빌드했습니다. 광선 계산 코드는 같아서 macOS에서도 같은 그림이 나옵니다.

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
