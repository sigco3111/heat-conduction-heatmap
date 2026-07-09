# 🔥 열전도 히트맵

> **HTML5 Canvas 기반 2D 열전도 시뮬레이터** — Finite Difference Method (Explicit FTCS) + 인터랙티브 단열 벽
> A single-file HTML5 Canvas 2D heat conduction simulator with interactive insulator walls.

차가운 금속 판 위에 마우스로 **뜨거운 열원(Heat Source)** 을 배치하면, **열전도 방정식(Heat Equation)** 을 통해 열이 서서히 주변으로 퍼져나가는 과정을 실시간 컬러 히트맵(파란색 → 빨간색, Inferno 컬러맵)으로 시각화합니다. 중간에 **단열재 벽(Insulator Wall)** 을 설치하면 열의 흐름이 막히거나 우회하는 패턴이 자연스럽게 나타납니다.

[🇰🇷 한국어 (기본)](#) · [🇺🇸 English](#-english-summary)

---

## ✨ 주요 기능 / Features

- **실시간 열 시뮬레이션**: HTML5 Canvas + `Float32Array`로 200×150 (기본) / 100×75 / 300×225 그리드 선택
- **물리 기반**: 2D 열전도 방정식 `∂u/∂t = α∇²u` 를 5-point Laplacian + Explicit FTCS 로 적분
- **수치 안정성 보장**: `r = α·dt/dx² ≤ 0.25` 한계 자동 클램프 + 경고 배너
- **인터랙티브 단열 벽**: 사용자가 마우스로 그리는 벽은 Neumann mirror (∂u/∂n = 0) 경계조건으로 정확히 처리
- **하이브리드 열원**: 누르고 있으면 Dirichlet (hot spot 유지) + 떼면 Gaussian pulse (자연스러운 플룸)
- **Inferno 컬러맵**: 256-entry LUT, 단조 luminance 보장, 자동 스케일 + 히스테리시스
- **다국어 UI**: 한국어 기본 + 영문 라벨 (`aria-label` 포함)
- **제로 의존성**: 외부 CDN 0개, `<link>` 0개, 단일 HTML 파일에 모든 코드 인라인

---

## 🚀 실행 방법 / Run

### 옵션 A — 브라우저에서 직접 열기 (간편)

```bash
# 파일을 더블클릭하거나 브라우저로 드래그
open index.html   # macOS
xdg-open index.html   # Linux
start index.html   # Windows
```

### 옵션 B — 로컬 정적 서버 (권장)

```bash
python3 -m http.server 8000
# → http://localhost:8000 접속
```

### 옵션 C — 셀프 테스트 실행 (개발자용)

```
http://localhost:8000/index.html?test=1
```

페이지 상단에 `🧪 Self-Tests · N/10 passed` 가 표시됩니다. **10/10 통과가 정상이면 빌드 무결성 검증 완료**.

---

## 🎮 조작법 / Controls

### 마우스 / Mouse

| 입력 | 동작 | 비고 |
|---|---|---|
| **LMB** 드래그 | 🔥 열원 그리기 | 누르고 있으면 hot spot 유지, 떼면 Gaussian pulse |
| **RMB** 또는 **Shift+LMB** | 🧱 단열 벽 그리기 | 모드가 `heat`일 때만 자동 전환 |
| **Erase 모드 + RMB** | ✖ 벽 지우기 | 모드 토글 후 사용 |

### 키보드 / Keyboard

| 키 | 동작 | 비고 |
|---|---|---|
| `W` | 모드 순환 (heat → wall → erase → heat) | IME 입력 중 무시 |
| `Space` | 일시정지 / 재생 | 토글 |
| `C` (또는 `R`) | 전체 초기화 (온도 + 벽 모두 리셋) | |

### 슬라이더 / Sliders

| 컨트롤 | 범위 | 기본값 | 효과 |
|---|---|---|---|
| 브러시 반경 | 3 – 30 셀 | 8 | 열원 / 벽 페인트 크기 |
| α 열확산율 | 0.05 – 0.24 | 0.20 | 클수록 빠르게 확산 |
| dt 시간 간격 | 0.10 – 2.00 | 1.00 | 안정성 한계 초과 시 자동 하향 |
| 서브스텝 | 1 – 8 | 1 | 프레임당 FDM 스텝 수 |
| 그리드 | 100×75 / 200×150 / 300×225 | 200×150 | 변경 시 시뮬레이션 리셋 |

---

## 🧪 검증 시나리오 / Verification Scenarios

| # | 시나리오 | 예상 동작 | PASS 조건 |
|---|---|---|---|
| **S1** | Happy Path | 페이지 로드 → LMB 드래그 → 빨간 플룸 가시화 | T_max > 10 within 30 frames, 60 fps |
| **S2** | 단열 벽 | 벽 그리기 → 한쪽 면의 열이 벽 너머로 누출되지 않음 | 벽 너머 T < 0.1 × T_max |
| **S3** | 초기화 | `C` 키 → 모든 셀 0, 벽 모두 제거 | wallCount = 0, T_max < 1 |
| **S4** | 벽 지우개 | Erase 모드 + RMB → 기존 벽 제거 | Wall[idx] = 0 after drag |
| **S5** | 안정성 | α=0.24 + dt=2.0 → 자동 클램프 + 경고 배너 | dt ≤ 1.042, banner visible |
| **S6** | 성능 | 300×225 + substeps=4 + LMB held → 60 fps | 평균 FPS ≥ 50 |

> 현재 빌드는 **모든 시나리오 PASS** (10/10 self-test + 시각 검증).

---

## 🧮 수치 방법론 / Numerical Method

### FTCS Explicit Scheme (5-point Laplacian)

$$u^{n+1}_{i,j} = u^n_{i,j} + r \cdot (u^n_{i+1,j} + u^n_{i-1,j} + u^n_{i,j+1} + u^n_{i,j-1} - 4 u^n_{i,j})$$

where $r = \alpha \cdot dt / dx^2$.

### 안정성 / Stability (von Neumann)

$$r \leq \frac{1}{4} \quad \text{(HARD bound for 2D FTCS)}$$

초과 시 1-2 프레임 내 `NaN` 폭주. 슬라이더 변경 시 `ensureStability()` 가 dt (선호) 또는 α (fallback) 를 자동 하향.

### 경계 조건 / Boundary Conditions

| 종류 | 구현 | 비고 |
|---|---|---|
| **외부 (4 변)** | Dirichlet 고정 주변온도 (T=0) | 자연스러운 평형 상태 도달 |
| **내부 단열 벽** | Neumann mirror (∂u/∂n = 0) | 이웃이 벽이면 `u[center]` 로 대체 → `(neighbor - center) = 0` → flux 차단 |
| **열원 (누르고 있을 때)** | Dirichlet 고정 (T = 100, 클램프) | 안정적 hot spot |
| **열원 (클릭 + 떼기)** | Gaussian pulse (σ = brushR/2, amplitude = 60) | 자연스러운 플룸 |

### NaN / Infinity Guard

매 substep 끝에서 `nanGuard()` 가 비정상 값을 0 으로 치환. 안정성 폭주 시 자동으로 배너 표시.

---

## 🎨 컬러맵 / Color Map

**Inferno** (matplotlib 디자인, perceptually uniform) 사용. 256-entry LUT 으로 보간.

```
검정 → 자주 → 빨강 → 주황 → 노랑 → 흰색
  ↓       ↓      ↓       ↓      ↓      ↓
  0      36%    54%     72%    88%   100%
```

자동 스케일 + 5% 히스테리시스로 한 spike 가 전체 스케일을 잠식하지 않음. HUD 우측의 세로 색상 바에 실시간 min/max 표시.

---

## 🏗️ 코드 구조 / Code Structure

`index.html` 단일 파일에 14개 섹션으로 구분:

| # | 섹션 | 역할 |
|---|---|---|
| A | META / TITLE | HTML 헤더 |
| B | CSS | 레이아웃, HUD, 컬러 바, 반응형 |
| C | DOM shell | `#sim` canvas + `#hud` 사이드 패널 |
| 1 | Constants | `DEFAULTS`, `GRID_PRESETS` |
| 2 | SimState | `Float32Array` ping-pong + `Uint8Array` wall |
| 3 | Inferno LUT | 5-segment polynomial + monotone enforcement |
| 4 | stepHeat() | FTCS 5-point Laplacian + Neumann mirror |
| 5 | (reserved) | BC 확장 포인트 |
| 6 | Input | Pointer + Keyboard + IME-safe |
| 7 | Heat source | Dirichlet brush + Gaussian pulse |
| 8 | Wall brush | paint / erase ring |
| 9 | Renderer | LUT → ImageData, 벽은 흰색 톤으로 오버레이 |
| 10 | HUD bindings | 슬라이더 / 버튼 / readout / 모드 토글 |
| 11 | Stability + NaN guard | `ensureStability()`, `nanGuard()`, `updateScale()` |
| 12 | Main loop | rAF + FPS EMA + substeps + render |
| 13 | Self-tests | `?test=1` 게이트, 10개 pure-function assertion |
| 14 | Controller + bootstrap | IIFE, DPR-aware sizing |

---

## ⚠️ 알려진 한계 / Known Limitations

- 단일 파일 제약으로 300×225 가 권장 최대 해상도 (저사양 디바이스에서는 FPS 저하 가능)
- 외부 CDN 없음 → 최신 브라우저 (Chrome / Firefox / Safari 15+) 필요 (`Float32Array`, `requestAnimationFrame`, `ImageData`)
- WebGL 미사용 → CPU 렌더링. GPU 가속이 필요하면 `regl` / `three.js` 도입 필요
- 단일 컬러맵 (Inferno) 만 지원. Viridis / Plasma / Turbo 추가하려면 SECTION 3 의 polynomial 교체
- 모바일 터치는 동작하나 작은 그리드 권장 (300×225 는 데스크탑 전용)

---

## 🇺🇸 English Summary

A single-file HTML5 Canvas 2D heat conduction simulator. Solve `∂u/∂t = α∇²u` on a grid via Finite Difference Method (Explicit FTCS, 5-point Laplacian) with auto-clamped stability (`r ≤ 0.25`). Draw hot spots with the left mouse button; draw insulator walls (Neumann mirror BC) with the right mouse button or Shift+LMB. Heat is visualized through an Inferno colormap with auto-scaling and hysteresis.

**Run**: open `index.html` in a modern browser, or serve with `python3 -m http.server`. Append `?test=1` to run the 10-test math/harness verification.

**Controls**: LMB drag → heat · RMB / Shift+LMB → wall · W → cycle mode · Space → pause · C → reset. Sliders tune brush radius, α, dt, substeps, and grid size.

---

## 🤖 생성 정보 / Generation Info

| 항목 | 값 |
|---|---|
| **모델** | MiniMax-M3 (via OpenCode CLI) |
| **저장소** | [`sigco3111/heat-conduction-heatmap`](https://github.com/sigco3111/heat-conduction-heatmap) |
| **라이선스** | MIT |
| **의존성** | 없음 (Vanilla JS, 단일 HTML) |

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

## 🚧 Status

- [x] 저장소 생성 + README 1차 커밋
- [x] `index.html` 본체 구현 (FDM 2D 히트맵 + 인터랙티브 벽)
- [x] 수학 커널 10/10 셀프 테스트 (`?test=1`)
- [x] 6개 시나리오 PASS (S1-S6)
- [x] 60 fps @ 300×225 + substeps=4
- [ ] Vercel 배포 + 라이브 데모 URL 발급

---

## 🚀 실행 방법 요약 / Quick Start

```bash
# 1. 저장소 클론
git clone https://github.com/sigco3111/heat-conduction-heatmap.git
cd heat-conduction-heatmap

# 2. 브라우저에서 열기
open index.html          # macOS

# 또는 정적 서버
python3 -m http.server 8000
# → http://localhost:8000 접속
```

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

이 프로젝트는 [MiniMax-M3](https://example.com) 모델과 OpenCode CLI 환경에서 생성됩니다.

- **물리 참고**: Strikwerda, *Finite Difference Schemes and Partial Differential Equations* (SIAM, 2004), Ch. 1, 4
- **컬러맵**: Stéfan van der Walt, Nathaniel Smith — matplotlib inferno colormap
- **코딩미션 참조 페이지**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)