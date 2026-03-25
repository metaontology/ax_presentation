# init_project_rules 재실행 여부

## Context

`shrimp-rules.md`에 "비중 개념 구분 (필수 준수)" 섹션이 추가되었다.
Shrimp Task Manager의 `init_project_rules`는 `shrimp-rules.md`를 읽어 태스크 관리자의 내부 컨텍스트에 등록한다.
파일이 변경되었으므로, 변경된 규칙을 태스크 관리자에 반영하려면 재실행이 필요하다.

## 결론: 재실행 필요

### 이유

1. `init_project_rules`는 `shrimp-rules.md` 내용을 Shrimp Task Manager 내부에 로드/캐시한다
2. 이전에 로드된 규칙에는 새로 추가한 "비중 개념 구분" 섹션이 없다
3. 재실행하지 않으면 H03~H12 태스크 실행 시 에이전트가 새 규칙을 인지하지 못할 수 있다

### 실행할 작업

- `mcp__shrimp-task-manager__init_project_rules` 도구 재실행
  - 대상 파일: `/workspace/lab/ax_presentation/shrimp-rules.md`
  - 효과: 추가된 "비중 개념 구분 (필수 준수)" 규칙이 태스크 컨텍스트에 반영됨

## 참고

- 수정된 파일: `/workspace/lab/ax_presentation/shrimp-rules.md`
- 추가된 내용: 평가비중(20:10:10:5:5:10:20:5:5) vs 핵심모델 중요도 가중치(30:40:30) 구분 규칙
