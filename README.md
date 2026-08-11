# White Snake

공통 위키를 브라우징·검색하고, 연결된 프로젝트를 관리하며, 위키 문서를 근거로 에이전트에게 질문하는 macOS 데스크톱 앱입니다. [Orca](https://github.com/stablyai/orca)를 포크해 Wiki 모듈을 얹는 방식으로 만듭니다.

## 제품 방향

- 위키 허브: `~/frontend-wiki` 공통 위키를 앱 안에서 읽고 검색합니다. 문서는 읽기 전용으로 다루고 편집은 외부 에디터에 맡깁니다.
- 프로젝트 연동: 위키를 심볼릭링크로 참조하는 프로젝트를 등록해 링크 상태를 확인하고, 신규 프로젝트에는 링크·gitignore·AGENTS.md 셋업을 대신합니다.
- 통합 검색: 위키와 연결 프로젝트의 docs를 한 번에 검색합니다.
- 에이전트 질문: Orca가 내장한 CLI 에이전트 실행으로 위키 문서를 근거로 한 질문·답변 세션을 시작합니다.
- Local-first: 파일시스템이 진실 원천입니다. DB와 인덱스를 두지 않습니다.

## 상태

설계 완료, 구현 전입니다.

- 설계 스펙: [docs/superpowers/specs/2026-08-11-white-snake-design.md](docs/superpowers/specs/2026-08-11-white-snake-design.md)
- 구현 계획: [docs/superpowers/plans/2026-08-11-white-snake-implementation.md](docs/superpowers/plans/2026-08-11-white-snake-implementation.md)
- 작업 기록: [docs/worklog.md](docs/worklog.md)

## 기술 스택

Orca 포크에서 상속합니다.

- Electron 43
- React 19
- TypeScript
- pnpm
- shadcn/ui, Base UI 기준
