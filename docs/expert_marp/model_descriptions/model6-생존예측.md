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
  .lead blockquote { margin: 20px auto; max-width: 85%; }
---

<!-- _class: lead -->

# 모델6: 생존 예측

**Business Survival Prediction Model**

담당: 어니스트에이아이

> 사업장의 매출·거래·고객·상권 데이터를 분석하여
> **6~12개월 후 폐업 위험도를 예측**하고 조기 경보를 발생시키는 모델

---

# 왜 이 모델이 필요한가

**전국 소상공인 평균 폐업률 약 9% — 연간 약 90만 개 폐업**

| 문제 | 결과 |
|------|------|
| 폐업 직전까지 위기 징후 인식 못함 | 자금 고갈 시점에야 대응 → 골든 타임 상실 |
| 위기 신호가 여러 지표에 분산되어 있음 | 전체 패턴 파악 어려움 |
| 업종별 폐업 패턴이 다름 | 단일 모델로는 정확도 한계 |

> **이 모델의 목표**: 폐업에 이르는 전조 패턴을 사전에 탐지하여
> 골든 타임 내 선제적 개입을 가능하게 한다

> **유사 개념**: 설비 보전(Predictive Maintenance) — 센서 신호 분석으로 기계 고장 사전 예측
> 매출 감소·객단가 하락·고객 수 감소 = "고장 전조 신호"

---

# 1차년도: 이진 분류 모델

```
입력: 현재 시점의 사업장 특성 데이터
출력: P(폐업 | 6개월 후)  및  P(폐업 | 12개월 후)
임계값(Threshold) 이상이면 "폐업 위험" 경보 발생
```

**입력 특성 그룹**:

| 특성 그룹 | 변수 예시 |
|---------|---------|
| 매출 추세 | 최근 3개월 매출 증감률, 월별 매출 변동계수(CV) |
| 거래 패턴 | 거래 건수 추세, 객단가 변화율 |
| 고객 특성 | 재방문율 변화, 신규/기존 고객 비율 |
| 상권 환경 | 인근 경쟁 점포 수 변화, 상권 유동인구 추세 |
| 운영 패턴 | 영업일수 변화, 영업시간 단축 여부 |

**알고리즘**: XGBoost / LightGBM 기반 GBDT 앙상블
**클래스 불균형 처리**: SMOTE(합성 소수 오버샘플링) + 클래스 가중치 조정

---

# 2차년도 고도화: 생존 분석 (Survival Analysis)

**이진 분류와 생존 분석의 차이**:

| 구분 | 1차년도 (이진 분류) | 2차년도 (생존 분석) |
|------|-----------------|-----------------|
| 예측 내용 | "폐업할 것인가 (Yes/No)" | **"언제 폐업할 가능성이 있는가"** |
| 출력 | 폐업 확률 (0~100%) | 생존 확률 곡선 (시간에 따른 변화) |

> **직관적 이해**: 재료 피로 수명(Fatigue Life) 분석과 동일
> 재료가 **파손까지 남은 사이클 수**를 확률적으로 예측
> → 사업장에서는 "폐업까지 남은 개월 수"

```
생존 함수 S(t) = P(사업장이 시점 t 이후에도 살아있을 확률)
위험 함수 h(t) = 시점 t에서 폐업할 순간 위험률
```

---

# 생존 분석 알고리즘

| 알고리즘 | 특징 |
|---------|------|
| **Random Survival Forest** | 비모수 앙상블 방법, 복잡한 비선형 패턴 포착 |
| **XGBoost Cox Survival** | Cox 비례 위험 모델을 GBDT로 확장, 해석 용이 |
| **DeepHit** | 딥러닝 기반, 여러 경쟁 위험(폐업 원인 유형)을 동시 모델링 |

---

# 성능 지표: Recall (재현율)

```
Recall = TP / (TP + FN)

TP: 실제 폐업 + 폐업 예측  (올바른 경보)
FN: 실제 폐업 + 생존 예측  (놓친 경보 = 미탐)
```

> **왜 Recall을 핵심 지표로 선택했는가?**
> 폐업 위험 탐지에서는 위험을 **놓치는 것(FN)**이 오탐(FP)보다 훨씬 해롭다
> → 고위험 사업장을 놓치면 골든 타임 내 개입 기회를 상실
>
> 의료 진단에서 암 환자를 정상으로 오진하는 것이 더 위험한 것과 동일 원리

| 구분 | 1차년도 | 2차년도 |
|------|--------|--------|
| Recall 목표 | **0.70 이상** (10개 중 7개 이상 탐지) | **0.80 이상** |
| 추가 지표 | - | C-Index (생존 순서 예측 정확도) |
| 검증 방법 | Rolling Window (시간적 누수 방지) | 공인시험기관(TTA) |

---

# 출력 & 모델 간 연계

**출력**:
- 6개월/12개월 후 폐업 위험 확률 (0~100%)
- 위험도 등급 분류 (안전 · 주의 · 위험 · 긴급)
- 폐업 주요 위험 요인 분석 (SHAP 기반)
- (2차년도) 생존 확률 곡선 — 시간에 따른 생존 확률 시각화

**모델 연계**:
```
모델1 ──→ 모델6  (상권 유형·경쟁 강도 생존 예측 입력 변수로 활용)
모델7 ──→ 모델6  (재무 진단 결과 → 재무 악화 신호 수신)
모델8 ──→ 모델6  (경영 상태 점수 → 위험 신호 수신)
모델6 ──→ 모델9  (생존 위험 사업장 긴급 경영 전략 자동 생성)
```
