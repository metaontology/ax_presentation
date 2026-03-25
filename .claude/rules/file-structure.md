# 파일 구조 규칙

## ⚠️ 중요 규칙

### 🚫 금지 사항
- ❌ `./docs/` 루트에 직접 `.md` 파일 작성
- ❌ 프로젝트 루트에 `.md` 파일 작성 (README.md, CLAUDE.md 제외)
- ❌ 규칙에 명시되지 않은 위치에 문서 작성

### ✅ 허용 사항
- ✅ `./docs/plans/` - 계획 문서
- ✅ `./docs/dev/` - 개발 문서
- ✅ `./docs/memory/` - 현재 세션 메모리
- ✅ `./docs/history/` - 완료된 세션 기록

## 📋 파일 명명 규칙

### 일반 문서
- kebab-case 사용: `feature-implementation.md`
- 날짜 포함 시: `2024-03-17-feature-name.md`

### 소스 코드
- 프로젝트 컨벤션 준수 (camelCase, snake_case 등)
- 기능별 디렉토리 구조 유지

## 🔍 예시

### ✅ 올바른 구조
```
./docs/plans/phase-1-setup.md
./docs/dev/login-implementation.md
./docs/memory/current-session.md
./docs/history/2024-03-17-1430-login-feature.md
./src/auth/login.js
```

### ❌ 잘못된 구조
```
./plan.md                           # 루트 금지
./docs/login.md                     # docs 루트 금지
./memory.md                         # 루트 금지
./docs/history/2024-03-17.md        # 시간 누락
./docs/history/login-feature.md    # 날짜/시간 누락
```
