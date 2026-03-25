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

# 모델2: 수요 예측

**Demand Forecasting Model**

담당: 어니스트에이아이

> 특정 음식업 사업장의 시간대별·요일별 매출(수요)을
> **1일~2주 단위로 예측**하여 운영 최적화를 지원하는 시계열 예측 모델

---

# 왜 이 모델이 필요한가

**수요 변동에 적절히 대응하지 못하면 직접 손실 발생**

| 문제 | 결과 | 이 모델의 해결 |
|------|------|-------------|
| 수요 과대 예측 | 과잉 재고 → 폐기 손실 | 정확한 수요 예측으로 재고 최적화 |
| 수요 과소 예측 | 품절 → 매출 기회 손실 | 피크 타임 사전 준비 |
| 인력 배치 실패 | 불필요한 인건비 / 서비스 저하 | 인력 배치 최적 시간대 제안 |
| 영업시간 낭비 | 저매출 시간대에도 운영 | 영업시간 조정 권고 |

> 과거 거래 데이터의 **주기성·계절성·추세**를 분해·학습하여
> 단기 미래 수요를 정량적으로 예측

---

# 시계열 전처리 파이프라인

**실제 매출 데이터에는 결측·이상치·불규칙 집계가 존재**

| 처리 기법 | 목적 |
|----------|------|
| Missing Imputation | 영업 중단일 등 결측 구간 보간 |
| Temporal Disaggregation | 일별 매출 → 시간대별 매출로 세분화 |
| Temporal Interpolation | 불규칙 시간 간격 → 균일 간격 변환 |
| 차분 (Differencing) | 추세 제거로 **정상성(Stationarity)** 확보 |
| 계절성 분해 | STL 또는 X-13 분해로 계절 성분 분리 |

> **정상성이란**: 시계열의 평균·분산이 시간에 따라 변하지 않는 성질
> ARIMA 계열 모델의 기본 가정 — 제어공학의 안정(Stable) 시스템 조건과 유사

---

# 1차년도 예측 모델 — ARIMA + GBDT 앙상블

### ARIMA (통계 기반)

```
ARIMA(p, d, q):
  p = 자기회귀(AR) 차수 — 이전 p 시점의 값이 현재에 영향
  d = 차분 차수        — 정상성 확보를 위한 차분 횟수
  q = 이동평균(MA) 차수 — 이전 q 시점의 오차가 현재에 영향
```

> **직관적 이해**: 디지털 신호처리의 IIR 필터와 구조적으로 동일
> AR 항 = 피드백(Feedback) 경로, MA 항 = 피드포워드(Feedforward) 경로

### GBDT: XGBoost / LightGBM (머신러닝 기반)

시계열 특성 생성:
- **Lag 특성**: 1일 전, 7일 전, 14일 전 매출값
- 요일 더미 변수 (월~일), 공휴일 플래그
- Rolling 통계: 이동평균, 이동표준편차

---

# 2차년도 고도화 — 딥러닝 시계열 모델

| 모델 | 특징 | 장점 |
|------|------|------|
| **TFT** (Temporal Fusion Transformer) | 과거 시계열 + 미래 알려진 변수 + 정적 변수 동시 처리 | Attention으로 "어느 과거가 중요한지" 해석 가능 |
| **N-HiTS** | 다중 해상도로 장기 추세와 단기 패턴 계층적 분리 예측 | 메모리 효율, 빠른 추론 |
| **PatchTST** | 시계열을 패치 단위로 분할하여 Transformer에 입력 | 긴 시퀀스 효율 처리, 최대 4주 예측 가능 |

2차년도 추가 입력:
- 금리·소비심리지수 등 **거시 경제 변수**
- 축제·대형 시설 개폐점 등 **지역 이벤트**
- 인근 신규 개폐점 이력

---

# 성능 지표: MAPE + Rolling-Origin Backtest

```
MAPE = (1/n) × Σ|(실제 매출 - 예측 매출) / 실제 매출| × 100
```

| 구분 | 1차년도 목표 | 2차년도 목표 |
|------|------------|------------|
| MAPE | **30% 이내** | **20% 이내** |
| 예측 범위 | 1일 ~ 2주 | 최대 4주 |
| 업종 범위 | 음식업 43개 | 전 업종 247개 |

**검증 방식: Rolling-Origin Backtest**

```
시점 T1 → T2 → T3 → T4 → ...  (롤링 원점)
  학습: T1 이전        예측: T1+1 ~ T1+14
  학습: T2 이전        예측: T2+1 ~ T2+14
  ...
```

> 시간적 누수(Data Leakage) 없이 실제 운영 환경을 시뮬레이션

---

# 출력 및 모델1 연계

**출력**:
- 1일~2주(1차) / 최대 4주(2차) 일별·시간대별 수요 예측값 및 신뢰구간
- 예측 기반 운영 전략 추천:
  - 인력 배치 최적 시간대 권고
  - 영업시간 조정 권고 (저매출 시간대 단축)
  - 재고 발주 타이밍 제안

**모델1 연계**:

```
모델1 (상권 입지 분석)
  └──→ 상권 유형 제공 (오피스형·주거형·관광형)
          └──→ 모델2 수요 패턴 차별화
                 예) 오피스 상권: 평일 점심 피크 / 주거 상권: 주말 저녁 피크
```

> 동일 업종도 상권 유형에 따라 수요 패턴이 달라 **맞춤형 모델 적용** 필요
