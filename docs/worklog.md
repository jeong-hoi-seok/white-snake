---
id: log-worklog
title: White Snake 작업 기록
aliases: [White Snake 작업 기록]
type: log
status: active
created_at: 2026-08-11
created_by: 정회석
updated_at: 2026-08-11
updated_by: 정회석
audit_log:
  - action: created
    at: 2026-08-11
    by: 정회석
    note: '프로젝트 초기 설정 기록'
tags: [white-snake, project, worklog]
stack: app
scope: project-worklog
relations:
  - id: operation-project-wiki-guide
    label: depends-on
---

# 작업 기록

코드만으로 알기 어려운 결정과 작업 이유를 최신순으로 남긴다.

## 날짜별 로그

- **2026-08-11** (정회석) — 방향 전환: Tauri 2 자체 개발 부트스트랩을 폐기하고 Orca(stablyai/orca, MIT) 포크 기반으로 재설계. Orca가 CLI 에이전트 실행을 내장해 AI 연동을 새로 만들 필요가 없고, Cursor·VSCode 관계처럼 위키 기능만 얹는 구조가 유지비 대비 유리하다고 판단. 기존 Tauri 코드 삭제, 설계 스펙과 구현 계획을 docs/superpowers/에 작성·승인. UI 컴포넌트는 shadcn/ui Base UI 기준으로 결정. 구현은 미착수. version 0.1.0.
