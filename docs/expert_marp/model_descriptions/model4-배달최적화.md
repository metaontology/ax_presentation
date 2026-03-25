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

# 모델4: 배달 최적화

**Delivery Zone Optimization Model**

담당: 핀다

> 시간대·지역별 배달 주문 패턴을 분석하여
> **배달 집중 수요 지역을 사전 예측**하고 배달원 배치 및 권역 최적화 전략을 제시

---

# 왜 이 모델이 필요한가

**배달 수요는 시간대·날씨·요일·상권에 따라 급격히 변동한다**

| 문제 | 결과 |
|------|------|
| 배달원이 수요 지역 외 곳에 대기 | 주문 수락 지연 → 고객 이탈 |
| 주문 폭증 시 배달원 부족 | 배달 지연 → 별점 하락 |
| 배달 권역이 비효율적으로 설정 | 거리 손실, 배달비 증가 |

> **해결**: 배달 주문이 어디서 얼마나 발생할지 **사전에 예측**하여 운영 효율 극대화

---

# 핵심 기술 플로우

```
[데이터 입력]
  H3 격자 단위 배달 주문 이력 + 시간대 + 요일 + 날씨 + 업종
          ↓
[공간 자기상관 분석]  ← Moran's I
  인근 격자의 주문 밀도가 현재 격자 예측에 미치는 공간적 영향 정량화
          ↓
[배달 집중지역 예측]  ← GBDT 분류 모델 (XGBoost, LightGBM)
  시공간 복합 특성 벡터 기반 "어느 격자가 집중지역인가" 예측
          ↓
[운영 전략 생성]
  배달원 최적 대기 위치 + 배달 권역 재설정 권고
```

---

# 공간 자기상관 분석 — Moran's I

> **직관적 이해**
> 이 문제는 본질적으로 **공간 분류/회귀 문제**
> 전국 지도를 격자로 나눈 뒤, 각 격자가 특정 시간대에
> "배달 집중 지역인가 아닌가"를 예측
>
> → 열화상 카메라 이미지에서 **열점(Hot Spot)을 탐지**하는 것과 구조적으로 유사

**Moran's I의 역할**:
- 인근 격자의 주문 밀도가 현재 격자 예측에 영향을 미치는 정도 정량화
- "A 격자 주문이 많으면 인근 B, C 격자도 많을 가능성이 높다" → 공간 패턴 활용
- 공간적 무작위성(Spatial Randomness) vs 군집성 검정

---

# 2차년도: 지식그래프 기반 패턴 모델링

> **직관적 이해**
> 지식그래프는 노드(Node)와 엣지(Edge)로 표현한 **관계 네트워크**
> 단순 테이블 데이터로 표현하기 어려운 다차원 상호작용 모델링 가능
> → 전기 회로에서 노드와 엣지로 전류 흐름을 표현하는 것과 유사

**지식그래프 구조 예시**:
```
[매장 A] ──배달권역──→ [강남구 역삼동]
[강남구 역삼동] ──시간대_최고수요──→ [저녁 18~20시]
[저녁 18~20시] ──고객특성──→ [30대 직장인]
[30대 직장인] ──선호메뉴──→ [한식 도시락, 치킨]
```

→ 다차원 요인 간 복잡한 상호작용 모델링
→ 이상 패턴 자동 탐지 (특정 날씨에 특정 지역 주문 급감 등)
→ **LLM이 그래프를 해석해 배달 운영 전략을 자연어로 자동 생성**

---

# 입력 데이터 & 출력 & 성능 지표

**입력**:

| 데이터 | 설명 |
|--------|------|
| 배달 주문 이력 | 주문 위치, 시간, 금액, 업종 |
| 상권 특성 | 모델1 결과 (상권 유형, 유동인구 등) |
| 날씨 정보 | 강수, 기온 (배달 수요에 직접 영향) |
| 지리 정보 | 도로망, 행정동 경계 |

**출력**: 시간대별 배달 집중 지역 예측 지도 (히트맵) / 배달원 최적 대기 위치 / 배달 권역 권고안

**성능 지표: 배달 집중지역 예측 정확도**

| 1차년도 | 2차년도 | 의미 |
|--------|--------|------|
| **60% 이상** | **80% 이상** | 집중지역 10개 중 6개(→8개) 이상 사전 예측 |
