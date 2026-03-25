# 플랜: docs/expert → HTML 변환 로드맵 작성

## Context

`docs/expert/` 디렉토리의 Markdown 문서(총 12개 파일)를 전문가 대상 HTML 페이지로 변환하는 작업의 로드맵을 `/docs/roadmap/html_making_roadmap.md`에 작성한다.

- 단순 프레젠테이션이 아닌 **내용 이해를 돕는 기술 문서 사이트**
- 수식·도표·다이어그램을 풍부하게 포함
- `docs/expert/`의 계층 구조를 그대로 `docs/expert_html/`에 반영

---

## 원본 파일 구조 파악 결과

```
docs/expert/
├── ax_meta_overview.md       # 프로젝트 한 줄 요약, 전체 구조, 9개 모델 표
├── ax_solution_detail.md     # 9개 모델 상세 (각 모델별 기술 흐름, 연계 구조)
└── model_descriptions/
    ├── README.md              # 9개 모델 구성 개요 (ASCII 다이어그램)
    ├── model_index.md         # 기술 설명 요약 + 성과 지표 + 모델 관계도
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

## HTML 출력 파일 구조 (12개 HTML + 공통 자산)

```
docs/expert_html/
├── index.html                       ← ax_meta_overview.md
├── ax-solution-detail.html          ← ax_solution_detail.md
├── assets/
│   ├── style.css                    ← 공통 스타일시트
│   └── (필요 시 커스텀 JS)
└── model_descriptions/
    ├── index.html                   ← README.md + model_index.md 통합
    ├── model1.html                  ← model1-상권입지경쟁력분석.md
    ├── model2.html                  ← model2-수요예측.md
    ├── model3.html                  ← model3-고객특성분석.md
    ├── model4.html                  ← model4-배달최적화.md
    ├── model5.html                  ← model5-메뉴트렌드.md
    ├── model6.html                  ← model6-생존예측.md
    ├── model7.html                  ← model7-재무진단.md
    ├── model8.html                  ← model8-경영상태진단.md
    └── model9.html                  ← model9-경영전략추천.md
```

---

## 로드맵 구성 (태스크 분류)

### Phase 0: 공통 자산 설계 (H00)
- 공통 CSS 스타일시트 (`assets/style.css`) 설계
- 사용 라이브러리 결정: KaTeX(수식), Mermaid.js(다이어그램), Chart.js(차트)
- 공통 네비게이션 구조 설계
- 색상 체계: 창업(녹색), 운영(파란색), 전략(보라색)

### Phase 1: 루트 레벨 HTML (H01~H02)
- H01: `index.html` ← `ax_meta_overview.md`
  - 문제-해결 대응표, 전체 구조 다이어그램, 9개 모델 성능 비교 차트
- H02: `ax-solution-detail.html` ← `ax_solution_detail.md`
  - 핵심 3개 모델 상세, 9개 모델 연계 구조 다이어그램, 솔루션 로드맵

### Phase 2: 모델 인덱스 페이지 (H03)
- H03: `model_descriptions/index.html` ← README.md + model_index.md
  - 모델 9개 카드형 요약, 성능 지표 비교 막대 차트, 데이터 흐름 다이어그램

### Phase 3: 모델 상세 페이지 (H04~H12, 9개)
각 페이지 공통 구성:
- 모델 개요 + 해결하는 문제
- 핵심 기술 알고리즘 (직관적 이해 설명 박스 포함)
- 기술 파이프라인 다이어그램 (Mermaid.js)
- 수식 렌더링 (KaTeX)
- 입력/출력 데이터 테이블
- 성능 지표 해설 + 수식
- 1차/2차년도 목표 비교 차트
- 모델 간 연계 설명

---

## 도표·시각화 계획

| 위치 | 시각화 유형 | 구현 방법 |
|------|-----------|----------|
| index.html | 9개 모델 평가 비중 파이/도넛 차트 | Chart.js |
| index.html | 전체 시스템 구조도 | Mermaid.js flowchart |
| ax-solution-detail.html | 모델 간 연계 흐름도 | Mermaid.js flowchart |
| ax-solution-detail.html | 연차별 솔루션 타임라인 | CSS 타임라인 |
| model_descriptions/index.html | 9개 모델 성능 목표 비교 | Chart.js 막대 차트 |
| model1.html | 공간 클러스터링 파이프라인 | Mermaid.js |
| model1.html | MAPE 수식 | KaTeX |
| model2.html | ARIMA(p,d,q) 수식 | KaTeX |
| model2.html | 시계열 분해 시각화 | SVG/Chart.js |
| model6.html | 생존 함수 S(t) 곡선 | Chart.js |
| model6.html | Recall 계산식 | KaTeX |
| model7.html | RDF 트리플 구조 예시 | HTML 표 |
| model7.html | Accuracy 수식 | KaTeX |
| model9.html | RAG 아키텍처 다이어그램 | Mermaid.js |

---

## 실행 태스크 목록 (H00~H12, 총 13개)

| 태스크 | 출력 파일 | 소스 | 주요 시각화 |
|--------|---------|------|-----------|
| H00 | `assets/style.css` | 공통 설계 | CSS 스타일 |
| H01 | `index.html` | ax_meta_overview.md | 도넛 차트, 시스템 구조도 |
| H02 | `ax-solution-detail.html` | ax_solution_detail.md | 연계 흐름도, 타임라인 |
| H03 | `model_descriptions/index.html` | README.md + model_index.md | 모델 카드, 성능 비교 차트 |
| H04 | `model_descriptions/model1.html` | model1-상권입지경쟁력분석.md | 파이프라인 다이어그램, MAPE 수식 |
| H05 | `model_descriptions/model2.html` | model2-수요예측.md | ARIMA 수식, 시계열 그래프 |
| H06 | `model_descriptions/model3.html` | model3-고객특성분석.md | 커버리지 개념도 |
| H07 | `model_descriptions/model4.html` | model4-배달최적화.md | 공간 격자 시각화 |
| H08 | `model_descriptions/model5.html` | model5-메뉴트렌드.md | 상관계수 수식, 트렌드 차트 |
| H09 | `model_descriptions/model6.html` | model6-생존예측.md | 생존 함수 S(t) 곡선, Recall 수식 |
| H10 | `model_descriptions/model7.html` | model7-재무진단.md | RDF 트리플 예시, Accuracy 수식 |
| H11 | `model_descriptions/model8.html` | model8-경영상태진단.md | 스코어카드 시각화, Z-score |
| H12 | `model_descriptions/model9.html` | model9-경영전략추천.md | RAG 아키텍처, 4대 전략 구조도 |

---

## 실행 계획

1. `/docs/roadmap/html_making_roadmap.md` 파일 작성
2. 각 태스크(H00~H12)에 대해 아래 정보를 명시:
   - 태스크 ID, 출력 파일, 소스 파일
   - 시각화 요소 목록
   - 완료 기준 체크리스트

---

## 검증 방법

- `/docs/roadmap/html_making_roadmap.md` 파일이 생성되었는지 확인
- 태스크 H00~H12 총 13개가 모두 정의되어 있는지 확인
- `docs/expert/`의 계층 구조가 `docs/expert_html/`에 반영된 구조로 설계되었는지 확인
- 각 태스크에 완료 기준이 명시되어 있는지 확인

---

## 수정 이력

- 2026-03-23: 초안 작성
