# HTML 변환 로드맵: docs/expert → docs/expert_html

> **작성일**: 2026-03-23
> **목적**: `docs/expert/` Markdown 문서(12개)를 전문가 대상 HTML 기술 문서 사이트로 변환
> **총 태스크**: H00~H12 (13개)

---

## 원본 파일 구조

```
docs/expert/
├── ax_meta_overview.md         # 프로젝트 한 줄 요약, 전체 구조, 9개 모델 표
├── ax_solution_detail.md       # 9개 모델 상세 (각 모델별 기술 흐름, 연계 구조)
└── model_descriptions/
    ├── README.md               # 9개 모델 구성 개요 (ASCII 다이어그램)
    ├── model_index.md          # 기술 설명 요약 + 성과 지표 + 모델 관계도
    ├── model1-상권입지경쟁력분석.md
    ├── model2-수요예측.md
    ├── model3-고객특성분석.md
    ├── model4-배달최적화.md
    ├── model5-메뉴트렌드.md
    ├── model6-생존예측.md
    ├── model7-재무진단.md
    ├── model8-경영상태진단.md
    └── model9-경영전략추천.md
```

---

## HTML 출력 파일 구조

```
docs/expert_html/
├── index.html                        ← ax_meta_overview.md
├── ax-solution-detail.html           ← ax_solution_detail.md
├── assets/
│   ├── style.css                     ← 공통 스타일시트
│   └── (필요 시 커스텀 JS)
└── model_descriptions/
    ├── index.html                    ← README.md + model_index.md 통합
    ├── model1.html                   ← model1-상권입지경쟁력분석.md
    ├── model2.html                   ← model2-수요예측.md
    ├── model3.html                   ← model3-고객특성분석.md
    ├── model4.html                   ← model4-배달최적화.md
    ├── model5.html                   ← model5-메뉴트렌드.md
    ├── model6.html                   ← model6-생존예측.md
    ├── model7.html                   ← model7-재무진단.md
    ├── model8.html                   ← model8-경영상태진단.md
    └── model9.html                   ← model9-경영전략추천.md
```

---

## 공통 기술 스택

| 라이브러리 | 용도 | CDN 사용 여부 |
|-----------|------|-------------|
| **KaTeX** | 수학 수식 렌더링 | CDN |
| **Mermaid.js** | 플로우차트·시퀀스 다이어그램 | CDN |
| **Chart.js** | 막대 차트·도넛 차트·꺾은선 차트 | CDN |

### 색상 체계

| 카테고리 | 색상 | 해당 모델 |
|---------|------|---------|
| 창업 | 녹색 계열 (`#2d8c4e`, `#e8f5e9`) | 모델1, 모델2, 모델3, 모델4, 모델5 |
| 운영 | 파란색 계열 (`#1565c0`, `#e3f2fd`) | 모델6, 모델7, 모델8 |
| 전략 | 보라색 계열 (`#6a1b9a`, `#f3e5f5`) | 모델9 |

---

## 태스크 목록

| 태스크 ID | 출력 파일 | 소스 파일 | 단계 | 상태 |
|----------|---------|---------|------|------|
| H00 | `assets/style.css` | 공통 설계 | Phase 0 | ✅ |
| H01 | `index.html` | `ax_meta_overview.md` | Phase 1 | ✅ |
| H02 | `ax-solution-detail.html` | `ax_solution_detail.md` | Phase 1 | ✅ |
| H03 | `model_descriptions/index.html` | `README.md` + `model_index.md` | Phase 2 | ✅ |
| H04 | `model_descriptions/model1.html` | `model1-상권입지경쟁력분석.md` | Phase 3 | ✅ |
| H05 | `model_descriptions/model2.html` | `model2-수요예측.md` | Phase 3 | ✅ |
| H06 | `model_descriptions/model3.html` | `model3-고객특성분석.md` | Phase 3 | ✅ |
| H07 | `model_descriptions/model4.html` | `model4-배달최적화.md` | Phase 3 | ✅ |
| H08 | `model_descriptions/model5.html` | `model5-메뉴트렌드.md` | Phase 3 | ✅ |
| H09 | `model_descriptions/model6.html` | `model6-생존예측.md` | Phase 3 | ✅ |
| H10 | `model_descriptions/model7.html` | `model7-재무진단.md` | Phase 3 | ✅ |
| H11 | `model_descriptions/model8.html` | `model8-경영상태진단.md` | Phase 3 | ✅ |
| H12 | `model_descriptions/model9.html` | `model9-경영전략추천.md` | Phase 3 | ✅ |

