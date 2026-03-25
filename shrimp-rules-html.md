# Development Guidelines

## Project Overview

- **목적**: `docs/expert/` Markdown(12개)를 전문가 대상 HTML 기술 문서 사이트로 변환
- **출력 위치**: `/workspace/lab/ax_presentation/docs/expert_html/`
- **로드맵**: `/workspace/lab/ax_presentation/docs/roadmap/html_making_roadmap.md` (H00~H12)
- **기술 스택**: CDN 전용 — KaTeX(수식), Mermaid.js(다이어그램), Chart.js(차트)
- **응답 언어**: 반드시 한국어

---

## Role Separation (역할 분리 — 필수 준수)

> **이 섹션은 모든 AI Agent가 작업 시작 전 반드시 숙지해야 한다.**

### 역할 정의

| 역할 | 담당 | 수행 작업 |
|------|------|---------|
| **Shrimp Task Manager** | 태스크 관리 전담 | H00~H12 태스크 생성, 상태 업데이트(`pending`→`in_progress`→`completed`), 완료 확인, 의존성 관리 |
| **agent-md-to-html-transformer** | HTML 생성 전담 | 소스 Markdown 읽기, HTML 파일 작성, 시각화(KaTeX/Mermaid/Chart.js) 구현 |

### 역할 분리 규칙

- **Shrimp Task Manager는 HTML 파일을 직접 생성하지 않는다.**
- **agent-md-to-html-transformer는 Shrimp Task Manager 태스크 할당을 통해서만 작업을 시작한다.**
- 각 HTML 태스크(H00~H12)는 Shrimp Task Manager에서 `in_progress` 상태로 전환된 후 agent-md-to-html-transformer가 작업을 수행한다.
- 작업 완료 후 agent-md-to-html-transformer는 결과를 Shrimp Task Manager에 보고하고, Shrimp Task Manager가 `completed` 상태로 변경한다.

### 워크플로우

```
Shrimp Task Manager               agent-md-to-html-transformer
        |                                      |
  태스크 등록 (H00~H12)                         |
        |                                      |
  H00 → in_progress ─────────────────────────> HTML 작성 시작
        |                                      |
        |                            style.css 생성 완료
        |                                      |
  H00 → completed <──────────────────────────  완료 보고
        |
  H01 → in_progress ─────────────────────────> index.html 작성 시작
        ... (H12까지 반복)
```

---

## Directory Structure

```
/workspace/lab/ax_presentation/
├── docs/
│   ├── expert/                    # [읽기 전용] 소스 Markdown 파일
│   │   ├── ax_meta_overview.md
│   │   ├── ax_solution_detail.md
│   │   └── model_descriptions/
│   │       ├── README.md
│   │       ├── model_index.md
│   │       ├── model1-상권입지경쟁력분석.md
│   │       ├── model2-수요예측.md
│   │       ├── model3-고객특성분석.md
│   │       ├── model4-배달최적화.md
│   │       ├── model5-메뉴트렌드.md
│   │       ├── model6-생존예측.md
│   │       ├── model7-재무진단.md
│   │       ├── model8-경영상태진단.md
│   │       └── model9-경영전략추천.md
│   └── expert_html/               # [출력] HTML 생성 위치
│       ├── index.html
│       ├── ax-solution-detail.html
│       ├── assets/
│       │   └── style.css          # H00에서 먼저 생성
│       └── model_descriptions/
│           ├── index.html
│           ├── model1.html ~ model9.html
```

---

## Task Execution Order

**반드시 아래 순서로 실행. H00 완료 전 H01~H12 실행 금지.**

```
H00 (style.css) → H01 (index.html) → H02 (ax-solution-detail.html)
→ H03 (model_descriptions/index.html) → H04~H12 (model1~9.html)
```

### 소스-출력 파일 매핑 (13개 태스크)

