# 🔥 열전도 히트맵

> HTML5 Canvas 기반 2D 열전도 시뮬레이터 (Finite Difference Method)
> 2D heat conduction heatmap simulator on HTML5 Canvas

차가운 금속 판 위에 마우스로 **뜨거운 열원(Heat Source)** 을 배치하면, **열전도 방정식(Heat Equation)** 을 통해 열이 서서히 주변으로 퍼져나가는 과정을 실시간 컬러 히트맵(파란색 → 빨간색)으로 시각화합니다. 중간에 **단열재 벽(Insulator Wall)** 을 설치하면 열의 흐름이 막히거나 우회하는 열역학 시뮬레이션이 됩니다.

[🇰🇷 한국어 (기본)](#) · [🇺🇸 English](./README.en.md)

---

## 🌡️ 라이브 데모

> 🚧 **배포 후 활성화 예정** — Vercel alias URL이 발급되면 이 줄이 라이브 데모로 교체됩니다.

---

## 🤖 생성 정보

이 프로젝트의 코드는 아래 모델과 프롬프트를 이용해 **자동으로 생성**됩니다.

| 항목 | 값 |
|---|---|
| **모델** | MiniMax-M3 |
| **실행 환경** | OpenCode CLI |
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

코딩미션 진행 단계 — 1차 작업은 저장소 bootstrap + OpenCode에게 작업 자리 인계까지.

- [x] 저장소 생성 + README 1차 커밋 (현재 단계)
- [ ] OpenCode가 `index.html` 본체 구현 (FDM 2D 히트맵 시뮬레이터)
- [ ] Vercel 배포 + 라이브 데모 URL 발급
- [ ] README 다층화 v1.0 (Live Demo URL + Design Choices + Config 표)

---

## 🚀 실행 방법 (예정)

```bash
# 옵션 A: 브라우저에서 직접 열기
open index.html

# 옵션 B: 로컬 정적 서버 (권장)
python3 -m http.server 8000
# → http://localhost:8000 접속

# 옵션 C: Vercel 라이브 데모 (배포 후 활성화)
# 위 "라이브 데모" 섹션의 URL을 브라우저에서 열기
```

> **참고**: 모든 의존관계가 `index.html` 하나에 인라인됩니다. CDN script 0개, `<link>` 0개.

---

## 🤖 생성 워크플로

이 저장소는 동일한 sigco3111 코딩미션 패턴으로 작업됩니다:

1. **1차 (현재)** — README + placeholder `index.html` + `.gitignore` 생성, OpenCode 인계
2. **OpenCode가 본체 구현** — `index.html`에 2D Heat Equation + FDM + 히트맵 컬로링 + 마우스 인터랙션 모두 인라인
3. **Vercel 배포 + README 다층화** — `offroad-suspension` / `optics-prism-lab` 등의 다층 README 형식으로 v1.0 완성

다른 미션 사례: [`optics-prism-lab`](https://github.com/sigco3111/optics-prism-lab) · [`offroad-suspension`](https://github.com/sigco3111/offroad-suspension) · [`neon-fluid`](https://github.com/sigco3111/neon-fluid)

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

이 프로젝트는 [MiniMax-M3](https://example.com) 모델과 OpenCode CLI 환경에서 생성됩니다. 프롬프트 엔지니어링과 디자인 결정은 저장소 소유자가 직접 수행합니다.

- **코딩미션 참조 페이지**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)