---

## Phase 0: 공통 자산 설계

### H00 — `assets/style.css`

**목적**: 모든 HTML 페이지에서 공유하는 통합 스타일시트

**설계 항목**:
- CSS 변수 (색상 체계, 폰트, 여백)
- 공통 레이아웃 (헤더, 네비게이션 바, 본문, 푸터)
- 반응형 그리드 (모델 카드 레이아웃)
- 코드 블록, 테이블, 수식 블록 스타일
- Mermaid.js 다이어그램 컨테이너 스타일
- Chart.js 차트 컨테이너 스타일
- 알림 박스 (info, warning, note 등)

**완료 기준**:
- [x] `docs/expert_html/assets/style.css` 파일 생성
- [x] 색상 CSS 변수 3개 카테고리(창업/운영/전략) 정의
- [x] 공통 네비게이션 바 스타일 (breadcrumb 포함)
- [x] 반응형 레이아웃 (768px, 1200px 브레이크포인트)
- [x] 수식 블록 (`.math-block`) 스타일 정의
- [x] 다이어그램 컨테이너 (`.diagram-container`) 스타일 정의

---

## Phase 1: 루트 레벨 HTML

### H01 — `index.html`

**소스**: `docs/expert/ax_meta_overview.md`
**목적**: 프로젝트 전체 개요 — 9개 모델 한눈에 보기

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| 전체 시스템 구조도 | 플로우차트 | Mermaid.js flowchart LR |
| 핵심 3개 모델 중요도 가중치 | 도넛 차트 | Chart.js doughnut |
| 문제-해결 대응표 | HTML 테이블 | CSS 스타일 테이블 |

**페이지 구성**:
1. 헤더: 프로젝트명, 한 줄 요약
2. 섹션 1: 문제-해결 대응표
3. 섹션 2: 전체 시스템 구조도 (Mermaid)
4. 섹션 3: 9개 모델 개요 카드 (클릭 시 해당 model HTML로 이동)
5. 섹션 4: 핵심 3개 모델 중요도 가중치 도넛 차트

**완료 기준**:
- [x] `docs/expert_html/index.html` 파일 생성
- [x] `assets/style.css` 링크 포함
- [x] KaTeX, Mermaid.js, Chart.js CDN 스크립트 포함
- [x] 전체 시스템 구조도 Mermaid 다이어그램 렌더링
- [x] 9개 모델 도넛 차트 렌더링
- [x] 각 모델 카드에 `model_descriptions/modelN.html` 링크
- [x] `model_descriptions/index.html` 링크 포함

---

### H02 — `ax-solution-detail.html`

**소스**: `docs/expert/ax_solution_detail.md`
**목적**: 9개 모델 상세 기술 설명 및 연계 구조

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| 9개 모델 연계 흐름도 | 플로우차트 | Mermaid.js flowchart |
| 연차별 솔루션 타임라인 | 타임라인 | CSS 타임라인 컴포넌트 |
| 핵심 3개 모델 기술 파이프라인 | 순서도 | Mermaid.js sequenceDiagram |

**페이지 구성**:
1. 헤더 + 네비게이션 (index.html로 돌아가기)
2. 섹션 1: 핵심 3개 모델 상세 (탭 또는 아코디언)
3. 섹션 2: 9개 모델 연계 흐름도
4. 섹션 3: 1차/2차년도 솔루션 로드맵 타임라인