| 태스크 | 출력 파일 | 소스 파일 | 주요 시각화 |
|--------|---------|---------|-----------|
| H00 | `assets/style.css` | 공통 설계 | CSS 변수, 레이아웃 |
| H01 | `index.html` | `ax_meta_overview.md` | 도넛 차트, Mermaid 구조도 |
| H02 | `ax-solution-detail.html` | `ax_solution_detail.md` | Mermaid 흐름도, CSS 타임라인 |
| H03 | `model_descriptions/index.html` | `README.md` + `model_index.md` | Chart.js 막대 차트, Mermaid 관계도 |
| H04 | `model_descriptions/model1.html` | `model1-상권입지경쟁력분석.md` | Mermaid 파이프라인, KaTeX MAPE |
| H05 | `model_descriptions/model2.html` | `model2-수요예측.md` | KaTeX ARIMA, Chart.js 꺾은선 |
| H06 | `model_descriptions/model3.html` | `model3-고객특성분석.md` | Mermaid 파이프라인, Chart.js |
| H07 | `model_descriptions/model4.html` | `model4-배달최적화.md` | Mermaid 파이프라인, CSS 격자 |
| H08 | `model_descriptions/model5.html` | `model5-메뉴트렌드.md` | KaTeX 상관계수, Chart.js 꺾은선 |
| H09 | `model_descriptions/model6.html` | `model6-생존예측.md` | KaTeX S(t), Chart.js 생존곡선 |
| H10 | `model_descriptions/model7.html` | `model7-재무진단.md` | KaTeX Accuracy, HTML RDF 테이블 |
| H11 | `model_descriptions/model8.html` | `model8-경영상태진단.md` | KaTeX Z-score, CSS 스코어카드 |
| H12 | `model_descriptions/model9.html` | `model9-경영전략추천.md` | Mermaid RAG, Mermaid 4대전략 |

---

## HTML 파일 작성 규칙

### 필수 HTML 골격

모든 HTML 파일은 반드시 아래 구조로 시작:

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[페이지 제목] | 공공AX 프로젝트</title>
  <!-- style.css: 루트 페이지는 assets/style.css, model_descriptions/ 내부는 ../assets/style.css -->
  <link rel="stylesheet" href="assets/style.css">
  <!-- KaTeX CDN -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
  <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>
  <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js"
    onload="renderMathInElement(document.body, {delimiters: [{left:'$$',right:'$$',display:true},{left:'$',right:'$',display:false}]})"></script>
  <!-- Mermaid.js CDN -->
  <script src="https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js"></script>
  <script>mermaid.initialize({startOnLoad:true, theme:'default'});</script>
  <!-- Chart.js CDN -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4/dist/chart.umd.min.js"></script>
</head>
<body>
  <nav class="breadcrumb">...</nav>
  <main>...</main>
</body>
</html>
```

### CSS 경로 규칙

- `docs/expert_html/` 루트 파일(index.html, ax-solution-detail.html): `assets/style.css`
- `docs/expert_html/model_descriptions/` 내부 파일: `../assets/style.css`

### breadcrumb 네비게이션 패턴

| 페이지 | breadcrumb HTML |
|--------|----------------|
| `index.html` | `홈` (현재) |
| `ax-solution-detail.html` | `<a href="index.html">홈</a> > 솔루션 상세` |
| `model_descriptions/index.html` | `<a href="../index.html">홈</a> > 모델 목록` |
| `model_descriptions/modelN.html` | `<a href="../index.html">홈</a> > <a href="index.html">모델 목록</a> > 모델N` |

---

## CSS 설계 규칙 (H00 — style.css)

### CSS 변수 (반드시 포함)

```css
:root {
  /* 창업 단계 (모델1~5) */
  --color-startup: #2d8c4e;
  --color-startup-light: #e8f5e9;
  --color-startup-border: #a5d6a7;

  /* 운영 단계 (모델6~8) */
  --color-operation: #1565c0;
  --color-operation-light: #e3f2fd;
  --color-operation-border: #90caf9;

  /* 전략 단계 (모델9) */
  --color-strategy: #6a1b9a;
  --color-strategy-light: #f3e5f5;
  --color-strategy-border: #ce93d8;
}
```

### 필수 CSS 클래스

| 클래스 | 용도 |
|--------|------|
| `.breadcrumb` | 상단 네비게이션 경로 |
| `.model-card` | 모델 요약 카드 |
| `.diagram-container` | Mermaid 다이어그램 래퍼 |
| `.math-block` | KaTeX 수식 블록 |
| `.chart-container` | Chart.js 캔버스 래퍼 |
| `.info-box` | 알림/설명 박스 |
| `.model-card.startup` | 창업 모델 카드 (녹색) |
| `.model-card.operation` | 운영 모델 카드 (파란색) |
| `.model-card.strategy` | 전략 모델 카드 (보라색) |

---

## 시각화 구현 규칙

### Mermaid.js 다이어그램 작성 패턴

> ⚠️ **MANDATORY RULE — 모든 Mermaid 다이어그램에 줌 컨트롤 필수**
>
> HTML 파일 내 Mermaid 다이어그램이 **1개라도 존재하면**, 해당 다이어그램은 **반드시** 아래의 줌 컨트롤 구조로 감싸야 한다.
> 줌 컨트롤 없는 `<div class="diagram-container"><div class="mermaid">` 단독 사용은 **금지**한다.
>
> **규칙 위반 예시 (❌ 절대 금지)**:
> ```html
> <!-- ❌ 줌 컨트롤 없는 단독 Mermaid — 사용 금지 -->
> <div class="diagram-container">
>   <div class="mermaid">flowchart LR ...</div>
> </div>
> ```

#### 필수 구조 (✅ 올바른 패턴)

모든 Mermaid 다이어그램은 **반드시** 아래 3단계 구조를 따른다:

**① 줌 툴바** — `.diagram-toolbar` (다이어그램 바로 위에 배치)

```html
<div class="diagram-toolbar">
  <span class="diagram-zoom-label">크기 조절:</span>
  <button class="diagram-zoom-btn" onclick="adjustDiagramZoom('{name}', -0.25)" title="축소 (−25%)">−</button>
  <button class="diagram-zoom-reset" onclick="resetDiagramZoom('{name}')" title="기본값으로">초기화</button>
  <button class="diagram-zoom-btn" onclick="adjustDiagramZoom('{name}', 0.25)" title="확대 (+25%)">+</button>
  <span id="{name}-zoom-pct">150%</span>
