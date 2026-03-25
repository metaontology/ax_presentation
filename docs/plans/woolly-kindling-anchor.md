# 계획: expert_marp README.md 생성

## Context

`/docs/expert_marp/` 디렉토리에 12개 Marp 슬라이드 파일이 생성되어 있으나,
디렉토리 진입 시 전체 구조·사용 방법·각 파일의 용도를 한눈에 파악할 수 있는
안내 문서가 없다.
방금 생성된 결과물의 구조 설명을 README.md로 정리하여 디렉토리 자체가
자기 설명적(self-documenting)이 되도록 한다.

## 작업 내용

**생성 파일**: `/workspace/lab/ax_presentation/docs/expert_marp/README.md`

## README.md 포함 내용

1. **목적**: 이 디렉토리가 무엇인지 한 줄 설명
2. **Marp 사용 방법**: VS Code + Marp 확장 또는 CLI로 슬라이드 렌더링하는 방법
3. **파일 구조 표**: 각 파일의 슬라이드 수, 핵심 내용, 대상 독자
4. **읽기 순서 추천**: 처음 보는 사람이 어떤 순서로 읽으면 좋은지 안내
5. **원본 문서 참조**: `/docs/expert/` 원본 문서 링크

## 파일 구조 (작성 기준)

```
/docs/expert_marp/
├── README.md                    ← 이번에 생성
├── ax_meta_overview.md          (8슬라이드) 프로젝트 전체 개요
├── ax_solution_detail.md        (14슬라이드) 9개 모델 구조 상세
└── model_descriptions/
    ├── model_index.md            (9슬라이드) 9개 모델 기술 인덱스
    ├── model1-상권입지경쟁력분석.md  (9슬라이드)
    ├── model2-수요예측.md            (8슬라이드)
    ├── model3-고객특성분석.md        (8슬라이드)
    ├── model4-배달최적화.md          (7슬라이드)
    ├── model5-메뉴트렌드.md          (8슬라이드)
    ├── model6-생존예측.md            (9슬라이드)
    ├── model7-재무진단.md            (9슬라이드)
    ├── model8-경영상태진단.md        (8슬라이드)
    └── model9-경영전략추천.md        (9슬라이드)
```

## 검증

- 파일이 `/docs/expert_marp/README.md` 경로에 생성되었는지 확인
- Markdown 링크가 실제 파일 경로와 일치하는지 확인