**완료 기준**:
- [x] `docs/expert_html/ax-solution-detail.html` 파일 생성
- [x] 모델 연계 흐름도 Mermaid 렌더링
- [x] CSS 타임라인 컴포넌트 구현
- [x] 각 모델명 클릭 시 해당 model HTML로 이동하는 링크
- [x] breadcrumb 네비게이션 포함 (`홈 > 솔루션 상세`)

---

## Phase 2: 모델 인덱스 페이지

### H03 — `model_descriptions/index.html`

**소스**: `docs/expert/model_descriptions/README.md` + `model_index.md` (통합)
**목적**: 9개 모델 구성 개요 및 성능 지표 비교

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| 9개 모델 성능 목표 비교 | 그룹형 막대 차트 | Chart.js bar |
| 데이터 흐름 다이어그램 | 플로우차트 | Mermaid.js |
| 모델 관계도 | 그래프 | Mermaid.js graph |

**페이지 구성**:
1. 헤더 + breadcrumb (`홈 > 모델 목록`)
2. 섹션 1: 9개 모델 카드 그리드 (클릭 시 각 model HTML로 이동)
3. 섹션 2: 성능 지표 비교 막대 차트
4. 섹션 3: 모델 간 데이터 흐름 다이어그램

**완료 기준**:
- [x] `docs/expert_html/model_descriptions/index.html` 파일 생성
- [x] 9개 모델 카드 그리드 렌더링 (창업/운영/전략 색상 구분)
- [x] 성능 지표 비교 Chart.js 막대 차트 렌더링
- [x] 모델 관계도 Mermaid 다이어그램 렌더링
- [x] 각 모델 카드에 `modelN.html` 링크
- [x] 상위 페이지(`../index.html`) 링크 포함

---

## Phase 3: 모델 상세 페이지 (H04~H12)

> **공통 페이지 구성** (모든 모델 HTML 동일):
> 1. 헤더 + breadcrumb (`홈 > 모델 목록 > 모델N`)
> 2. 모델 개요 + 해결하는 문제
> 3. 핵심 기술 알고리즘 (직관적 이해 설명 박스 포함)
> 4. 기술 파이프라인 다이어그램 (Mermaid.js)
> 5. 수식 렌더링 (KaTeX)
> 6. 입력/출력 데이터 테이블
> 7. 성능 지표 해설 + 수식
> 8. 1차/2차년도 목표 비교 (Chart.js 또는 테이블)
> 9. 모델 간 연계 설명 (링크 포함)

---

### H04 — `model_descriptions/model1.html`

**소스**: `docs/expert/model_descriptions/model1-상권입지경쟁력분석.md`
**모델**: 상권 입지 경쟁력 분석 (담당: 어니스트에이아이)

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| 공간 클러스터링 파이프라인 | 순서도 | Mermaid.js flowchart |
| MAPE 수식 | 수식 | KaTeX |
| 입력/출력 데이터 명세 | 테이블 | HTML table |
| 1차/2차년도 MAPE 목표 비교 | 막대 차트 | Chart.js |

**핵심 수식**:
```
MAPE = \frac{1}{n} \sum_{i=1}^{n} \left| \frac{y_i - \hat{y}_i}{y_i} \right| \times 100
```

**완료 기준**:
- [x] `docs/expert_html/model_descriptions/model1.html` 파일 생성
- [x] 공간 클러스터링 파이프라인 Mermaid 다이어그램 렌더링
- [x] MAPE 수식 KaTeX 렌더링
- [x] 입력/출력 데이터 테이블 포함
- [x] 1차/2차년도 목표 비교 차트 렌더링
- [x] breadcrumb 네비게이션 포함

---

### H05 — `model_descriptions/model2.html`

**소스**: `docs/expert/model_descriptions/model2-수요예측.md`
**모델**: 수요 예측 (매출) (담당: 어니스트에이아이)

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| 시계열 분해 파이프라인 | 순서도 | Mermaid.js flowchart |
| ARIMA(p,d,q) 수식 | 수식 | KaTeX |
| 시계열 분해 시각화 | 꺾은선 차트 | Chart.js line |
| 1차/2차년도 MAPE 목표 비교 | 막대 차트 | Chart.js |