</div>
```

**② 다이어그램 컨테이너** — `id` 필수

```html
<div class="diagram-container" id="diagram-{name}-container">
  <div class="diagram-inner" id="diagram-{name}-inner">
    <div class="mermaid">
      flowchart LR
        A[입력] --> B[처리] --> C[출력]
    </div>
  </div>
</div>
```

**③ 공통 줌 JS** — HTML 파일 `</body>` 직전에 1회만 포함

```html
<script>
/* ── 공통 다이어그램 줌 시스템 ── */
var diagramZooms = {};
var DIAGRAM_ZOOM_DEFAULT = 1.5;
var DIAGRAM_ZOOM_MIN = 0.30;
var DIAGRAM_ZOOM_MAX = 4.0;

function applyDiagramZoom(name) {
  var inner     = document.getElementById('diagram-' + name + '-inner');
  var container = document.getElementById('diagram-' + name + '-container');
  var pctEl     = document.getElementById(name + '-zoom-pct');
  if (!inner) return;
  var zoom = (diagramZooms[name] !== undefined) ? diagramZooms[name] : DIAGRAM_ZOOM_DEFAULT;
  inner.style.transform = 'scale(' + zoom + ')';
  inner.style.transformOrigin = 'top center';
  var origH = inner.scrollHeight;
  if (origH > 0) {
    container.style.minHeight = Math.round(origH * zoom + 48) + 'px';
  }
  if (pctEl) pctEl.textContent = Math.round(zoom * 100) + '%';
}

function adjustDiagramZoom(name, delta) {
  var current = (diagramZooms[name] !== undefined) ? diagramZooms[name] : DIAGRAM_ZOOM_DEFAULT;
  diagramZooms[name] = parseFloat(
    Math.max(DIAGRAM_ZOOM_MIN, Math.min(DIAGRAM_ZOOM_MAX, current + delta)).toFixed(2)
  );
  applyDiagramZoom(name);
}

function resetDiagramZoom(name) {
  diagramZooms[name] = DIAGRAM_ZOOM_DEFAULT;
  applyDiagramZoom(name);
}

/* Mermaid 렌더링 완료 후 초기 줌 적용 — names 배열에 페이지 내 모든 다이어그램 name 나열 */
document.addEventListener('DOMContentLoaded', function() {
  var names = [/* 예: 'flowchart1', 'pipeline', 'linkage' */];
  function initZoom(name) {
    function tryApply(attempts) {
      var inner = document.getElementById('diagram-' + name + '-inner');
      var svg   = inner && inner.querySelector('svg');
      if (svg) {
        applyDiagramZoom(name);
      } else if (attempts > 0) {
        setTimeout(function() { tryApply(attempts - 1); }, 200);
      }
    }
    setTimeout(function() { tryApply(10); }, 300);
  }
  names.forEach(initZoom);
});
</script>
```

#### {name} 작성 규칙

| 규칙 | 설명 |
|------|------|
| 소문자 + 숫자 + 하이픈만 허용 | `m1pipe`, `linkage`, `flow-main` |
| 페이지 내 고유해야 함 | 같은 HTML 내 동일 name 중복 불가 |
| 짧고 의미 있게 | `m1pipe`(모델1 파이프라인), `linkage`(연계도), `rag`(RAG 구조) 등 |

### Chart.js 차트 작성 패턴

```html
<div class="chart-container" style="max-width:600px;">
  <canvas id="chartId"></canvas>
