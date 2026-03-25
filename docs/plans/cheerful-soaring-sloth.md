# 네비게이션 개선 계획: 모델 버튼 추가 & 메뉴명 변경

## Context

상단 네비게이션 바에 빈 공간이 있는데, 여기에 모델1~모델9 빠른 접근 버튼을 추가하고
"모델 목록" 메뉴명을 "모델 개요"로 변경하는 작업.

---

## 변경 요약

| 항목 | 현재 | 변경 후 |
|------|------|---------|
| 메뉴명 | 모델 목록 | 모델 개요 |
| 네비게이션 추가 요소 | 없음 | 모델1~모델9 버튼 (구분선 포함) |

---

## 영향 받는 파일

| 파일 | 경로 |
|------|------|
| 프로젝트 개요 | `docs/expert_html/index.html` |
| 솔루션 상세 | `docs/expert_html/ax-solution-detail.html` |
| 모델 개요(목록) | `docs/expert_html/model_descriptions/index.html` |
| 모델 상세 1~9 | `docs/expert_html/model_descriptions/model1.html` ~ `model9.html` |
| 공통 스타일 | `docs/expert_html/assets/style.css` |

---

## 구현 상세

### 1. CSS 추가 (`assets/style.css`)

기존 `nav.site-nav a.active` 이후에 아래 스타일 추가:

```css
/* 네비게이션 구분선 */
.nav-divider {
  width: 1px;
  height: 20px;
  background: #4a6174;
  margin: 0 8px;
  flex-shrink: 0;
}

/* 모델 빠른 접근 버튼 */
nav.site-nav a.model-btn {
  color: #95a5a6;
  padding: 6px 9px;
  font-size: 11px;
  border: 1px solid #3d5166;
  border-radius: 4px;
  margin: 0 1px;
  white-space: nowrap;
}

nav.site-nav a.model-btn:hover {
  color: #fff;
  background: rgba(255,255,255,0.1);
  border-color: #6b8fa8;
}

nav.site-nav a.model-btn.active {
  color: var(--accent);
  border-color: var(--accent);
  background: rgba(243,156,18,0.1);
  font-weight: 600;
}
```

---

### 2. 루트 레벨 페이지 nav 변경

**대상**: `index.html` (줄 25~30), `ax-solution-detail.html` (줄 161~165)

**현재:**
```html
<nav class="site-nav">
  <span class="brand">공공AX</span>
  <a href="index.html" class="active">프로젝트 개요</a>
  <a href="ax-solution-detail.html">솔루션 상세</a>
  <a href="model_descriptions/index.html">모델 목록</a>
</nav>
```

**변경 후:**
```html
<nav class="site-nav">
  <span class="brand">공공AX</span>
  <a href="index.html" class="active">프로젝트 개요</a>
  <a href="ax-solution-detail.html">솔루션 상세</a>
  <a href="model_descriptions/index.html">모델 개요</a>
  <div class="nav-divider"></div>
  <a href="model_descriptions/model1.html" class="model-btn">모델1</a>
  <a href="model_descriptions/model2.html" class="model-btn">모델2</a>
  <a href="model_descriptions/model3.html" class="model-btn">모델3</a>
  <a href="model_descriptions/model4.html" class="model-btn">모델4</a>
  <a href="model_descriptions/model5.html" class="model-btn">모델5</a>
  <a href="model_descriptions/model6.html" class="model-btn">모델6</a>
  <a href="model_descriptions/model7.html" class="model-btn">모델7</a>
  <a href="model_descriptions/model8.html" class="model-btn">모델8</a>
  <a href="model_descriptions/model9.html" class="model-btn">모델9</a>
</nav>
```

> `index.html`은 `프로젝트 개요`에 `class="active"`, `ax-solution-detail.html`은 `솔루션 상세`에 `class="active"` 적용

---

### 3. `model_descriptions/index.html` nav 변경

**현재:**
```html
<nav class="site-nav">
  <a href="../index.html" class="brand">공공AX 프로젝트</a>
  <a href="../index.html">홈</a>
  <a href="../ax-solution-detail.html">솔루션 상세</a>
  <a href="index.html" class="active">모델 목록</a>
</nav>
```

**변경 후:**
```html
<nav class="site-nav">
  <a href="../index.html" class="brand">공공AX 프로젝트</a>
  <a href="../index.html">홈</a>
  <a href="../ax-solution-detail.html">솔루션 상세</a>
  <a href="index.html" class="active">모델 개요</a>
  <div class="nav-divider"></div>
  <a href="model1.html" class="model-btn">모델1</a>
  ...
  <a href="model9.html" class="model-btn">모델9</a>
</nav>
```

또한 breadcrumb의 "모델 목록" → "모델 개요" 변경

---

### 4. `model_descriptions/model1.html` ~ `model9.html` nav 변경

각 모델 페이지에서 현재 모델 버튼에 `class="model-btn active"` 적용.

예: `model1.html`
```html
<nav class="site-nav">
  <a href="../index.html" class="brand">공공AX 프로젝트</a>
  <a href="../index.html">홈</a>
  <a href="../ax-solution-detail.html">솔루션 상세</a>
  <a href="index.html">모델 개요</a>
  <div class="nav-divider"></div>
  <a href="model1.html" class="model-btn active">모델1</a>  <!-- active -->
  <a href="model2.html" class="model-btn">모델2</a>
  ...
  <a href="model9.html" class="model-btn">모델9</a>
</nav>
```

또한 breadcrumb의 "모델 목록" → "모델 개요" 변경

---

## 검증 방법

1. 브라우저에서 `docs/expert_html/index.html` 열기
2. 네비게이션 바에 모델1~모델9 버튼이 표시되는지 확인
3. "모델 목록" → "모델 개요"로 텍스트 변경 확인
4. 각 모델 버튼 클릭 시 해당 모델 페이지로 이동 확인
5. 모델 상세 페이지에서 해당 모델 버튼이 활성화(주황 테두리) 되는지 확인
6. 모바일 화면(768px 이하)에서 레이아웃 깨짐 없는지 확인