**핵심 수식**:
```
\phi(B)(1-B)^d X_t = \theta(B)\varepsilon_t
```

**완료 기준**:
- [x] `docs/expert_html/model_descriptions/model2.html` 파일 생성
- [x] ARIMA 수식 KaTeX 렌더링
- [x] 시계열 분해 개념 Chart.js 꺾은선 차트 렌더링
- [x] 기술 파이프라인 Mermaid 다이어그램 렌더링
- [x] 입력/출력 데이터 테이블 포함
- [x] breadcrumb 네비게이션 포함

---

### H06 — `model_descriptions/model3.html`

**소스**: `docs/expert/model_descriptions/model3-고객특성분석.md`
**모델**: 고객 특성 분석 (담당: 핀다)

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| 고객 세그멘테이션 파이프라인 | 순서도 | Mermaid.js flowchart |
| 커버리지 개념도 | 다이어그램 | Mermaid.js |
| 입력/출력 데이터 명세 | 테이블 | HTML table |
| 1차/2차년도 목표 비교 | 막대 차트 | Chart.js |

**완료 기준**:
- [x] `docs/expert_html/model_descriptions/model3.html` 파일 생성
- [x] 고객 세그멘테이션 파이프라인 Mermaid 다이어그램 렌더링
- [x] 커버리지 지표 개념도 포함
- [x] 입력/출력 데이터 테이블 포함
- [x] 1차/2차년도 목표 비교 차트 렌더링
- [x] breadcrumb 네비게이션 포함

---

### H07 — `model_descriptions/model4.html`

**소스**: `docs/expert/model_descriptions/model4-배달최적화.md`
**모델**: 배달 최적화 (담당: 핀다)

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| 배달 경로 최적화 파이프라인 | 순서도 | Mermaid.js flowchart |
| 공간 격자(Grid) 개념 시각화 | CSS 그리드 | HTML/CSS |
| 입력/출력 데이터 명세 | 테이블 | HTML table |
| 1차/2차년도 목표 비교 | 막대 차트 | Chart.js |

**완료 기준**:
- [x] `docs/expert_html/model_descriptions/model4.html` 파일 생성
- [x] 배달 경로 최적화 파이프라인 Mermaid 다이어그램 렌더링
- [x] 공간 격자 개념 시각화 포함 (CSS 또는 SVG)
- [x] 입력/출력 데이터 테이블 포함
- [x] 1차/2차년도 목표 비교 차트 렌더링
- [x] breadcrumb 네비게이션 포함

---

### H08 — `model_descriptions/model5.html`

**소스**: `docs/expert/model_descriptions/model5-메뉴트렌드.md`
**모델**: 메뉴 트렌드 (담당: 핀다)

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| 메뉴 트렌드 분석 파이프라인 | 순서도 | Mermaid.js flowchart |
| 상관계수 수식 | 수식 | KaTeX |
| 트렌드 변화 가상 차트 | 꺾은선 차트 | Chart.js line |
| 1차/2차년도 목표 비교 | 막대 차트 | Chart.js |

**핵심 수식**:
```
r = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}
         {\sqrt{\sum_{i=1}^{n}(x_i-\bar{x})^2} \cdot \sqrt{\sum_{i=1}^{n}(y_i-\bar{y})^2}}
```

**완료 기준**:
- [x] `docs/expert_html/model_descriptions/model5.html` 파일 생성
- [x] 상관계수 수식 KaTeX 렌더링
- [x] 트렌드 변화 꺾은선 차트 렌더링
- [x] 기술 파이프라인 Mermaid 다이어그램 렌더링
- [x] 입력/출력 데이터 테이블 포함
- [x] breadcrumb 네비게이션 포함

---

### H09 — `model_descriptions/model6.html`