</div>
<script>
  new Chart(document.getElementById('chartId'), {
    type: 'bar', // 또는 'doughnut', 'line'
    data: { labels: [...], datasets: [{...}] },
    options: { responsive: true, plugins: { legend: { position: 'top' } } }
  });
</script>
```

### KaTeX 수식 작성 패턴

```html
<!-- 블록 수식 -->
<div class="math-block">
  $$수식$$
</div>

<!-- 인라인 수식 -->
<p>오차율 $MAPE$는 다음과 같이 정의된다</p>
```

### 태스크별 핵심 수식 (LaTeX)

| 태스크 | 수식 ID | LaTeX |
|--------|---------|-------|
| H04 | MAPE | `MAPE = \frac{1}{n} \sum_{i=1}^{n} \left\| \frac{y_i - \hat{y}_i}{y_i} \right\| \times 100` |
| H05 | ARIMA | `\phi(B)(1-B)^d X_t = \theta(B)\varepsilon_t` |
| H08 | Pearson r | `r = \frac{\sum(x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum(x_i-\bar{x})^2}\cdot\sqrt{\sum(y_i-\bar{y})^2}}` |
| H09 | 생존함수 | `S(t) = \exp\!\left(-\int_0^t h(u)\,du\right)` |
| H09 | Recall | `\text{Recall} = \frac{TP}{TP + FN}` |
| H10 | Accuracy | `\text{Accuracy} = \frac{TP+TN}{TP+TN+FP+FN}` |
| H11 | Z-score | `z = \frac{x - \mu}{\sigma}` |

---

## 모델별 색상 카테고리

| 모델 | 카테고리 | CSS 클래스 | 색상 |
|------|---------|-----------|------|
| 모델1~5 | 창업 | `.startup` | `--color-startup` (#2d8c4e) |
| 모델6~8 | 운영 | `.operation` | `--color-operation` (#1565c0) |
| 모델9 | 전략 | `.strategy` | `--color-strategy` (#6a1b9a) |

---

## 모델 상세 페이지 공통 구성 (H04~H12)

모든 모델 상세 페이지는 반드시 아래 섹션 순서를 준수:

1. **헤더**: 모델명, 담당 기관, 카테고리 뱃지
2. **모델 개요**: 해결하는 문제, 핵심 기능 요약
3. **핵심 기술 알고리즘**: 직관적 설명 박스 포함
4. **기술 파이프라인 다이어그램**: Mermaid.js flowchart
5. **핵심 수식**: KaTeX 렌더링
6. **입력/출력 데이터 명세**: HTML table
7. **성능 지표 해설**: 지표 정의 + 수식
8. **1차/2차년도 목표 비교**: Chart.js 막대 차트 또는 테이블
9. **모델 간 연계**: 연관 모델 링크 포함 설명

---

## 소스 파일 읽기 규칙

- 소스 파일 경로: `/workspace/lab/ax_presentation/docs/expert/`
- Read 도구 사용 (cat, sed 아님)
- `model_descriptions/index.html` 생성 시 README.md와 model_index.md 모두 읽기
- 소스 Markdown 내용을 요약/생략하지 말고 HTML로 충실히 변환

---

## 로드맵 업데이트 규칙

태스크(HNN) 완료 후 반드시 수행:

1. `/workspace/lab/ax_presentation/docs/roadmap/html_making_roadmap.md` 열기
2. 해당 태스크의 완료 기준 체크리스트 `- [ ]` → `- [x]` 변경
3. 태스크 목록 테이블의 상태 `⬜` → `✅` 변경
4. "전체 진행 현황" 카운터 업데이트 (`0 / 13 완료` → `N / 13 완료`)

---

## 정적 파일 요건

- 모든 HTML은 **정적 파일**로 동작 (서버 불필요)
- 로컬 파일 시스템에서 `file:///` 프로토콜로 브라우저 직접 열기 가능해야 함
- 외부 CDN만 사용 (네트워크 연결 필요)
- JavaScript 빌드 도구(webpack, vite 등) 사용 금지
- npm/pip 패키지 설치 금지

---

## 비중 개념 구분 (필수 준수)

> **이 섹션은 두 가지 "비중" 개념이 혼재되는 것을 방지하기 위한 핵심 규칙이다.**

