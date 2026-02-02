---
name: audit-claude-md
description: 프로젝트의 CLAUDE.md 파일을 검사하고 개선점을 제안합니다
---

# CLAUDE.md 감사

프로젝트의 CLAUDE.md 파일을 분석하고 품질을 평가합니다.

## 워크플로우

1. CLAUDE.md 파일 찾기
   ```bash
   find . -name "CLAUDE.md" -type f
   ```

2. 각 파일 분석:
   - 필수 섹션 존재 여부
   - 내용의 명확성
   - 최신 상태 여부
   - 프로젝트 구조 반영

3. 품질 평가 기준:
   - **필수 섹션**: 프로젝트 설명, 개발 명령어, 테스트 방법
   - **권장 섹션**: 아키텍처, 코딩 컨벤션, 의존성
   - **선택 섹션**: 트러블슈팅, FAQ

4. 개선 제안 제공

## 평가 항목

| 항목 | 설명 |
|------|------|
| 완전성 | 필수 섹션 포함 여부 |
| 명확성 | 지침의 명확함 |
| 최신성 | 현재 코드베이스 반영 |
| 유용성 | 실제 개발에 도움 여부 |

## 출력 형식

```markdown
## CLAUDE.md Audit Report

### Files Found
- ./CLAUDE.md (root)
- ./packages/core/CLAUDE.md

### Quality Score: 7/10

### Missing Sections
- [ ] 테스트 실행 방법
- [ ] 환경 변수 설정

### Recommendations
1. 테스트 명령어 추가
2. ...
```