**소스**: `docs/expert/model_descriptions/model6-생존예측.md`
**모델**: 생존 예측 (폐업 리스크) (담당: 어니스트에이아이)

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| 생존 분석 파이프라인 | 순서도 | Mermaid.js flowchart |
| 생존 함수 S(t) 곡선 | 꺾은선 차트 | Chart.js line |
| Recall 계산식 | 수식 | KaTeX |
| 혼동 행렬(Confusion Matrix) | 개념 테이블 | HTML table |
| 1차/2차년도 Recall 목표 비교 | 막대 차트 | Chart.js |

**핵심 수식**:
```
S(t) = P(T > t) = \exp\left(-\int_0^t h(u)\,du\right)
```
```
\text{Recall} = \frac{TP}{TP + FN}
```

**완료 기준**:
- [x] `docs/expert_html/model_descriptions/model6.html` 파일 생성
- [x] 생존 함수 S(t) 곡선 Chart.js 렌더링
- [x] Recall 수식 KaTeX 렌더링
- [x] 혼동 행렬 개념 테이블 포함
- [x] 기술 파이프라인 Mermaid 다이어그램 렌더링
- [x] breadcrumb 네비게이션 포함

---

### H10 — `model_descriptions/model7.html`

**소스**: `docs/expert/model_descriptions/model7-재무진단.md`
**모델**: 재무 진단 (담당: 핀다)

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| 재무 진단 파이프라인 | 순서도 | Mermaid.js flowchart |
| RDF 트리플 구조 예시 | HTML 테이블 | HTML table |
| Accuracy 수식 | 수식 | KaTeX |
| 1차/2차년도 목표 비교 | 막대 차트 | Chart.js |

**핵심 수식**:
```
\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}
```

**RDF 트리플 예시**:
```
(주체: 소상공인A) — [관계: 매출비율] → (객체: 0.32)
(주체: 소상공인A) — [관계: 업종]     → (객체: 한식당)
```

**완료 기준**:
- [x] `docs/expert_html/model_descriptions/model7.html` 파일 생성
- [x] RDF 트리플 구조 예시 테이블 포함
- [x] Accuracy 수식 KaTeX 렌더링
- [x] 재무 진단 파이프라인 Mermaid 다이어그램 렌더링
- [x] 입력/출력 데이터 테이블 포함
- [x] breadcrumb 네비게이션 포함

---

### H11 — `model_descriptions/model8.html`

**소스**: `docs/expert/model_descriptions/model8-경영상태진단.md`
**모델**: 경영 상태 진단 (담당: 핀다)

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| 경영 상태 진단 파이프라인 | 순서도 | Mermaid.js flowchart |
| 스코어카드 시각화 | CSS 스코어카드 | HTML/CSS 컴포넌트 |
| Z-score 표준화 수식 | 수식 | KaTeX |
| 1차/2차년도 목표 비교 | 막대 차트 | Chart.js |

**핵심 수식**:
```
z = \frac{x - \mu}{\sigma}
```

**완료 기준**:
- [x] `docs/expert_html/model_descriptions/model8.html` 파일 생성
- [x] Z-score 수식 KaTeX 렌더링
- [x] 스코어카드 CSS 컴포넌트 구현
- [x] 경영 상태 진단 파이프라인 Mermaid 다이어그램 렌더링
- [x] 입력/출력 데이터 테이블 포함
- [x] breadcrumb 네비게이션 포함

---

### H12 — `model_descriptions/model9.html`

**소스**: `docs/expert/model_descriptions/model9-경영전략추천.md`
**모델**: 경영 전략 추천 (통합 LLM) (담당: 핀다)

**시각화 요소**:

| 시각화 | 유형 | 구현 방법 |
|--------|------|----------|
| RAG 아키텍처 다이어그램 | 플로우차트 | Mermaid.js flowchart |
| 4대 전략 구조도 | 그룹 다이어그램 | Mermaid.js graph |
| 모델1~8 연계 개요 | HTML 테이블 | HTML table |
| 1차/2차년도 목표 비교 | 막대 차트 | Chart.js |