### 두 가지 비중 개념

| 개념 | 값 | 내용 | 허용 위치 |
|------|-----|------|---------|
| **평가비중** | 20:10:10:5:5:10:20:5:5 | 사업 평가자가 개발 항목별로 채점하는 비중 (공공 사업 평가 기준) | `/docs/ax/` 파일에만 fact로 존재 |
| **핵심모델 중요도 가중치** | 30:40:30 | 핵심 3개 모델(모델1·모델7·모델9)의 상대적 중요도 | `docs/expert/`, `docs/expert_marp/`, `docs/expert_html/` |

### 핵심 3개 모델 중요도 가중치 상세

| 모델 | 역할 | 중요도 가중치 |
|------|------|------------|
| **모델1** 상권 입지 분석 (어니스트에이아이) | 창업 대표 — 입지 실패 → 조기 폐업 방지 | **30%** |
| **모델7** 재무 진단 (핀다) | 운영 대표 — 핵심 3개 모델 중 최고, 모델8 선행 조건 | **40%** |
| **모델9** 경영 전략 추천 (핀다) | 전략 대표 — 모델1~8 전체 통합 허브 | **30%** |

### 적용 규칙

- `docs/expert_html/index.html`의 도넛 차트는 **핵심모델 중요도 가중치 (30:40:30)** 를 시각화한다
- 평가비중(20:10:10:5:5:10:20:5:5)은 `docs/expert/`, `docs/expert_html/`, `docs/expert_marp/` 어디에도 표시하지 않는다
- "평가비중", "평가 점수 비중" 등의 용어는 expert 계열 파일에서 **완전 금지**

---

## Prohibited Actions

- `docs/expert_html/` 외부 위치에 HTML/CSS 파일 생성
- `model_descriptions/` 내에 추가 하위 폴더 생성
- 소스 Markdown 파일(`docs/expert/`) 수정
- CDN 대신 npm 패키지 또는 로컬 라이브러리 사용
- H00(style.css) 완료 전 HTML 파일 생성 시작
- 원본 소스 내용 요약, 생략, 편집
- Chart.js canvas ID 중복 사용 (각 페이지 내 unique ID 유지)
- `docs/` 루트 또는 프로젝트 루트에 파일 생성
- **줌 컨트롤 없이 Mermaid 다이어그램 단독 사용** — `<div class="diagram-container"><div class="mermaid">` 패턴을 줌 툴바 없이 쓰는 것은 엄격히 금지
- **다이어그램 name 중복** — 동일 HTML 파일 내 `diagram-{name}-inner` ID 중복 불가
- **평가비중(20:10:10:5:5:10:20:5:5) 사용** — `docs/expert/`, `docs/expert_html/`, `docs/expert_marp/` 계열 파일에 평가비중 값 또는 용어("평가비중", "평가 점수 비중" 등) 사용 금지; 이 값은 `docs/ax/` 파일에만 존재
- **핵심모델 중요도 가중치 혼동** — expert 계열 파일에서 도넛 차트·가중치 표현 시 반드시 핵심모델 중요도 가중치(모델1:30%, 모델7:40%, 모델9:30%)만 사용

---

## Completion Checklist (파일별)

각 HTML 파일 작성 후 반드시 확인:

1. `<!DOCTYPE html lang="ko">` 로 시작하는가
2. KaTeX, Mermaid.js, Chart.js CDN 스크립트 3개 포함되었는가
3. `style.css` 링크 경로가 올바른가 (루트/서브 디렉토리 구분)
4. breadcrumb 네비게이션이 올바른 링크를 가리키는가
5. **Mermaid 다이어그램이 반드시 `.diagram-toolbar` + `.diagram-container > .diagram-inner > .mermaid` 3단계 구조인가** (줌 컨트롤 누락 금지)
6. **모든 Mermaid 다이어그램의 `diagram-{name}-inner` / `diagram-{name}-container` ID가 페이지 내 고유한가**
7. **공통 줌 JS (`adjustDiagramZoom` / `resetDiagramZoom` / `applyDiagramZoom`)가 `</body>` 직전에 1회 포함되었는가**
8. **DOMContentLoaded 내 `names` 배열에 페이지 내 모든 다이어그램 name이 등록되었는가**
9. Chart.js 캔버스 ID가 페이지 내 고유한가
10. KaTeX 수식이 `$$...$$` 또는 `$...$` 형식으로 작성되었는가
11. 로드맵 html_making_roadmap.md 체크리스트가 업데이트되었는가
