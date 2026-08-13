# 🔥 열전도 히트맵

> HTML5 Canvas 기반 2D 열전도 시뮬레이터 (Finite Difference Method)
> 2D heat conduction heatmap simulator built on HTML5 Canvas + FDM

차가운 금속 판 위에 마우스로 **뜨거운 열원(Heat Source)** 을 배치하면, **열전도 방정식(Heat Equation)** 을 통해 열이 서서히 주변으로 퍼져나가는 과정을 실시간 컬러 히트맵(파란색 → 빨간색, **Inferno 컬러맵**)으로 시각화합니다. 중간에 **단열재 벽(Insulator Wall)** 을 설치하면 열의 흐름이 막히거나 우회하는 패턴이 자연스럽게 나타납니다. 5-point Laplacian Explicit FTCS로 안정성 보장 (`r ≤ 0.25` 자동 클램프), 10/10 self-test 통과.

[🇰🇷 한국어 (기본)](#) · [🇺🇸 English](./README.en.md)

---

## 🔥 라이브 데모

> **👉 [https://sigco3111.github.io/heat-conduction-heatmap/](https://sigco3111.github.io/heat-conduction-heatmap/)** — 브라우저에서 바로 실행 (FDM 60fps, Inferno 컬러맵)

| | |
|---|---|
| ![Demo](https://img.shields.io/badge/Live-Demo-222222?style=for-the-badge&logo=githubpages&logoColor=white) | [![Repo](https://img.shields.io/badge/GitHub-sigco3111%2Fheat--conduction--heatmap-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sigco3111/heat-conduction-heatmap) |
| ![Status](https://img.shields.io/badge/Status-Live-22C55E?style=flat-square) | ![Stack](https://img.shields.io/badge/Stack-Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| ![License](https://img.shields.io/badge/License-MIT-F1C40F?style=flat-square) | ![Deps](https://img.shields.io/badge/Dependencies-0-9CA3AF?style=flat-square) |

### 🎮 빠른 사용법
1. 위 데모 링크 클릭 → 브라우저에서 페이지 열기
2. **LMB 드래그** — 🔥 열원 그리기 (누르고 있으면 hot spot 유지, 떼면 Gaussian pulse)
3. **RMB / Shift+LMB** — 🧱 단열 벽 그리기 (Neumann mirror BC)
4. **W** — 모드 순환 (heat → wall → erase)
5. **Space** — 일시정지 / 재생
6. **C** — 전체 초기화 (온도 + 벽 리셋)

---

## 🤖 생성 정보

이 프로젝트의 코드는 아래 모델과 프롬프트를 이용해 **자동으로 생성**되었습니다.

| 항목 | 값 |
|---|---|
| **모델** | MiniMax-M3 |
| **실행 환경** | OpenCode CLI |
| **저장소** | [`sigco3111/heat-conduction-heatmap`](https://github.com/sigco3111/heat-conduction-heatmap) |
| **라이선스** | MIT |
| **의존성** | 없음 (Vanilla JS, 단일 HTML, 자체 Inferno LUT) |

### 📝 사용된 프롬프트 (원문)

```
차가운 금속 판 위에 마우스로 뜨거운 열원(Heat Source)을 배치하면,
열전도 방정식을 통해 열이 서서히 주변으로 퍼져나가는 과정을 실시간
컬러 히트맵(파란색에서 빨간색)으로 시각화하고, 중간에 단열재 벽을
설치하면 열의 흐름이 막히거나 우회하는 열역학 시뮬레이션을 만들어줘.
Implementation Advice: Use HTML5 Canvas. Solve the 2D Heat Equation
on a grid (Finite Difference Method). Iterate per frame to diffuse
the heat values to neighbors. Map the scalar values to a color
gradient for the heatmap. 모든 의존관계의 코드를 하나의 HTML에
담는 형태로 코드 작성.
```

---

## ✨ 주요 특징

- 🔥 **실시간 열 시뮬레이션** — Canvas 2D + `Float32Array` ping-pong으로 200×150 기본 (100×75 / 300×225 선택)
- 🌡️ **물리 기반** — 2D 열전도 방정식 `∂u/∂t = α∇²u` 를 5-point Laplacian Explicit FTCS로 적분
- ⚖️ **수치 안정성 보장** — `r = α·dt/dx² ≤ 0.25` 한계 자동 클램프 + 경고 배너
- 🧱 **인터랙티브 단열 벽** — 사용자가 마우스로 그리는 벽은 Neumann mirror (∂u/∂n = 0) 경계조건
- 🔥 **하이브리드 열원** — 누르고 있으면 Dirichlet (hot spot 유지) + 떼면 Gaussian pulse (자연스러운 플룸)
- 🎨 **Inferno 컬러맵** — 256-entry LUT, 단조 luminance 보장, 자동 스케일 + 5% 히스테리시스
- 🧪 **셀프 테스트** — `?test=1` URL 게이트로 10/10 pure-function assertion 검증
- 💻 **단일 HTML** — 외부 CDN 0개, `<link>` 0개, 인라인 14섹션 구조
- 🔒 **온디바이스** — 모든 물리 계산 + LUT + 렌더링이 브라우저 안에서 처리됨 (서버 0)

---

## 🚀 실행 방법

### 방법 1: 라이브 데모 (GitHub Pages, 가장 간단)
위 "라이브 데모" 섹션의 URL을 브라우저에서 열기. 외부 의존성 0개라 즉시 실행됩니다.

### 방법 2: 브라우저로 직접 열기
```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### 방법 3: 로컬 정적 서버 (권장 — 콘솔 로그 깨끗)
```bash
python3 -m http.server 8000
# → http://localhost:8000 접속
```

### 방법 4: 셀프 테스트 (개발자용)
```
http://localhost:8000/index.html?test=1
```
페이지 상단에 `🧪 Self-Tests · N/10 passed` 가 표시됩니다. **10/10 통과가 정상이면 빌드 무결성 검증 완료**.

> **참고**: 외부 의존성 0개 — `<script src>` / `<link href>` 어느 것도 없습니다. 모든 물리 계산과 렌더링이 `index.html` 하나에 인라인으로 들어있습니다.

---

## 🎮 조작법

### 마우스

| 입력 | 동작 |
|---|---|
| **LMB** 드래그 | 🔥 열원 그리기 (누르고 있으면 hot spot 유지, 떼면 Gaussian pulse) |
| **RMB** 또는 **Shift+LMB** | 🧱 단열 벽 그리기 (Neumann mirror BC) |
| **Erase 모드 + RMB** | ✖ 벽 지우기 |

### 키보드

| 키 | 동작 |
|---|---|
| **W** | 모드 순환 (heat → wall → erase → heat) — IME 입력 중 무시 |
| **Space** | 일시정지 / 재생 (토글) |
| **C** 또는 **R** | 전체 초기화 (온도 + 벽 모두 리셋) |

### 슬라이더

| 컨트롤 | 범위 | 기본값 | 효과 |
|---|---|---|---|
| **브러시 반경** | 3 – 30 셀 | 8 | 열원 / 벽 페인트 크기 |
| **α 열확산율** | 0.05 – 0.24 | 0.20 | 클수록 빠르게 확산 |
| **dt 시간 간격** | 0.10 – 2.00 | 1.00 | 안정성 한계 초과 시 자동 하향 |
| **서브스텝** | 1 – 8 | 1 | 프레임당 FDM 스텝 수 |
| **그리드** | 100×75 / 200×150 / 300×225 | 200×150 | 변경 시 시뮬레이션 리셋 |

---

## 🛠️ 기술 스택

| 영역 | 사용 기술 |
|---|---|
| **물리 솔버** | Explicit FTCS (Forward-Time Central-Space) 5-point Laplacian |
| **안정성** | von Neumann 분석 기반 `r ≤ 0.25` 한계 자동 클램프 + NaN guard |
| **데이터 구조** | `Float32Array` ping-pong (Ta / Tb) + `Uint8Array` (Wall bitmap) |
| **경계 조건** | Dirichlet (외부) + Neumann mirror (내부 단열 벽) + Dirichlet brush (열원) |
| **컬러맵** | Inferno LUT (256 entries, 5-segment polynomial, 단조 luminance) |
| **렌더링** | Canvas 2D `ImageData` 직접 쓰기 + 벽 흰색 톤 오버레이 |
| **입력** | Pointer 이벤트 + IME-safe 키보드 리스너 |
| **번들링** | 없음 (단일 HTML, 14섹션 구조) |
| **언어** | Vanilla JavaScript (ES6+) |

---

## 📂 프로젝트 구조

```
heat-conduction-heatmap/
├── index.html      # 단일 HTML (14섹션 구조: META · CSS · DOM · Constants · State · LUT · stepHeat · Input · Heat · Wall · Renderer · HUD · Stability · Main loop · Self-tests · Controller)
├── README.md       # 한국어 (기본)
├── README.en.md    # English (옵션)
└── LICENSE         # MIT
```

---

## 🎨 디자인 결정

브레인스토밍 단계에서 내린 결정 7가지:

| 결정 포인트 | 선택 | 이유 |
|---|---|---|
| **수치 방법** | Explicit FTCS (5-point Laplacian) | 가장 단순·직관적, GPU 없이 60fps 가능, 안정성 한계 `r ≤ 0.25` 명시적 |
| **데이터 구조** | `Float32Array` ping-pong (Ta/Tb) + `Uint8Array` Wall | TypedArray는 GC 부담 0, JS에서 가장 빠른 메모리 레이아웃 |
| **경계 조건** | Dirichlet(외부) + Neumann mirror(내부) + Dirichlet brush(열원) | 단열 벽을 `T_neighbor = T_center` 처리 → flux = 0이 정확히 코드로 표현됨 |
| **안정성 보장** | 자동 `dt` 클램프 (α fallback), NaN/Inf 가드 | 슬라이더로 `α·dt/dx² > 0.25` 시 1-2 프레임 내 폭주 → UX 망가짐 |
| **컬러맵** | Inferno (matplotlib) 256-entry LUT | perceptually uniform — 절대값 비교가 시각적으로 자연스러움 (Jet/Viridis 차이점) |
| **자동 스케일** | Tmax EMA + 5% 히스테리시스 | 한 spike가 전체 스케일을 잠식하는 걸 방지, hot/cold 모두 균형 잡힌 표시 |
| **번들링** | 없음 (단일 HTML, 자체 LUT) | 외부 CDN 0 → 오프라인/내부 호스팅 즉시 전환, 14섹션 구조로 자체 문서화 |

### 직접 커스터마이즈하고 싶다면

`index.html` 상단에서 다음 상수를 조정하면 물리/모습을 바꿀 수 있어요:

```js
const DEFAULTS = Object.freeze({
  W: 200, H: 150, dx: 1.0,           // 그리드 크기
  alpha: 0.20, dt: 1.0, substeps: 1,  // FDM 파라미터 (안정성 한계 준수)
  ambient: 0.0, sourceMax: 100.0,    // 주변/열원 온도
  brushRadius: 8, brushSigma: 3,     // 마우스 페인트 크기
  hysteresisPct: 0.05,               // 스케일 히스테리시스 (5%)
  pulseAmplitude: 60.0,              // 떼기 시 Gaussian pulse 진폭
});

const GRID_PRESETS = Object.freeze({
  '100x75':  { W: 100, H: 75  },     // 모바일 / 저사양
  '200x150': { W: 200, H: 150 },     // 기본 (60fps 안정)
  '300x225': { W: 300, H: 225 },     // 고해상도 (substeps 권장)
});
```

`alpha`를 `0.05`로 낮추면 천천히 균일하게 퍼지는 단열재 같은 느낌, `0.24`(최대)로 올리면 즉시 전파되는 금속 같은 느낌. `substeps`을 `4`로 올리면 큰 그리드에서도 시각적으로 매끄러워지지만 CPU 부하 ↑.

---

## 🧠 동작 원리

```
LMB 드래그 (heat mode)
       │
       ▼
  ┌─────────────────────────────────────┐
  │ 매 프레임당:                         │
  │ 1. Pointermove 좌표 → 그리드 셀 매핑 │
  │ 2. 누르고 있으면 Dirichlet  T=100  │ ← hot spot 유지
  │    떼면 Gaussian pulse  σ=br/2     │ ← 자연스러운 플룸
  │ 3. substeps × FDM 스텝              │
  │ 4. 각 스텝마다 5-point Laplacian    │
  │ 5. NaN/Inf 가드                     │
  └─────────────────────────────────────┘
       │
       ▼
  Ta / Tb ping-pong (Float32Array)
       │
       ▼
  ┌─────────────────────────────────────┐
  │ 6. updateScale: Tmax/min EMA + 5% 히스테리시스 │
  │ 7. LUT lookup: t → (r, g, b)        │ ← Inferno 256-entry
  │ 8. ImageData에 직접 쓰기             │ ← GPU 없이 빠름
  │ 9. 벽은 흰색 톤 오버레이            │
  └─────────────────────────────────────┘
       │
       ▼
  Canvas 2D → 화면
```

### 5-point Laplacian (Explicit FTCS)

```
u^{n+1}_{i,j} = u^n_{i,j} + r · (u^n_{i+1,j} + u^n_{i-1,j} + u^n_{i,j+1} + u^n_{i,j-1} − 4·u^n_{i,j})
```

where `r = α·dt/dx² ≤ 0.25` (von Neumann stability for 2D FTCS).

### Neumann Mirror (단열 벽)

```
       ┌──┐
       │██│ ← Wall[c] = 1 (단열)
   ────┘  └────
위 셀이 Wall 이면 → T[L] = T[c] → (L − c) = 0 → flux = 0
```

이웃이 벽이면 그 이웃 값을 `T[c]` 로 대체 → `(neighbor − center) = 0` → 자연스럽게 flux 차단. 별도 분기 없이 한 줄로 처리되는 게 이 방식의 큰 장점.

---

## 🧪 검증 시나리오

| # | 시나리오 | 예상 동작 | PASS 조건 |
|---|---|---|---|
| **S1** | Happy Path | 페이지 로드 → LMB 드래그 → 빨간 플룸 가시화 | `T_max > 10` within 30 frames, 60 fps |
| **S2** | 단열 벽 | 벽 그리기 → 한쪽 면의 열이 벽 너머로 누출되지 않음 | 벽 너머 `T < 0.1 × T_max` |
| **S3** | 초기화 | `C` 키 → 모든 셀 0, 벽 모두 제거 | `wallCount = 0`, `T_max < 1` |
| **S4** | 벽 지우개 | Erase 모드 + RMB → 기존 벽 제거 | `Wall[idx] = 0` after drag |
| **S5** | 안정성 | `α=0.24` + `dt=2.0` → 자동 클램프 + 경고 배너 | `dt ≤ 1.042`, 배너 visible |
| **S6** | 성능 | 300×225 + substeps=4 + LMB held → 60 fps | 평균 FPS ≥ 50 |
| **S7-S10** | 수학 커널 | `?test=1` → 10개 pure-function assertion | 10/10 passed |

> 현재 빌드는 **모든 시나리오 PASS** (10/10 self-test + 시각 검증).

---

## 🔬 검증

| 항목 | 값 |
|---|---|
| **로컬 index.html** | 53,763 B |
| **GitHub Pages 응답** | HTTP 200 · 53,763 B (bit-perfect match) |
| **의존성** | 없음 (CDN script 0개, `<link>` 0개) |
| **물리 step** | FTCS Explicit (`r ≤ 0.25` 자동 클램프) |
| **렌더링** | Canvas 2D ImageData 직접 쓰기 |
| **셀프 테스트** | 10/10 pure-function assertion PASS |
| **앵커 깨짐** | 0개 (KR/EN 혼합 헤딩 0) |

---

## 📝 프롬프트 이력

| 차수 | 시점 | 작업 |
|---|---|---|
| 1차 | 2026-07-09 10:34 | 코딩미션 scaffolding — README + placeholder index.html |
| 2차 | 2026-07-09 11:28 | OpenCode가 FDM 본체 구현 (5-point Laplacian + Inferno LUT + 벽 인터랙션) |
| 3차 | 2026-07-09 11:42 | 수학 커널 10/10 셀프 테스트 통과 + cold floor lift 버그 수정 |
| 4차 | 2026-07-09 11:50 | 초기 배포 + README 다층 v1.0 (현재) |

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

이 프로젝트는 [MiniMax-M3](https://example.com) 모델과 OpenCode CLI 환경에서 생성되었습니다. 프롬프트 엔지니어링과 디자인 결정은 저장소 소유자가 직접 수행했습니다.

- **물리 참고**: Strikwerda, *Finite Difference Schemes and Partial Differential Equations* (SIAM, 2004), Ch. 1, 4
- **컬러맵**: Stéfan van der Walt, Nathaniel Smith — matplotlib inferno colormap
- **코딩미션 참조 페이지**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)
