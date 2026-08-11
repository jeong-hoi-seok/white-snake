# AGENTS.md

이 프로젝트의 모든 에이전트는 공통 위키를 참조해 작업한다.

- `./frontend-wiki/20_wiki/index.md`를 먼저 읽는다.
- index를 읽은 뒤 `./frontend-wiki/20_wiki/conventions/`와
  `./frontend-wiki/20_wiki/operations/` 문서를 선행 학습한다.
- 연동되지 않았으면 `./frontend-wiki/20_wiki/operations/agent-instruction-guide.md`의
  위키 연동 절차부터 따른다.
- 모든 답변과 프로젝트 문서는 한국어로 작성한다.

## git 규칙

보호 브랜치에 직접 커밋하거나 push하지 않는다. 현재 브랜치 트랙은
`./frontend-wiki/20_wiki/operations/branch-strategy.md`로 판별하고, 변경은 작업 브랜치에서
MR 또는 PR로 반영한다.

## 작업 기록

작업 완료 후 `./frontend-wiki/20_wiki/operations/project-wiki-guide.md`를 따라
`docs/worklog.md`에 작업 내용과 이유를 기록한다. 프로젝트 위키가 아직 없으면 먼저 사용자에게
생성 여부를 확인한다.

## MR / PR

MR 또는 PR 작성 전 `./frontend-wiki/20_wiki/operations/mr-pr-guide.md`를 읽고 따른다.

## 도구와 환경

- Node.js 24와 pnpm을 사용한다.
- 라이브러리 문서는 Context7을 우선 사용한다.
- 데스크톱 앱은 Tauri 2, React, TypeScript 기반으로 개발한다.
