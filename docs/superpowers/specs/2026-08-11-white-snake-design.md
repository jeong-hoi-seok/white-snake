# White Snake 설계 스펙

- 작성일: 2026-08-11
- 작성자: 정회석
- 상태: 설계 승인 완료, 구현 계획 작성 전

## 1. 개요

White Snake는 [Orca](https://github.com/stablyai/orca)를 포크해 만드는 위키 허브 데스크톱 앱이다. Cursor가 VSCode를 포크해 AI 기능을 얹었듯, White Snake는 Orca에 공통 위키 기능을 얹는다.

해결하는 문제:

- 공통 위키와 그것을 심볼릭링크로 참조하는 프로젝트들이 흩어져 있어 한눈에 보기 어렵다.
- 위키와 각 프로젝트 docs를 가로지르는 검색 수단이 없다.
- 새 프로젝트에 위키를 연동하는 셋업이 수동이라 누락이 잦다. 심볼릭링크, gitignore, AGENTS.md 생성이 전부 손작업이다.
- 위키 내용을 근거로 AI에게 질문하는 흐름이 끊겨 있다.

핵심 결정:

- **Orca 포크.** 라이선스는 MIT라 포크에 제약이 없다. AI는 Orca가 이미 내장한 CLI 에이전트 실행을 그대로 쓴다. Claude Code 같은 에이전트를 앱 안에서 돌릴 수 있으므로 채팅 UI를 새로 만들지 않는다.
- **DB와 인덱스 없음.** 파일시스템이 진실 원천이다. 검색 대상이 마크다운 수십 MB 규모라 온디맨드 스캔과 메모리 캐시로 충분하다. 인덱스는 그 규모를 넘을 때 도입한다.
- **읽기 전용.** 위키와 프로젝트 문서를 앱이 수정하지 않는다. 쓰기는 프로젝트 셋업 기능에만 허용한다.
- **git은 시스템 바이너리 호출.** 사용자 credential을 그대로 쓰고 앱은 인증 정보에 관여하지 않는다.

## 2. 아키텍처

```
white-snake = stablyai/orca 포크
├─ upstream 원격: stablyai/orca, 특정 release tag에 고정
├─ Orca 원본 기능: 에이전트 실행·worktree·터미널·diff 리뷰 → 그대로 유지
│
└─ 추가: Wiki 모듈, 신규 폴더에 격리
   ├─ 렌더러(React 19): Wiki 패널
   │   ├ 위키 브라우저: 읽기 전용 마크다운 뷰어 + wikilink 이동
   │   ├ 통합 검색: 위키 + 연결 프로젝트 docs
   │   ├ 프로젝트 목록: 레지스트리 + 상태 배지
   │   ├ 셋업 마법사: preview → run
   │   └ 위키 설정
   └─ main process(TS): wiki 서비스
       ├ config / registry / search / wiki(read·sync) / setup / ai
       └ IPC는 Orca의 기존 preload bridge 패턴을 따름
```

스택은 Orca를 상속한다: Electron 43, React 19, TypeScript, pnpm workspace, electron-vite.

### 포크 운영 원칙

1. **tag 고정.** 최신 main을 추적하지 않고 안정 release tag에서 분기한다.
2. **수정 격리.** 우리 코드는 신규 폴더에 몰아 넣는다. Orca 원본 파일은 패널 등록, IPC 등록, 브랜딩 같은 진입점만 최소로 수정한다. upstream 업데이트 시 충돌을 진입점 몇 곳으로 제한하기 위해서다.
3. **업데이트는 수동.** 필요할 때 `git merge <새 tag>`로 올린다.
4. **브랜딩 교체.** 앱 이름, identifier, 아이콘을 White Snake로 바꾸고 Orca 저작권의 MIT 라이선스 고지를 유지한다.

### AI 통합

Orca의 에이전트 세션 실행을 그대로 사용한다. White Snake가 추가하는 것은 위키 컨텍스트를 세션에 주입하는 연결부뿐이다.

- 문서를 보다가 질문: 선택한 문서 경로와 질문을 프롬프트로 조립해 새 에이전트 세션을 시작한다.
- 질문에서 시작: 로컬 검색 상위 결과의 경로를 프롬프트에 첨부한다. 에이전트가 로컬 파일을 직접 읽으므로 내용은 복사하지 않는다.

Orca 내부 세션 생성 API에 의존하는 유일한 지점이므로 어댑터 한 겹으로 격리한다. 정확한 시그니처는 구현 계획의 코드베이스 조사 항목이다.

## 3. 데이터 모델

저장 위치는 Electron userData 디렉토리의 `wiki-config.json`이다. Orca 자체 설정과 파일을 분리해 스키마 충돌을 피한다. 정확한 경로 컨벤션은 코드베이스 조사에서 확정한다.

```jsonc
{
  "version": 1,
  "wiki": {
    "repoUrl": "https://github.com/jeong-hoi-seok/my-develop-wiki.git",
    "localPath": "~/frontend-wiki",
    "linkName": "frontend-wiki"
  },
  "ai": {
    "defaultAgent": null // 위키 질문에 쓸 기본 에이전트. null이면 Orca 기본값
  },
  "projects": [
    {
      "id": "uuid-v4",
      "name": "white-snake",
      "path": "/Users/hoi-seok/project/white-snake",
      "registeredAt": "2026-08-11T00:00:00Z"
    }
  ]
}
```

원칙:

- **파생 가능한 상태는 저장하지 않는다.** 링크 유효성이나 docs 존재 여부를 저장하면 실제와 어긋나므로 실행 시 검증해 계산한다.
- 경로는 `~` 표기로 저장하고 로드 시 확장한다.
- 검색 캐시는 메모리에만 두고 앱 재시작 시 재구성한다.

프로젝트 상태 판정:

| 상태       | 판정                                                      |
| ---------- | --------------------------------------------------------- |
| `linked`   | 심볼릭링크 존재 + 타겟이 `wiki.localPath` + index.md 열림 |
| `broken`   | 링크가 있는데 타겟이 죽었거나 다른 곳을 가리킴            |
| `unlinked` | 등록됐는데 링크 없음                                      |
| `missing`  | 프로젝트 폴더 자체가 없음                                 |

## 4. IPC·서비스 인터페이스

채널명은 `wiki:` prefix로 네임스페이스를 격리한다. 응답은 전 채널 공통으로 `{ ok: true, data }` 또는 `{ ok: false, error: { code, message } }`.

### config

| 채널                 | 입력 → 출력          |
| -------------------- | -------------------- |
| `wiki:get-config`    | 없음 → WikiConfig    |
| `wiki:update-config` | Partial → WikiConfig |

### registry

| 채널                  | 입력 → 출력                             |
| --------------------- | --------------------------------------- |
| `wiki:list-projects`  | 없음 → ProjectWithStatus[]              |
| `wiki:add-project`    | path → Project. 존재 확인, 중복 거부    |
| `wiki:remove-project` | id → void. 레지스트리만 제거, 파일 무관 |

### wiki 문서

| 채널                | 입력 → 출력                                               |
| ------------------- | --------------------------------------------------------- |
| `wiki:status`       | 없음 → { installed, localPath, version, remoteAhead }     |
| `wiki:install`      | 없음 → 진행 이벤트 스트림. `git clone` 실행               |
| `wiki:sync`         | 없음 → { ok, message }. `git pull --ff-only`, 실패 시 중단 |
| `wiki:read-doc`     | path → { content, frontmatter }. 허용 루트 밖 경로는 거부 |
| `wiki:resolve-link` | 링크명 → 파일 경로. 파일명과 frontmatter aliases 매칭     |
| `wiki:tree`         | 없음 → 사이드바용 파일 트리                               |

### search

| 채널          | 입력 → 출력                              |
| ------------- | ---------------------------------------- |
| `wiki:search` | { query, scopes?, limit? } → SearchHit[] |

```ts
type SearchHit = {
  path: string; // 절대경로
  source: 'wiki' | 'project';
  projectName?: string;
  title: string; // frontmatter title 또는 파일명
  line: number;
  snippet: string; // 매칭 줄 ± 문맥, 하이라이트 오프셋 포함
  score: number;
};
```

### setup

| 채널                  | 입력 → 출력                             |
| --------------------- | --------------------------------------- |
| `wiki:preview-setup`  | projectPath → SetupPlan. 실행 전 계획표 |
| `wiki:run-setup`      | { projectPath, options } → SetupReport  |
| `wiki:verify-project` | projectPath → 체크리스트 리포트         |

### ai

| 채널             | 입력 → 출력                                             |
| ---------------- | ------------------------------------------------------- |
| `wiki:ask-agent` | { question, docPaths[], projectPath? } → 세션 시작 결과 |

- 질문과 문서 경로 목록으로 프롬프트를 조립해 Orca 내부 세션 생성 API를 호출하고 해당 세션으로 포커스를 옮긴다.
- projectPath가 있으면 그 프로젝트에서, 없으면 위키 루트에서 세션을 시작한다.
- 호출 실패 시 조립된 프롬프트를 클립보드에 복사하는 폴백을 제공한다.

### 기타

| 채널                  | 입력 → 출력                        |
| --------------------- | ---------------------------------- |
| `wiki:open-in-editor` | path → void. 외부 에디터 열기 위임 |

설계 결정: 쓰기 작업은 미리보기가 필수라 preview → run 2단계로 나눈다. read-doc은 경로 화이트리스트로 보호한다. 이벤트 스트림은 clone처럼 긴 작업에만 쓴다.

## 5. 검색 동작

### 코퍼스

1. 위키 루트: `20_wiki/`, `00_context/`, `10_raw/` 하위 `.md` 전부
2. 각 `linked` 프로젝트: `docs/**/*.md`, `AGENTS.md`, `CLAUDE.md`
3. 제외: `node_modules`, `.git`. 프로젝트 안 위키 심볼릭링크는 따라가지 않는다. 위키 쪽에서 이미 수집하므로 중복이 생긴다.

### 매칭

- 대소문자 무시 부분 문자열 매칭. 한국어는 형태소 분석 없이 이 방식이 가장 예측 가능하다.
- 다중 토큰은 공백으로 나눠 AND 매칭한다.
- 매칭 줄 앞뒤 문맥으로 snippet을 만들고 하이라이트 구간 오프셋을 포함한다.

### 랭킹

| 조건                           | 가중                            |
| ------------------------------ | ------------------------------- |
| frontmatter title·aliases 매칭 | 최상위                          |
| 헤딩 줄 매칭                   | 상위                            |
| 파일명 매칭                    | 상위                            |
| 본문 매칭 수                   | 비례 가산                       |
| 동점                           | 위키 > 프로젝트, 최근 수정 우선 |

### 캐시·UX

- main process 메모리에 `{ path → { mtime, content, frontmatter } }`를 유지한다. 검색 시 stat으로 mtime 변경분만 재파싱한다. 파일 워처는 두지 않는다. stat 스캔이 이 규모에서 충분히 빠르기 때문이다.
- 입력 디바운스 200ms, 이전 요청 취소.
- scope 필터: 위키만 / 프로젝트만 / 전체. 기본은 전체.
- 성능 가정: 코퍼스 수천 파일, 수십 MB까지 유효. 초과하면 `wiki:search` 인터페이스를 유지한 채 내부를 인덱스로 교체한다.

## 6. 셋업·설치 플로우

### 위키 설치, 온보딩

```
앱 시작 → wiki:status
  ├ localPath에 유효 위키 있음 → 통과
  ├ 없음 → 온보딩: repo URL·경로 확인 후 수정 가능 → git clone → index.md 검증
  │    └ 실패: git 미설치, 네트워크, 경로 점유 → 원인별 안내 후 중단
  └ 폴더는 있는데 위키 아님 → 덮어쓰기 금지, 경로 변경 요구
```

### 프로젝트 셋업 마법사, preview → run

preview가 계획표를 만들고 사용자가 항목별 on/off 후 실행한다.

| 항목              | 판정                                | 계획                                                          |
| ----------------- | ----------------------------------- | ------------------------------------------------------------- |
| 심볼릭링크        | 없음 / 유효 / broken                | 생성 / 스킵 / 확인 후 재생성                                   |
| `.gitignore`      | 링크명과 superpowers 산출물 등록 여부 | 누락분만 append                                                |
| `AGENTS.md`       | 존재 여부                           | 없으면 위키 템플릿으로 생성. 있으면 덮어쓰지 않고 스킵 후 알림 |
| `CLAUDE.md`       | 존재 여부                           | 없으면 `@AGENTS.md` 한 줄 생성. 있으면 스킵 후 알림            |
| `docs/worklog.md` | 존재 여부                           | 없으면 체크박스 기본 해제로 제안. 사용자 동의 필수             |

run은 항목을 순차 실행하고 각각 성공/스킵/실패를 기록한다. 각 항목은 독립적이고 멱등이라 실패해도 나머지를 진행한다. 완료 후 verify를 자동 실행한다.

verify 체크리스트: 링크 유효, index.md 열림, gitignore 등록, AGENTS와 CLAUDE 존재, worklog 존재. worklog는 정보성 항목이다.

안전 원칙:

- 기존 파일을 덮어쓰지 않는다. append와 신규 생성만 한다.
- preview에 없던 부수 효과를 만들지 않는다.
- 템플릿 원문은 위키 문서에서 읽는다. 앱에 하드코딩하면 위키 SSOT가 깨진다.

## 7. UI 구조

Orca UI에 Wiki 진입점 하나를 추가한다. 사이드바 아이콘이나 탭 중 Orca 내비게이션 패턴을 따르고, 정확한 훅 지점은 코드베이스 조사에서 정한다. 나머지 Orca 화면은 건드리지 않는다.

```
Wiki 패널
├─ 상단 바: 위키 버전 배지 · sync 버튼(remoteAhead면 강조) · 검색 입력
├─ 좌측 트리: 위키 폴더 구조 + 프로젝트 섹션(상태 배지)
├─ 본문 (라우팅)
│    ├ 문서 뷰어: 마크다운 렌더, frontmatter 접힌 메타 카드, wikilink 이동
│    │           액션: 에이전트에 질문 · 에디터에서 열기 · 경로 복사
│    ├ 검색 결과: 출처 배지·snippet 하이라이트, 다중 선택 → 선택 문서로 질문
│    ├ 프로젝트 상세: 상태·검증 리포트·셋업 마법사 진입
│    └ 셋업 마법사: 계획표 체크박스 → 실행 → 리포트
└─ 설정: Orca 설정 화면에 Wiki 섹션 추가. repoUrl·localPath·linkName·defaultAgent
```

- 위키 미설치면 Wiki 패널 첫 진입 시 온보딩을 표시한다.

### 컴포넌트 기준

- Wiki 패널의 UI 컴포넌트는 **shadcn/ui, Base UI 기준**으로 만든다. 2026년 7월부터 shadcn/ui의 기본 프리미티브가 Base UI라 신규 코드는 그 기본값을 따른다. shadcn은 코드를 복사해 소유하는 방식이라 Wiki 모듈 폴더 안에 격리되고, 런타임 의존성은 `@base-ui/react` 정도만 늘어난다.
- 색·타이포 토큰은 Orca 테마 변수에 연결해 flat 룩과 다크/라이트 전환을 Orca와 일치시킨다. 별도 디자인 시스템을 만들지 않는다.
- shadcn이 요구하는 Tailwind가 Orca에 있는지는 코드베이스 조사에서 확인한다. 없으면 Wiki 패널 스코프로 한정해 도입한다.
- 그 외 신규 의존성은 마크다운 렌더러 정도만 허용한다. Orca에 이미 있으면 그것을 재사용한다.

## 8. 에러 처리

### git

| 상황                              | 처리                                                 |
| --------------------------------- | ---------------------------------------------------- |
| git 미설치                        | 설치 안내 + 재시도. 앱이 git을 설치하지 않는다       |
| clone 실패                        | stderr 요약 표시, 만들다 만 폴더 정리                |
| `pull --ff-only` 실패             | 자동 해결 금지. 로컬 변경이 있으니 터미널에서 해결하라고 안내 |
| 위키가 git repo 아님, 수동 복사본 | sync 비활성 + 사유 표시. 읽기와 검색은 정상          |

### 파일시스템

| 상황                      | 처리                                                  |
| ------------------------- | ----------------------------------------------------- |
| 심볼릭링크 생성 권한 실패 | 실패 항목으로 리포트, 수동 명령어 복사 제공           |
| 프로젝트 폴더 삭제됨      | `missing` 배지, 목록 제거는 사용자 선택               |
| 열기 직전 파일 삭제       | 파일 없음 표시 + 캐시 제거                            |
| frontmatter 파싱 실패     | 본문은 렌더하고 메타 카드에 경고. 검색도 본문만으로 동작 |
| wikilink 대상 없음        | 링크 회색 처리 + 클릭 시 문서 없음 토스트             |

### AI 세션

| 상황                              | 처리                                                       |
| --------------------------------- | ---------------------------------------------------------- |
| upstream 업데이트로 세션 API 변경 | 어댑터 파일만 수정. 호출 실패 시 프롬프트 클립보드 복사 폴백 |
| defaultAgent CLI 미설치           | Orca 자체 에러 흐름에 위임                                 |

### 공통

- main process 예외는 렌더러 크래시로 전파하지 않는다.
- `wiki-config.json` 파싱 실패 시 `.bak` 백업 후 기본값을 재생성하고 사용자에게 알린다. 조용한 초기화는 금지.

## 9. 테스트·검증

원칙: 우리 모듈만 테스트한다. Orca 원본은 upstream을 신뢰한다.

| 레이어       | 방법                                                                                       |
| ------------ | ------------------------------------------------------------------------------------------ |
| main 서비스  | 유닛 테스트. 임시 디렉토리에 가짜 위키와 프로젝트 픽스처를 만들어 실제 파일시스템 대상 실행 |
| git 연동     | 로컬 bare repo 픽스처로 clone·pull·diverge 시나리오. 네트워크 불필요                       |
| 검색 랭킹    | 한국어·영어 혼합 픽스처로 가중치 회귀 테스트                                               |
| setup 멱등성 | run_setup 2회 실행 → 두 번째 전부 스킵 확인. 기존 AGENTS.md 보존 확인                      |
| IPC 계약     | 렌더러와 main이 공유 타입 파일을 import해 컴파일 타임에 검증                               |
| 렌더러       | 검색 결과와 셋업 계획표만 React Testing Library                                            |
| 포크 통합    | 수동 스모크 체크리스트. upstream merge 후 필수: 부팅·Wiki 패널·Orca 원본 기능·ask-agent    |

CI는 Orca의 기존 GitHub Actions를 상속하고 우리 테스트를 추가한다. lint와 typecheck는 Orca 설정을 따른다. 포크에서 lint 재설정은 diff를 오염시키므로 위키 ESLint 컨벤션과 충돌하면 Orca 설정이 우선한다.

## 10. 배포

- Orca 빌드 파이프라인으로 macOS DMG를 산출한다.
- 개발은 ad-hoc 서명. 정식 배포의 Developer ID 서명과 공증은 후속 과제.
- 앱 이름, identifier, 아이콘을 White Snake로 교체하고 Orca 저작권의 MIT 라이선스 고지를 포함한다.
- 자동 업데이트는 v1 범위 밖.

## 11. v1 성공 기준

1. 위키 미설치 머신에서 온보딩 → clone → 열람까지 통과한다.
2. 프로젝트 등록 → 셋업 → verify가 전부 통과한다.
3. 한국어 질의 검색이 위키와 프로젝트 docs에서 정확한 문서를 반환한다.
4. 검색 결과에서 에이전트 질문 → Claude Code 세션이 위키 문서를 근거로 답변한다.
5. Orca 원본 기능이 손상되지 않는다.

## 12. 구현 계획에서 확정할 조사 항목

1. Orca 코드베이스: 패널/탭 등록 지점, preload bridge IPC 패턴, 세션 생성 내부 API 시그니처, 설정 저장 컨벤션, 마크다운 렌더러 존재 여부, Tailwind 사용 여부와 shadcn/ui 도입 방식.
2. 포크 분기 기준 release tag 선정.
3. 브랜딩 교체 지점 목록: 이름, identifier, 아이콘, 업데이트 서버 비활성화.

## 13. 범위 밖

- 위키와 프로젝트 문서의 앱 내 편집
- 자동 pull, 파일 워처
- 검색 인덱스
- Windows와 Linux 빌드. macOS 우선
- 자동 업데이트
- Developer ID 서명과 공증. 후속 과제