**완료 기준**:
- [x] `docs/expert_html/model_descriptions/model9.html` 파일 생성
- [x] RAG 아키텍처 Mermaid 다이어그램 렌더링
- [x] 4대 전략 구조도 Mermaid 다이어그램 렌더링
- [x] 모델1~8 연계 테이블 포함 (각 모델 링크 포함)
- [x] 1차/2차년도 목표 비교 차트 렌더링
- [x] breadcrumb 네비게이션 포함

---

## 도표·시각화 전체 목록

| 위치 | 시각화 유형 | 구현 방법 |
|------|-----------|----------|
| `index.html` | 핵심 3개 모델 중요도 가중치 도넛 차트 | Chart.js doughnut |
| `index.html` | 전체 시스템 구조도 | Mermaid.js flowchart |
| `index.html` | 문제-해결 대응표 | HTML table |
| `ax-solution-detail.html` | 9개 모델 연계 흐름도 | Mermaid.js flowchart |
| `ax-solution-detail.html` | 연차별 솔루션 타임라인 | CSS 타임라인 |
| `model_descriptions/index.html` | 9개 모델 성능 목표 비교 | Chart.js bar |
| `model_descriptions/index.html` | 데이터 흐름 다이어그램 | Mermaid.js |
| `model1.html` | 공간 클러스터링 파이프라인 | Mermaid.js |
| `model1.html` | MAPE 수식 | KaTeX |
| `model2.html` | ARIMA(p,d,q) 수식 | KaTeX |
| `model2.html` | 시계열 분해 시각화 | Chart.js line |
| `model5.html` | 상관계수 수식 | KaTeX |
| `model5.html` | 트렌드 변화 차트 | Chart.js line |
| `model6.html` | 생존 함수 S(t) 곡선 | Chart.js line |
| `model6.html` | Recall 계산식 | KaTeX |
| `model7.html` | RDF 트리플 구조 예시 | HTML table |
| `model7.html` | Accuracy 수식 | KaTeX |
| `model8.html` | 스코어카드 시각화 | CSS 컴포넌트 |
| `model8.html` | Z-score 수식 | KaTeX |
| `model9.html` | RAG 아키텍처 다이어그램 | Mermaid.js |
| `model9.html` | 4대 전략 구조도 | Mermaid.js |

---

## 전체 진행 현황

```
Phase 0 [H00]          : ✅ 공통 CSS
Phase 1 [H01~H02]      : ✅✅ 루트 HTML
Phase 2 [H03]          : ✅ 모델 인덱스
Phase 3 [H04~H12]      : ✅✅✅✅✅✅✅✅✅ 모델 상세

총 진행: 13 / 13 완료
```

---

## 태스크 관리 방법

이 로드맵의 H00~H12 태스크는 **Shrimp Task Manager**를 사용하여 관리한다.

- 태스크 생성, 상태 업데이트, 완료 확인 모두 Shrimp Task Manager 도구를 통해 수행
- 각 태스크(H00~H12)는 Shrimp Task Manager에 등록하여 진행 상태를 추적
- 태스크 완료 시 Shrimp Task Manager에서 상태를 업데이트하고, 본 로드맵의 진행 현황도 함께 갱신

---

## 최종 작업자

**실제 HTML 변환 및 파일 생성 작업**은 `agent-md-to-html-transformer` 에이전트가 수행한다.

- Shrimp Task Manager에서 태스크를 할당받아 작업 진행
- 각 Markdown 소스 파일을 읽고, 본 로드맵에 정의된 완료 기준에 따라 HTML 파일 생성
- 생성된 HTML 파일은 `docs/expert_html/` 경로에 저장
- 작업 완료 후 Shrimp Task Manager에 결과 보고

---

## 수정 이력

| 날짜 | 내용 |
|------|------|
| 2026-03-23 | 초안 작성 |
| 2026-03-23 | 태스크 관리 방법(Shrimp Task Manager) 및 최종 작업자(agent-md-to-html-transformer) 섹션 추가 |
