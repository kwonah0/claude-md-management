---
name: init-claude-md
description: 프로젝트에 맞는 CLAUDE.md 파일을 생성합니다
---

# CLAUDE.md 초기화

현재 프로젝트를 분석하여 적절한 CLAUDE.md 파일을 생성합니다.

## 워크플로우

1. 프로젝트 분석:
   - package.json, pyproject.toml 등 설정 파일 확인
   - 디렉토리 구조 파악
   - 기존 README.md 참조

2. 프로젝트 유형 감지:
   - Node.js / TypeScript
   - Python
   - Go
   - Rust
   - 기타

3. CLAUDE.md 템플릿 생성:
   - 프로젝트 설명
   - 개발 환경 설정
   - 주요 명령어
   - 테스트 방법
   - 코딩 컨벤션

4. 사용자 확인 후 파일 생성

## 템플릿 구조

```markdown
# CLAUDE.md

## Project Overview
[프로젝트 설명]

## Development Setup
[환경 설정 방법]

## Commands
[주요 명령어]

## Testing
[테스트 실행 방법]

## Architecture
[아키텍처 개요]

## Conventions
[코딩 컨벤션]
```

## 주의사항

- 기존 CLAUDE.md가 있으면 덮어쓰기 전 확인
- 프로젝트별 특수 설정 반영
