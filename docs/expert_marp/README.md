# 공공AX 프로젝트 — Marp 슬라이드 모음

> 공공AX 사업계획서(9개 AI 모델)를 전문가 대상 발표용 Marp 슬라이드로 변환한 파일 모음입니다.
> 원본 문서: [`/docs/expert/`](../expert/)

---

## Marp 슬라이드 렌더링 방법

### VS Code + Marp 확장 (권장)

1. VS Code 마켓플레이스에서 **Marp for VS Code** 확장 설치
2. `.md` 파일 열기
3. 우측 상단 **Marp 미리보기 버튼** 클릭 또는 `Ctrl+Shift+V`
4. 내보내기: 명령 팔레트(`Ctrl+Shift+P`) → `Marp: Export Slide Deck`
   - PDF, HTML, PPTX 형식 지원

### Marp CLI

```bash
# 설치
npm install -g @marp-team/marp-cli

# HTML 슬라이드 생성
marp ax_meta_overview.md -o ax_meta_overview.html

# PDF 생성
marp ax_meta_overview.md --pdf -o ax_meta_overview.pdf

# 전체 디렉토리 일괄 변환
marp --html **/*.md
```

---

## 파일 구조

| 파일 | 슬라이드 수 | 핵심 내용 | 대상 독자 |
|------|:-----------:|-----------|-----------|
| [`ax_meta_overview.md`](ax_meta_overview.md) | 8 | 프로젝트 전체 개요, 배경, 목표, 9개 모델 한눈에 보기 | 의사결정자, 개요 파악 |
| [`ax_solution_detail.md`](ax_solution_detail.md) | 14 | 솔루션 구조, 9개 모델 상세, 기술 스택, 기대 효과 | 기술 검토자, PM |
| [`model_descriptions/model_index.md`](model_descriptions/model_index.md) | 9 | 9개 AI 모델 기술 인덱스, 입력/출력/알고리즘 요약 | 개발자, 기술 전문가 |
| [`model_descriptions/model1-상권입지경쟁력분석.md`](model_descriptions/model1-상권입지경쟁력분석.md) | 9 | 상권 입지 경쟁력 분석 모델 상세 (어니스트에이아이) | 개발자, 데이터 과학자 |
| [`model_descriptions/model2-수요예측.md`](model_descriptions/model2-수요예측.md) | 8 | 매출 수요 예측 모델 상세 (어니스트에이아이) | 개발자, 데이터 과학자 |
| [`model_descriptions/model3-고객특성분석.md`](model_descriptions/model3-고객특성분석.md) | 8 | 고객 특성 분석 모델 상세 (핀다) | 개발자, 데이터 과학자 |
| [`model_descriptions/model4-배달최적화.md`](model_descriptions/model4-배달최적화.md) | 7 | 배달 최적화 모델 상세 (핀다) | 개발자, 데이터 과학자 |
| [`model_descriptions/model5-메뉴트렌드.md`](model_descriptions/model5-메뉴트렌드.md) | 8 | 메뉴 트렌드 분석 모델 상세 (핀다) | 개발자, 데이터 과학자 |
| [`model_descriptions/model6-생존예측.md`](model_descriptions/model6-생존예측.md) | 9 | 생존 예측 (폐업 리스크) 모델 상세 (어니스트에이아이) | 개발자, 데이터 과학자 |
| [`model_descriptions/model7-재무진단.md`](model_descriptions/model7-재무진단.md) | 9 | 재무 진단 모델 상세 (핀다) | 개발자, 데이터 과학자 |
| [`model_descriptions/model8-경영상태진단.md`](model_descriptions/model8-경영상태진단.md) | 8 | 경영 상태 진단 모델 상세 (핀다) | 개발자, 데이터 과학자 |
| [`model_descriptions/model9-경영전략추천.md`](model_descriptions/model9-경영전략추천.md) | 9 | 경영 전략 추천 통합 모델 상세 (핀다) | 개발자, 데이터 과학자 |

---

## 구조 다이어그램

### 1. 디렉토리 계층 구조

