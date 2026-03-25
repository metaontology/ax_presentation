---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-family: 'Malgun Gothic', 'Apple SD Gothic Neo', sans-serif;
    font-size: 20px;
    color: #212121;
  }
  h1 { color: #1a3a5c; border-bottom: 2px solid #2196F3; padding-bottom: 6px; margin-bottom: 14px; }
  h2 { color: #1a3a5c; }
  h3 { color: #1565C0; font-size: 22px; }
  table { width: 100%; font-size: 17px; border-collapse: collapse; }
  th { background: #1565C0; color: white; padding: 8px; }
  td { padding: 6px 8px; border-bottom: 1px solid #ddd; }
  tr:nth-child(even) { background: #f5f5f5; }
  strong { color: #c62828; }
  pre { font-size: 14px; background: #f0f4f8; border-radius: 4px; }
  blockquote { background: #e3f2fd; border-left: 4px solid #2196F3; padding: 8px 16px; margin: 10px 0; font-size: 18px; }
  .lead h1 { font-size: 42px; text-align: center; border: none; }
  .lead p { text-align: center; }
---

<!-- _class: lead -->

# 모델5: 메뉴 트렌드 분석

**Menu Trend Analysis Model**

담당: 핀다

> POS 데이터에서 메뉴별 매출 시계열을 분석하여
> **급성장 트렌드 메뉴를 조기 식별**하고 메뉴 도입·교체 전략을 추천

---

# 왜 이 모델이 필요한가

**음식업 트렌드는 빠르게 변화하지만 소상공인은 뒤늦게 반응한다**

| 기존 방식 | 이 모델의 방식 |
|----------|------------|
| SNS·TV 트렌드에 의존 (주관적) | 수백만 건 POS 매출 데이터 정량 분석 |
| 이미 유행이 지난 메뉴 도입 | 성장기 초입 메뉴 **조기 식별** |
| 계절 메뉴 타이밍 감에 의존 | 계절 지수(Seasonal Index) 기반 사전 준비 |
| 인기 메뉴를 주관적으로 추측 | 매출 상관관계 검증된 추천 (Correlation ≥ 0.5) |

> 어떤 메뉴를 **언제 도입해야** 수익 극대화가 가능한지 데이터 기반으로 제시

---

# 핵심 기술 플로우

```
[메뉴 데이터 표준화]  ← NLP 기반 메뉴명 클러스터링
  다양한 POS 메뉴명 통일 ("삼겹살", "삼겹살1인분", "삼겹/2인" → 표준화)
  BERT/규칙 기반 텍스트 분류로 대분류·중분류 자동 태깅
          ↓
[트렌드 메뉴 식별]  ← 통계적 성장률 분석
  월별 성장률 계산 → 급성장 기준 30% 이상 식별
  Mann-Kendall 추세 검정으로 지속적 성장 vs 일시적 급등 구분
  계절 지수(Seasonal Index) 계산
          ↓
[메뉴 추천 시스템]  ← 협업 필터링 + 콘텐츠 기반 필터링
  유사 성공 사업장 메뉴 패턴 분석
  현재 메뉴와 신규 메뉴 간 시너지 분석
```

---

# 트렌드 식별 알고리즘

### 성장률 분석

```
월별 성장률 = (이번 달 매출 - 지난 달 매출) / 지난 달 매출 × 100

급성장 메뉴 기준: 성장률 30% 이상
```

> **제품 수명 주기(PLC)** 와 동일한 개념
> 도입기 → **성장기** (←이 시점을 조기 발견) → 성숙기 → 쇠퇴기

### Mann-Kendall 추세 검정

- 단순 일시적 급등이 아닌 **지속적 성장 트렌드** 식별
- 시계열의 단조 증가/감소 경향을 비모수 방법으로 검정
- 성장률 + 지속성 + 상권/업종 적합성 → **종합 트렌드 점수** 산출

### 계절 지수

```
계절 지수 = 특정 계절 판매량 / 연평균 판매량
계절 지수 > 1.2 → 해당 계절 인기 메뉴로 식별
```

---

# 메뉴 추천 시스템

**협업 필터링 (Collaborative Filtering)**:
- 유사 상권·업종 프로파일을 가진 **성공 사업장의 메뉴 구성 분석**
- "비슷한 사업장이 이 메뉴를 도입했을 때 매출이 상승했다" 패턴 기반 추천

**콘텐츠 기반 필터링 (Content-based Filtering)**:
- 현재 메뉴 구성과 트렌드 메뉴 간 **카테고리 적합성 분석**
- 기존 운영 메뉴와 시너지가 있는 신규 메뉴 추천

---

# 성능 지표: Sales Correlation

```
Pearson 상관계수 r = Cov(추천 메뉴 점수, 실제 매출 증감) / (σ_추천 × σ_매출)
```

| 구분 | 의미 |
|------|------|
| r = 1 | 추천 메뉴 도입과 실제 매출 상승이 완벽하게 일치 |
| r = 0.5 | 중간 수준의 상관관계 (1차년도 목표) |
| r = 0.6 | 강한 수준의 상관관계 (2차년도 목표) |

| 구분 | 1차년도 목표 | 2차년도 목표 |
|------|------------|------------|
| Correlation | **0.5 이상** | **0.6 이상** |
| 검증 방법 | 추천 메뉴 도입 사업장의 전후 매출 변화 측정 | 공인시험기관(TTA) 검증 |

---

# 출력 & 2차년도 고도화

**출력**:
- 상권·업종별 트렌드 상승 메뉴 리스트 (성장률·지속성 점수 포함)
- 계절별 추천 메뉴 및 도입 타이밍
- 현재 메뉴 구성 대비 개선 포트폴리오 제안
- (2차년도) LLM 기반 메뉴 교체 전략 자연어 리포트

**2차년도 고도화**:

| 항목 | 고도화 내용 |
|------|----------|
| 성장률 분석 | 단기 급등과 장기 트렌드를 구분하는 **이중 트래킹** |
| 이상 탐지 | 급증/급감 메뉴 자동 탐지 및 조기 경보 |
| 전략 생성 | **LLM 기반** 메뉴 기획 아이디어 자연어 자동 생성 |
| 목표 | Correlation **0.6 이상** |
