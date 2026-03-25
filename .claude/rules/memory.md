# Memory 디렉토리 규칙

## 📍 위치
- **Location**: `./docs/memory/`
- **Language**: Korean

## 🎯 목적
현재 진행 중인 세션의 작업 내용 및 컨텍스트 저장

## ✅ 올바른 예시
- ✅ `./docs/memory/current-session.md`
- ✅ `./docs/memory/active-context.md`
- ✅ `./docs/memory/working-notes.md`

## ❌ 잘못된 예시
- ❌ `./memory.md` (루트 금지)
- ❌ `./docs/current-session.md` (memory 폴더 누락)
- ❌ `./memory/notes.md` (docs 폴더 누락)

## 📋 규칙

1. **실시간 업데이트**: 현재 세션의 대화 내용과 작업 상태 기록
2. **파일 명명**: `current-session.md` 또는 `{작업명}-session.md`
3. **세션 종료 시**: `./docs/history/YYYY-MM-DD-HHMM-작업명.md`로 이동
   - 예: `current-session.md` → `2024-03-17-1430-login-feature.md`

## 📝 포함 내용
- 작업 목표 및 진행 상황
- 주요 결정 사항
- 발생한 이슈 및 해결 방법
- 다음 단계