```mermaid
flowchart TD
    ROOT["📁 expert_marp/"]
    META["ax_meta_overview.md<br/>8슬라이드"]
    DETAIL["ax_solution_detail.md<br/>14슬라이드"]
    MODELS["📁 model_descriptions/"]
    INDEX["model_index.md<br/>9슬라이드"]
    M1["model1<br/>상권입지경쟁력분석"]
    M2["model2<br/>수요예측"]
    M3["model3<br/>고객특성분석"]
    M4["model4<br/>배달최적화"]
    M5["model5<br/>메뉴트렌드"]
    M6["model6<br/>생존예측"]
    M7["model7<br/>재무진단"]
    M8["model8<br/>경영상태진단"]
    M9["model9<br/>경영전략추천"]

    ROOT --> META
    ROOT --> DETAIL
    ROOT --> MODELS
    MODELS --> INDEX
    MODELS --> M1
    MODELS --> M2
    MODELS --> M3
    MODELS --> M4
    MODELS --> M5
    MODELS --> M6
    MODELS --> M7
    MODELS --> M8
    MODELS --> M9

    style ROOT fill:#dbeafe,stroke:#3b82f6,stroke-width:2px
    style MODELS fill:#dbeafe,stroke:#3b82f6,stroke-width:2px
    style META fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    style DETAIL fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    style INDEX fill:#fef9c3,stroke:#ca8a04,stroke-width:2px
```

### 2. 콘텐츠 흐름 및 담당사별 모델

```mermaid
flowchart TD
    META["ax_meta_overview<br/>전체 개요 · 8슬라이드"]
    DETAIL["ax_solution_detail<br/>솔루션 상세 · 14슬라이드"]
    INDEX["model_index<br/>9개 모델 인덱스 · 9슬라이드"]

    META -->|"심화 이해"| DETAIL
    DETAIL -->|"모델 참조"| INDEX

    subgraph HONEST["어니스트에이아이"]
        M1["model1<br/>상권입지경쟁력분석 · 9슬"]
        M2["model2<br/>수요예측 · 8슬"]
        M6["model6<br/>생존예측 · 9슬"]
    end

    subgraph FINDA["핀다"]
        M3["model3<br/>고객특성분석 · 8슬"]
        M4["model4<br/>배달최적화 · 7슬"]
        M5["model5<br/>메뉴트렌드 · 8슬"]
        M7["model7<br/>재무진단 · 9슬"]
        M8["model8<br/>경영상태진단 · 8슬"]
        M9["model9<br/>경영전략추천 · 9슬"]
    end

    INDEX --> M1
    INDEX --> M2
    INDEX --> M6
    INDEX --> M3
    INDEX --> M4
    INDEX --> M5
    INDEX --> M7
    INDEX --> M8
    INDEX --> M9
```

---

## 읽기 순서 추천

### 처음 보는 분 (전체 개요 파악)
```
1. ax_meta_overview.md                        ← 프로젝트 전체 그림 파악
2. ax_solution_detail.md                      ← 솔루션 구조와 모델 전반 이해
3. model_descriptions/model_index.md          ← 9개 모델 기술 요약 인덱스
```

### 특정 모델 담당 개발자
```
1. ax_meta_overview.md                        ← 전체 맥락 파악 (필수)
2. model_descriptions/model_index.md          ← 전체 모델 위치 파악
3. model_descriptions/model[N]-[이름].md      ← 담당 모델 상세
```

### 발표 준비
```
1. ax_meta_overview.md         ← 오프닝 슬라이드 (경영진/기획자 대상)
2. ax_solution_detail.md       ← 기술 발표 슬라이드 (기술 검토 회의)
3. model_descriptions/*.md     ← 모델별 딥다이브 (전문가 세미나)
```

---

## 원본 문서 참조

이 슬라이드들은 [`/docs/expert/`](../expert/) 디렉토리의 전문가용 Markdown 문서를 기반으로 생성되었습니다.

| 슬라이드 파일 | 원본 문서 |
|--------------|-----------|
| `ax_meta_overview.md` | [`/docs/expert/ax_meta_overview.md`](../expert/ax_meta_overview.md) |
| `ax_solution_detail.md` | [`/docs/expert/ax_solution_detail.md`](../expert/ax_solution_detail.md) |
| `model_descriptions/model_index.md` | [`/docs/expert/model_descriptions/model_index.md`](../expert/model_descriptions/model_index.md) |
| `model_descriptions/model[1-9]-*.md` | [`/docs/expert/model_descriptions/`](../expert/model_descriptions/) |

---

*생성일: 2026-03-23*
