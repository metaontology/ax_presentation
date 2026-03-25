# 플랜: model9.html ASCII 다이어그램 정렬 수정

## Context

`model9.html`의 `<pre class="formula-box strategy">` 블록 2개에서 한글 + ASCII 박스문자 혼합 사용 시 **정렬(alignment)이 틀어지는 문제** 발생.

### 근본 원인: CJK Full-width 문제

- **터미널**: 한글(CJK) 1자 = ASCII 2칸 너비 (East Asian Fullwidth 표준)
- **웹 브라우저**: 모노스페이스 폰트에서 한글이 정확히 ASCII 2배 너비로 렌더링된다는 보장 없음
- OS·브라우저·폰트 조합마다 렌더링이 달라져 `<pre>` 내 ASCII art가 어긋남
- `color`, `background` 등 다른 CSS 속성으로는 해결 불가한 **구조적 문제**

### 영향 범위 (model9.html 내 2개)

| 위치 | 내용 | 문제 |
|------|------|------|
| **line 97~106** | 통합 분석 프레임워크 (3그룹 → LLM → 리포트) | 브래킷 `─┐─┤─┘` 정렬 틀어짐 |
| **line 459~463** | 단계별 흐름도 (창업→운영→위기→전략) | 화살표 `──→` 컬럼 정렬 틀어짐 |

> model2/3/5/6/7/8의 `formula-box` 블록은 단순 수식/텍스트로 ASCII art 없어 영향 없음.

---

## 구현 방법

`<pre>` ASCII art를 `<div>` CSS 레이아웃으로 교체. 문자 너비 의존성 완전 제거.

### 수정 1: line 97~106 — 통합 분석 프레임워크

**기존 `<pre>` → 아래 `<div>` 로 교체:**

```html
<div class="formula-box strategy" style="line-height:1.9;">
  <!-- 3그룹: 모델 묶음 + 카테고리 레이블 -->
  <div style="display:flex;align-items:stretch;gap:12px;font-family:monospace;font-size:0.88rem;flex-wrap:wrap;">
    <div>
      <!-- 그룹1 -->
      <div style="display:flex;align-items:center;margin-bottom:6px;">
        <div style="border-right:2px solid var(--color-strategy);padding-right:10px;">
          <div>[모델1] 상권 입지 분석</div>
          <div>[모델2] 수요 예측</div>
          <div>[모델3] 고객 특성 분석</div>
        </div>
        <div style="padding-left:10px;font-weight:600;">시장 환경 분석</div>
      </div>
      <!-- 그룹2 -->
      <div style="display:flex;align-items:center;margin-bottom:6px;">
        <div style="border-right:2px solid var(--color-strategy);padding-right:10px;">
          <div>[모델4] 배달 최적화</div>
          <div>[모델5] 메뉴 트렌드</div>
          <div>[모델6] 생존 예측</div>
        </div>
        <div style="padding-left:10px;font-weight:600;">운영 효율성 분석</div>
      </div>
      <!-- 그룹3 -->
      <div style="display:flex;align-items:center;">
        <div style="border-right:2px solid var(--color-strategy);padding-right:10px;">
          <div>[모델7] 재무 진단</div>
          <div>[모델8] 경영 상태 진단</div>
        </div>
        <div style="padding-left:10px;font-weight:600;">재무 건전성 분석</div>
      </div>
    </div>
    <!-- 화살표 -->
    <div style="display:flex;align-items:center;font-size:1.4em;color:var(--color-strategy);padding:0 4px;">──→</div>
    <!-- LLM + 출력 -->
    <div style="display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px;">
      <div style="font-weight:700;border:1px solid var(--color-strategy-border);padding:6px 14px;border-radius:4px;">[LLM 통합 추론]</div>
      <div style="font-size:1.2em;">↓</div>
      <div style="font-weight:700;">종합 전략 리포트</div>
    </div>
  </div>
</div>
```

### 수정 2: line 459~463 — 단계별 흐름도

**기존 `<pre>` → 아래 `<div>` CSS 그리드로 교체:**

```html
<div class="formula-box strategy" style="font-size:0.88rem;line-height:1.9;">
  <div style="display:grid;grid-template-columns:1fr auto 1fr auto 1fr auto 1fr;gap:0;text-align:center;font-family:monospace;">
    <!-- 헤더 행 -->
    <div style="font-weight:700;background:var(--color-strategy);color:#fff;padding:6px 8px;border-radius:4px 0 0 0;">창업 단계</div>
    <div style="display:flex;align-items:center;justify-content:center;padding:0 6px;color:var(--color-strategy);">→</div>
    <div style="font-weight:700;background:var(--color-strategy);color:#fff;padding:6px 8px;">운영 단계</div>
    <div style="display:flex;align-items:center;justify-content:center;padding:0 6px;color:var(--color-strategy);">→</div>
    <div style="font-weight:700;background:var(--color-strategy);color:#fff;padding:6px 8px;">위기 대응</div>
    <div style="display:flex;align-items:center;justify-content:center;padding:0 6px;color:var(--color-strategy);">→</div>
    <div style="font-weight:700;background:var(--color-strategy);color:#fff;padding:6px 8px;border-radius:0 4px 0 0;">통합 전략</div>
    <!-- 데이터 행 1 -->
    <div style="padding:4px 8px;">모델1 (입지)</div>
    <div style="display:flex;align-items:center;justify-content:center;color:var(--color-strategy);">→</div>
    <div style="padding:4px 8px;">모델3 (고객)</div>
    <div style="display:flex;align-items:center;justify-content:center;color:var(--color-strategy);">→</div>
    <div style="padding:4px 8px;">모델6 (생존)</div>
    <div style="display:flex;align-items:center;justify-content:center;color:var(--color-strategy);">→</div>
    <div style="padding:4px 8px;">모델9 (전략)</div>
    <!-- 데이터 행 2 -->
    <div style="padding:4px 8px;">모델2 (수요)</div>
    <div style="display:flex;align-items:center;justify-content:center;color:var(--color-strategy);">→</div>
    <div style="padding:4px 8px;">모델4 (배달)</div>
    <div></div>
    <div style="padding:4px 8px;">모델7 (재무)</div>
    <div style="display:flex;align-items:center;justify-content:center;color:var(--color-strategy);">→</div>
    <div style="padding:4px 8px;">(LLM 통합)</div>
    <!-- 데이터 행 3 -->
    <div></div>
    <div style="display:flex;align-items:center;justify-content:center;color:var(--color-strategy);">→</div>
    <div style="padding:4px 8px;">모델5 (메뉴)</div>
    <div></div>
    <div style="padding:4px 8px;">모델8 (경영)</div>
    <div style="display:flex;align-items:center;justify-content:center;color:var(--color-strategy);">→</div>
    <div></div>
  </div>
</div>
```

---

## 수정 대상 파일

- **`docs/expert_html/model_descriptions/model9.html`**
  - line 97~106: `<pre>` → `<div>` 통합 프레임워크 레이아웃 (수정 1)
  - line 459~463: `<pre>` → `<div>` 단계 흐름 그리드 (수정 2)

---

## 검증

1. `model9.html` 브라우저에서 열기
2. "3-1. 통합 분석 프레임워크" 섹션: 그룹 레이블(시장/운영/재무)과 모델 목록이 정렬되어 보이는지 확인
3. 마지막 섹션의 4컬럼 단계 흐름표: 헤더(창업/운영/위기/전략)와 모델명이 올바른 컬럼에 배치되는지 확인
4. 다른 파일(model2~8)의 `formula-box` 블록은 영향 없음 — 변경 없음
