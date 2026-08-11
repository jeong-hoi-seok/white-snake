# White Snake 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Orca를 포크해 공통 위키 브라우징·검색·프로젝트 셋업·에이전트 질문 기능을 얹은 macOS 앱 White Snake를 만든다.

**Architecture:** stablyai/orca를 release tag에 고정해 포크하고, 우리 코드는 `src/wiki/` 폴더에 격리한다. main process에 파일시스템 기반 서비스(config·registry·git·wiki·search·setup·ai)를 두고, 렌더러에 Wiki 패널을 추가한다. Orca 원본 수정은 진입점 등록 몇 곳으로 제한한다.

**Tech Stack:** Electron 43, React 19, TypeScript, pnpm, electron-vite, vitest, shadcn/ui(Base UI), react-markdown. 스펙: `docs/superpowers/specs/2026-08-11-white-snake-design.md`

## Global Constraints

- Node 24, pnpm. 버전은 Orca 포크의 `package.json` 값을 그대로 따른다.
- 커밋 메시지는 `type(scope): 한국어 명사형` 형식. AI attribution 문구 금지.
- 보호 브랜치 직접 커밋 금지. 모든 작업은 작업 브랜치에서.
- 우리 코드는 `src/wiki/{main,renderer,shared}/`에 격리. Orca 원본 파일 수정은 진입점 등록만.
- IPC 응답은 전 채널 `{ ok: true, data }` 또는 `{ ok: false, error: { code, message } }`.
- 파일명은 kebab-case. 컴포넌트는 PascalCase export.
- DB·인덱스·파일 워처 금지. 위키·프로젝트 문서는 읽기 전용, 쓰기는 setup 서비스만.
- lint·typecheck·테스트 러너는 Orca 설정 상속. 새 lint 설정 도입 금지.
- **경로 매핑 규칙:** 이 계획의 `src/`는 Orca 렌더러 소스 루트, `src-main/`은 main process 소스 루트를 가리키는 표기다. Task 2 조사에서 실제 경로를 확정해 `docs/research/orca-codebase.md`의 "경로 매핑" 표에 기록하고, 이후 태스크는 그 표대로 치환해 적용한다.

---

### Task 1: Orca 포크 반입

**Files:**
- Modify: 저장소 git 설정 (remote 추가)
- Create: 없음 (upstream 코드 반입)

**Interfaces:**
- Produces: Orca 전체 코드가 이 저장소 작업 브랜치에 존재, `pnpm dev`로 부팅 가능한 상태.

- [ ] **Step 1: 작업 브랜치 생성**

```bash
git checkout -b feat/orca-fork
```

- [ ] **Step 2: upstream 등록·태그 조회**

```bash
git remote add upstream https://github.com/stablyai/orca.git
git fetch upstream --tags
git tag --sort=-creatordate | head -20
```

Expected: 태그 목록 출력. rc·beta·nightly를 뺀 최신 안정 태그를 하나 고른다. 이하 `<TAG>`로 표기.

- [ ] **Step 3: 태그 병합으로 반입**

기존 docs 커밋과 Orca 히스토리를 한 저장소에 합친다.

```bash
git merge <TAG> --allow-unrelated-histories -m "chore(fork): orca <TAG> 반입"
```

충돌 시 원칙: `README.md`는 우리 것 유지 후 Orca 안내를 하단에 붙임, `.gitignore`는 양쪽 합집합, 그 외 충돌은 Orca 쪽 채택.

- [ ] **Step 4: 부팅 검증**

```bash
pnpm install
pnpm dev
```

Expected: Orca 앱 창이 뜬다. 안 뜨면 Orca 저장소 README의 개발 실행 절차를 확인해 맞춘다.

- [ ] **Step 5: 테스트 러너 확인**

```bash
cat package.json | grep -A3 '"scripts"' && pnpm test 2>&1 | head -20
```

Expected: 테스트 스크립트 이름과 러너가 vitest인지 확인. 결과를 Task 2 조사 문서에 기록할 것.

- [ ] **Step 6: 커밋 확인**

```bash
git log --oneline -3
```

Expected: 병합 커밋 존재. push는 하지 않는다.

---

### Task 2: Orca 코드베이스 조사

**Files:**
- Create: `docs/research/orca-codebase.md`

**Interfaces:**
- Produces: 이후 모든 태스크가 참조하는 조사 문서. 아래 스키마의 모든 항목이 "확인된 실제 값"으로 채워져야 완료다.

- [ ] **Step 1: 조사 문서 뼈대 생성**

```markdown
# Orca 코드베이스 조사

- 기준 태그: <TAG>
- 조사일: YYYY-MM-DD

## 경로 매핑

| 계획 표기 | 실제 경로 |
| --- | --- |
| `src/` 렌더러 루트 | |
| `src-main/` main process 루트 | |
| preload 스크립트 | |

## IPC 패턴

- ipcMain 핸들러 등록 위치·방식:
- preload에서 렌더러로 노출하는 방식(contextBridge 키 이름):
- 채널 네이밍 컨벤션:
- 원본에서 발췌한 등록 예시 코드 1개:

## 내비게이션·패널 등록

- 사이드바/탭 정의 파일:
- 패널 화면 추가 시 수정해야 하는 파일 목록:
- 라우팅 방식:

## 세션 생성 API

- 새 에이전트 세션을 시작하는 main 쪽 함수·모듈:
- 시그니처, 파라미터와 리턴:
- 작업 디렉토리 지정 방법:
- 초기 프롬프트 전달 방법:
- 세션 화면으로 포커스 이동 방법:

## 설정 저장

- Orca 설정 파일 위치·포맷:
- userData 경로 획득 방식:

## 스타일링

- Tailwind 사용 여부·버전:
- 디자인 토큰(CSS 변수) 정의 위치:
- 다크/라이트 전환 방식:

## 기존 의존성 재사용 후보

- 마크다운 렌더러 유무와 패키지명:
- YAML 파서 유무와 패키지명:
- 테스트 러너·설정 파일:
```

- [ ] **Step 2: grep으로 각 항목 조사**

```bash
grep -rn "ipcMain.handle" --include="*.ts" -l | head
grep -rn "contextBridge" --include="*.ts" | head
grep -rn "tailwind" package.json */tailwind.config* 2>/dev/null
grep -rn "react-markdown\|remark\|marked" package.json
grep -rn "yaml" package.json
grep -rln "session" --include="*.ts" src-main/ | head -20
```

각 결과에서 실제 파일을 열어 읽고 문서의 해당 절을 채운다. 추측 기입 금지. 확인 못 한 항목은 "미확인"과 사유를 적고 사용자에게 보고한다.

- [ ] **Step 3: 세션 생성 API 실증**

조사한 함수를 dev 환경에서 직접 1회 호출해 세션이 생기는지 확인한다. 방법: 임시 디버그 코드로 앱 부팅 시 세션 생성 → 확인 후 임시 코드 제거.

- [ ] **Step 4: 커밋**

```bash
git add docs/research/orca-codebase.md
git commit -m "docs(research): orca 코드베이스 조사 결과 기록"
```

---

### Task 3: 공유 타입 정의

**Files:**
- Create: `src/wiki/shared/types.ts`
- Test: 별도 테스트 없음. 컴파일로 검증, 이후 태스크 전부가 소비자.

**Interfaces:**
- Produces: 아래 타입 전부. 렌더러와 main 양쪽에서 import한다.

- [ ] **Step 1: 타입 파일 작성**

```ts
// src/wiki/shared/types.ts
export type IpcOk<T> = { ok: true; data: T };
export type IpcErr = { ok: false; error: { code: string; message: string } };
export type IpcResult<T> = IpcOk<T> | IpcErr;

export type WikiSettings = {
  repoUrl: string;
  localPath: string; // '~' 표기 저장
  linkName: string;
};

export type AiSettings = { defaultAgent: string | null };

export type Project = {
  id: string;
  name: string;
  path: string;
  registeredAt: string; // ISO 8601
};

export type WikiConfig = {
  version: 1;
  wiki: WikiSettings;
  ai: AiSettings;
  projects: Project[];
};

export type ProjectStatus = 'linked' | 'broken' | 'unlinked' | 'missing';
export type ProjectWithStatus = Project & { status: ProjectStatus };

export type SearchScope = 'wiki' | 'projects';

export type SearchHit = {
  path: string;
  source: 'wiki' | 'project';
  projectName?: string;
  title: string;
  line: number;
  snippet: string;
  highlights: Array<{ start: number; end: number }>; // snippet 내 오프셋
  score: number;
};

export type WikiStatus = {
  installed: boolean;
  localPath: string; // 확장된 절대경로
  version: string | null;
  remoteAhead: boolean;
};

export type DocContent = {
  content: string;
  frontmatter: Record<string, unknown> | null;
};

export type TreeNode = {
  name: string;
  path: string;
  type: 'dir' | 'file';
  children?: TreeNode[];
};

export type SetupItemKey = 'symlink' | 'gitignore' | 'agents' | 'claude' | 'worklog';

export type SetupPlanItem = {
  key: SetupItemKey;
  action: 'create' | 'append' | 'recreate' | 'skip' | 'propose';
  reason: string;
  enabledByDefault: boolean;
};

export type SetupPlan = { projectPath: string; items: SetupPlanItem[] };

export type SetupReportItem = {
  key: SetupItemKey;
  state: 'done' | 'skipped' | 'failed';
  message?: string;
};

export type SetupReport = { projectPath: string; items: SetupReportItem[] };

export type VerifyCheck = {
  key: string;
  label: string;
  pass: boolean;
  info?: string;
};

export type AskAgentRequest = {
  question: string;
  docPaths: string[];
  projectPath?: string;
};
```

- [ ] **Step 2: 컴파일 확인·커밋**

```bash
pnpm typecheck
git add src/wiki/shared/types.ts
git commit -m "feat(wiki): 공유 타입 정의 추가"
```

---

### Task 4: config 서비스

**Files:**
- Create: `src-main/wiki/paths.ts`, `src-main/wiki/config-store.ts`
- Test: `src-main/wiki/config-store.test.ts`

**Interfaces:**
- Consumes: `WikiConfig` (Task 3)
- Produces:
  - `expandTilde(p: string): string`
  - `class ConfigStore { constructor(filePath: string); load(): WikiConfig; save(cfg: WikiConfig): void; update(patch: DeepPartial<WikiConfig>): WikiConfig }`
  - 기본값: repoUrl `https://github.com/jeong-hoi-seok/my-develop-wiki.git`, localPath `~/frontend-wiki`, linkName `frontend-wiki`, defaultAgent null, projects [].

- [ ] **Step 1: 실패하는 테스트 작성**

```ts
// src-main/wiki/config-store.test.ts
import { mkdtempSync, readFileSync, writeFileSync, existsSync } from 'node:fs';
import { tmpdir, homedir } from 'node:os';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import { ConfigStore } from './config-store';
import { expandTilde } from './paths';

const tmpFile = () => join(mkdtempSync(join(tmpdir(), 'ws-cfg-')), 'wiki-config.json');

describe('expandTilde', () => {
  it('~를 홈으로 확장한다', () => {
    expect(expandTilde('~/frontend-wiki')).toBe(join(homedir(), 'frontend-wiki'));
  });
  it('절대경로는 그대로 둔다', () => {
    expect(expandTilde('/tmp/x')).toBe('/tmp/x');
  });
});

describe('ConfigStore', () => {
  it('파일 없으면 기본값을 만들어 저장한다', () => {
    const f = tmpFile();
    const store = new ConfigStore(f);
    const cfg = store.load();
    expect(cfg.wiki.linkName).toBe('frontend-wiki');
    expect(cfg.projects).toEqual([]);
    expect(existsSync(f)).toBe(true);
  });

  it('update는 패치를 병합해 저장한다', () => {
    const store = new ConfigStore(tmpFile());
    store.load();
    const next = store.update({ wiki: { linkName: 'dev-wiki' } });
    expect(next.wiki.linkName).toBe('dev-wiki');
    expect(next.wiki.repoUrl).toContain('my-develop-wiki');
  });

  it('깨진 JSON이면 .bak 백업 후 기본값을 재생성한다', () => {
    const f = tmpFile();
    writeFileSync(f, '{broken');
    const store = new ConfigStore(f);
    const cfg = store.load();
    expect(cfg.version).toBe(1);
    expect(readFileSync(f + '.bak', 'utf8')).toBe('{broken');
  });
});
```

- [ ] **Step 2: 실패 확인**

Run: `pnpm vitest run src-main/wiki/config-store.test.ts`
Expected: FAIL, 모듈 없음.

- [ ] **Step 3: 구현**

```ts
// src-main/wiki/paths.ts
import { homedir } from 'node:os';
import { join } from 'node:path';

export function expandTilde(p: string): string {
  if (p === '~') return homedir();
  if (p.startsWith('~/')) return join(homedir(), p.slice(2));
  return p;
}
```

```ts
// src-main/wiki/config-store.ts
import { copyFileSync, existsSync, mkdirSync, readFileSync, writeFileSync } from 'node:fs';
import { dirname } from 'node:path';
import type { WikiConfig } from '../../src/wiki/shared/types';

const DEFAULT_CONFIG: WikiConfig = {
  version: 1,
  wiki: {
    repoUrl: 'https://github.com/jeong-hoi-seok/my-develop-wiki.git',
    localPath: '~/frontend-wiki',
    linkName: 'frontend-wiki',
  },
  ai: { defaultAgent: null },
  projects: [],
};

type DeepPartial<T> = { [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K] };

export class ConfigStore {
  private cache: WikiConfig | null = null;

  constructor(private filePath: string) {}

  load(): WikiConfig {
    if (this.cache) return this.cache;
    if (!existsSync(this.filePath)) {
      this.save(structuredClone(DEFAULT_CONFIG));
      return this.cache!;
    }
    try {
      this.cache = JSON.parse(readFileSync(this.filePath, 'utf8')) as WikiConfig;
    } catch {
      copyFileSync(this.filePath, this.filePath + '.bak');
      this.save(structuredClone(DEFAULT_CONFIG));
    }
    return this.cache!;
  }

  save(cfg: WikiConfig): void {
    mkdirSync(dirname(this.filePath), { recursive: true });
    writeFileSync(this.filePath, JSON.stringify(cfg, null, 2));
    this.cache = cfg;
  }

  update(patch: DeepPartial<WikiConfig>): WikiConfig {
    const cur = this.load();
    const next: WikiConfig = {
      ...cur,
      ...patch,
      wiki: { ...cur.wiki, ...patch.wiki },
      ai: { ...cur.ai, ...patch.ai },
      projects: (patch.projects as WikiConfig['projects']) ?? cur.projects,
    };
    this.save(next);
    return next;
  }
}
```

주의: types import 상대경로는 Task 2 경로 매핑에 맞춰 조정한다.

- [ ] **Step 4: 통과 확인·커밋**

Run: `pnpm vitest run src-main/wiki/config-store.test.ts`
Expected: PASS

```bash
git add src-main/wiki/ && git commit -m "feat(wiki): 설정 저장소와 경로 확장 추가"
```

---

### Task 5: registry 서비스, 프로젝트 상태 판정

**Files:**
- Create: `src-main/wiki/registry.ts`
- Test: `src-main/wiki/registry.test.ts`

**Interfaces:**
- Consumes: Task 4의 `ConfigStore`, Task 3의 `Project`·`ProjectStatus`
- Produces:
  - `resolveProjectStatus(projectPath: string, wikiAbsPath: string, linkName: string): ProjectStatus`
  - `class Registry { constructor(store: ConfigStore); list(wikiAbsPath: string): ProjectWithStatus[]; add(path: string): Project; remove(id: string): void }`
  - `add`는 폴더 미존재 시 `Error('PROJECT_NOT_FOUND')`, 중복 경로 시 `Error('DUPLICATE_PROJECT')`를 던진다.

- [ ] **Step 1: 실패하는 테스트 작성**

```ts
// src-main/wiki/registry.test.ts
import { mkdirSync, mkdtempSync, symlinkSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import { ConfigStore } from './config-store';
import { Registry, resolveProjectStatus } from './registry';

function fixture() {
  const root = mkdtempSync(join(tmpdir(), 'ws-reg-'));
  const wiki = join(root, 'wiki');
  mkdirSync(join(wiki, '20_wiki'), { recursive: true });
  writeFileSync(join(wiki, '20_wiki', 'index.md'), '# index');
  const proj = join(root, 'proj');
  mkdirSync(proj);
  return { root, wiki, proj };
}

describe('resolveProjectStatus', () => {
  it('유효 링크 + index.md면 linked', () => {
    const { wiki, proj } = fixture();
    symlinkSync(wiki, join(proj, 'frontend-wiki'));
    expect(resolveProjectStatus(proj, wiki, 'frontend-wiki')).toBe('linked');
  });
  it('링크 타겟이 다르면 broken', () => {
    const { root, wiki, proj } = fixture();
    symlinkSync(join(root, 'elsewhere'), join(proj, 'frontend-wiki'));
    expect(resolveProjectStatus(proj, wiki, 'frontend-wiki')).toBe('broken');
  });
  it('링크 없으면 unlinked', () => {
    const { wiki, proj } = fixture();
    expect(resolveProjectStatus(proj, wiki, 'frontend-wiki')).toBe('unlinked');
  });
  it('프로젝트 폴더 없으면 missing', () => {
    const { wiki } = fixture();
    expect(resolveProjectStatus('/no/such/dir', wiki, 'frontend-wiki')).toBe('missing');
  });
});

describe('Registry', () => {
  it('add는 존재하는 폴더만 받고 중복을 거부한다', () => {
    const { root, proj } = fixture();
    const reg = new Registry(new ConfigStore(join(root, 'cfg.json')));
    const p = reg.add(proj);
    expect(p.name).toBe('proj');
    expect(() => reg.add(proj)).toThrow('DUPLICATE_PROJECT');
    expect(() => reg.add('/no/such/dir')).toThrow('PROJECT_NOT_FOUND');
  });
});
```

- [ ] **Step 2: 실패 확인**

Run: `pnpm vitest run src-main/wiki/registry.test.ts`
Expected: FAIL

- [ ] **Step 3: 구현**

```ts
// src-main/wiki/registry.ts
import { randomUUID } from 'node:crypto';
import { existsSync, lstatSync, readlinkSync, realpathSync } from 'node:fs';
import { basename, join, resolve } from 'node:path';
import type { Project, ProjectStatus, ProjectWithStatus } from '../../src/wiki/shared/types';
import type { ConfigStore } from './config-store';

export function resolveProjectStatus(
  projectPath: string,
  wikiAbsPath: string,
  linkName: string,
): ProjectStatus {
  if (!existsSync(projectPath)) return 'missing';
  const linkPath = join(projectPath, linkName);
  let st;
  try {
    st = lstatSync(linkPath);
  } catch {
    return 'unlinked';
  }
  if (!st.isSymbolicLink()) return 'broken';
  try {
    const target = realpathSync(resolve(projectPath, readlinkSync(linkPath)));
    const wikiReal = realpathSync(wikiAbsPath);
    if (target !== wikiReal) return 'broken';
    if (!existsSync(join(target, '20_wiki', 'index.md'))) return 'broken';
    return 'linked';
  } catch {
    return 'broken';
  }
}

export class Registry {
  constructor(private store: ConfigStore) {}

  list(wikiAbsPath: string): ProjectWithStatus[] {
    const cfg = this.store.load();
    return cfg.projects.map((p) => ({
      ...p,
      status: resolveProjectStatus(p.path, wikiAbsPath, cfg.wiki.linkName),
    }));
  }

  add(path: string): Project {
    if (!existsSync(path)) throw new Error('PROJECT_NOT_FOUND');
    const cfg = this.store.load();
    if (cfg.projects.some((p) => p.path === path)) throw new Error('DUPLICATE_PROJECT');
    const project: Project = {
      id: randomUUID(),
      name: basename(path),
      path,
      registeredAt: new Date().toISOString(),
    };
    this.store.update({ projects: [...cfg.projects, project] });
    return project;
  }

  remove(id: string): void {
    const cfg = this.store.load();
    this.store.update({ projects: cfg.projects.filter((p) => p.id !== id) });
  }
}
```

- [ ] **Step 4: 통과 확인·커밋**

Run: `pnpm vitest run src-main/wiki/registry.test.ts`
Expected: PASS

```bash
git add src-main/wiki/registry.ts src-main/wiki/registry.test.ts
git commit -m "feat(wiki): 프로젝트 레지스트리와 상태 판정 추가"
```

---

### Task 6: git 서비스

**Files:**
- Create: `src-main/wiki/git.ts`
- Test: `src-main/wiki/git.test.ts`

**Interfaces:**
- Consumes: 없음. 시스템 git만 사용
- Produces:
  - `hasGit(): Promise<boolean>`
  - `isRepo(dir: string): Promise<boolean>`
  - `clone(url: string, dest: string): Promise<void>` 실패 시 만들다 만 dest 제거 후 `Error('CLONE_FAILED: <stderr 요약>')`
  - `pullFfOnly(dir: string): Promise<{ ok: boolean; message: string }>` ff 불가·로컬 변경 시 ok:false, 자동 해결 없음
  - `remoteAhead(dir: string): Promise<boolean>` fetch 후 `HEAD..@{upstream}` 커밋 수 > 0

- [ ] **Step 1: 실패하는 테스트 작성**

로컬 bare repo 픽스처로 네트워크 없이 검증한다.

```ts
// src-main/wiki/git.test.ts
import { execFileSync } from 'node:child_process';
import { mkdirSync, mkdtempSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import { clone, isRepo, pullFfOnly, remoteAhead } from './git';

function bareFixture() {
  const root = mkdtempSync(join(tmpdir(), 'ws-git-'));
  const bare = join(root, 'origin.git');
  const work = join(root, 'seed');
  execFileSync('git', ['init', '--bare', bare]);
  execFileSync('git', ['clone', bare, work]);
  const env = { ...process.env, GIT_AUTHOR_NAME: 't', GIT_AUTHOR_EMAIL: 't@t', GIT_COMMITTER_NAME: 't', GIT_COMMITTER_EMAIL: 't@t' };
  mkdirSync(join(work, '20_wiki'), { recursive: true });
  writeFileSync(join(work, '20_wiki', 'index.md'), '# v1');
  execFileSync('git', ['add', '.'], { cwd: work });
  execFileSync('git', ['commit', '-m', 'seed'], { cwd: work, env });
  execFileSync('git', ['push', 'origin', 'HEAD'], { cwd: work });
  return { root, bare, work, env };
}

describe('git service', () => {
  it('clone 후 isRepo true', async () => {
    const { root, bare } = bareFixture();
    const dest = join(root, 'cloned');
    await clone(bare, dest);
    expect(await isRepo(dest)).toBe(true);
  });

  it('원격에 새 커밋이 생기면 remoteAhead true, pullFfOnly로 해소', async () => {
    const { root, bare, work, env } = bareFixture();
    const dest = join(root, 'cloned');
    await clone(bare, dest);
    writeFileSync(join(work, '20_wiki', 'index.md'), '# v2');
    execFileSync('git', ['commit', '-am', 'bump'], { cwd: work, env });
    execFileSync('git', ['push', 'origin', 'HEAD'], { cwd: work });
    expect(await remoteAhead(dest)).toBe(true);
    const r = await pullFfOnly(dest);
    expect(r.ok).toBe(true);
    expect(await remoteAhead(dest)).toBe(false);
  });

  it('로컬 변경으로 ff 불가면 ok:false', async () => {
    const { root, bare, work, env } = bareFixture();
    const dest = join(root, 'cloned');
    await clone(bare, dest);
    // 로컬에 커밋해 diverge 상황
    writeFileSync(join(dest, 'local.md'), 'x');
    execFileSync('git', ['add', '.'], { cwd: dest });
    execFileSync('git', ['commit', '-m', 'local'], { cwd: dest, env });
    writeFileSync(join(work, 'remote.md'), 'y');
    execFileSync('git', ['add', '.'], { cwd: work });
    execFileSync('git', ['commit', '-m', 'remote'], { cwd: work, env });
    execFileSync('git', ['push', 'origin', 'HEAD'], { cwd: work });
    const r = await pullFfOnly(dest);
    expect(r.ok).toBe(false);
  });

  it('clone 실패 시 dest를 남기지 않는다', async () => {
    const { root } = bareFixture();
    const dest = join(root, 'fail');
    await expect(clone('/no/such/repo.git', dest)).rejects.toThrow('CLONE_FAILED');
    const { existsSync } = await import('node:fs');
    expect(existsSync(dest)).toBe(false);
  });
});
```

- [ ] **Step 2: 실패 확인**

Run: `pnpm vitest run src-main/wiki/git.test.ts`
Expected: FAIL

- [ ] **Step 3: 구현**

```ts
// src-main/wiki/git.ts
import { execFile } from 'node:child_process';
import { rmSync } from 'node:fs';
import { promisify } from 'node:util';

const run = promisify(execFile);

async function git(args: string[], cwd?: string): Promise<{ stdout: string; stderr: string }> {
  return run('git', args, { cwd, timeout: 120_000 });
}

export async function hasGit(): Promise<boolean> {
  try {
    await git(['--version']);
    return true;
  } catch {
    return false;
  }
}

export async function isRepo(dir: string): Promise<boolean> {
  try {
    const { stdout } = await git(['rev-parse', '--is-inside-work-tree'], dir);
    return stdout.trim() === 'true';
  } catch {
    return false;
  }
}

export async function clone(url: string, dest: string): Promise<void> {
  try {
    await git(['clone', url, dest]);
  } catch (e) {
    rmSync(dest, { recursive: true, force: true });
    const msg = e instanceof Error ? e.message.split('\n').slice(-3).join(' ') : String(e);
    throw new Error(`CLONE_FAILED: ${msg}`);
  }
}

export async function pullFfOnly(dir: string): Promise<{ ok: boolean; message: string }> {
  try {
    const { stdout } = await git(['pull', '--ff-only'], dir);
    return { ok: true, message: stdout.trim() };
  } catch (e) {
    const msg = e instanceof Error ? e.message : String(e);
    return { ok: false, message: msg };
  }
}

export async function remoteAhead(dir: string): Promise<boolean> {
  try {
    await git(['fetch', '--quiet'], dir);
    const { stdout } = await git(['rev-list', '--count', 'HEAD..@{upstream}'], dir);
    return parseInt(stdout.trim(), 10) > 0;
  } catch {
    return false;
  }
}
```

- [ ] **Step 4: 통과 확인·커밋**

Run: `pnpm vitest run src-main/wiki/git.test.ts`
Expected: PASS

```bash
git add src-main/wiki/git.ts src-main/wiki/git.test.ts
git commit -m "feat(wiki): 시스템 git 래퍼 추가"
```

---

### Task 7: wiki 문서 서비스

**Files:**
- Create: `src-main/wiki/frontmatter.ts`, `src-main/wiki/docs.ts`
- Test: `src-main/wiki/docs.test.ts`

**Interfaces:**
- Consumes: Task 4의 `expandTilde`, Task 6의 git 서비스, Task 3의 타입
- Produces:
  - `parseFrontmatter(raw: string): { frontmatter: Record<string, unknown> | null; body: string }`
  - `class DocService { constructor(allowedRoots: () => string[]); readDoc(path: string): DocContent; buildTree(root: string): TreeNode; resolveLink(name: string, wikiRoot: string): string | null }`
  - `getWikiStatus(localPathAbs: string): Promise<WikiStatus>` version은 `20_wiki/index.md` frontmatter의 `version`
  - `readDoc`은 허용 루트 밖이면 `Error('PATH_NOT_ALLOWED')`, 파일 없으면 `Error('FILE_NOT_FOUND')`

- [ ] **Step 1: YAML 파서 의존성 확인**

```bash
pnpm ls yaml js-yaml 2>/dev/null
```

Orca에 이미 있으면 그것을 쓰고, 없으면 `pnpm add yaml`. Task 2 조사 문서의 재사용 후보 절과 대조.

- [ ] **Step 2: 실패하는 테스트 작성**

```ts
// src-main/wiki/docs.test.ts
import { mkdirSync, mkdtempSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import { DocService, getWikiStatus } from './docs';
import { parseFrontmatter } from './frontmatter';

function wikiFixture() {
  const root = mkdtempSync(join(tmpdir(), 'ws-doc-'));
  const wiki = join(root, 'wiki');
  mkdirSync(join(wiki, '20_wiki', 'conventions'), { recursive: true });
  writeFileSync(
    join(wiki, '20_wiki', 'index.md'),
    '---\ntitle: 목차\nversion: "0.24.9"\n---\n# index\n',
  );
  writeFileSync(
    join(wiki, '20_wiki', 'conventions', 'naming-convention.md'),
    '---\ntitle: 네이밍 컨벤션\naliases: [네이밍 컨벤션]\n---\n# 네이밍\n',
  );
  return { root, wiki };
}

describe('parseFrontmatter', () => {
  it('frontmatter와 본문을 분리한다', () => {
    const r = parseFrontmatter('---\ntitle: 테스트\n---\n본문');
    expect(r.frontmatter).toEqual({ title: '테스트' });
    expect(r.body).toBe('본문');
  });
  it('깨진 YAML이면 frontmatter null, 본문 유지', () => {
    const raw = '---\n{{{bad\n---\n본문';
    const r = parseFrontmatter(raw);
    expect(r.frontmatter).toBeNull();
    expect(r.body).toBe('본문');
  });
  it('frontmatter 없으면 전체가 본문', () => {
    expect(parseFrontmatter('# 제목').body).toBe('# 제목');
  });
});

describe('DocService', () => {
  it('허용 루트 안 문서를 읽는다', () => {
    const { wiki } = wikiFixture();
    const svc = new DocService(() => [wiki]);
    const doc = svc.readDoc(join(wiki, '20_wiki', 'index.md'));
    expect(doc.frontmatter?.title).toBe('목차');
  });
  it('허용 루트 밖은 거부한다', () => {
    const { wiki } = wikiFixture();
    const svc = new DocService(() => [wiki]);
    expect(() => svc.readDoc('/etc/hosts')).toThrow('PATH_NOT_ALLOWED');
  });
  it('트리는 md 파일만 담는다', () => {
    const { wiki } = wikiFixture();
    const svc = new DocService(() => [wiki]);
    const tree = svc.buildTree(wiki);
    const top = tree.children?.map((n) => n.name);
    expect(top).toContain('20_wiki');
  });
  it('wikilink를 파일명과 aliases로 해석한다', () => {
    const { wiki } = wikiFixture();
    const svc = new DocService(() => [wiki]);
    expect(svc.resolveLink('naming-convention', wiki)).toContain('naming-convention.md');
    expect(svc.resolveLink('네이밍 컨벤션', wiki)).toContain('naming-convention.md');
    expect(svc.resolveLink('없는문서', wiki)).toBeNull();
  });
});

describe('getWikiStatus', () => {
  it('index.md 있으면 installed true + version', async () => {
    const { wiki } = wikiFixture();
    const st = await getWikiStatus(wiki);
    expect(st.installed).toBe(true);
    expect(st.version).toBe('0.24.9');
  });
  it('없으면 installed false', async () => {
    const st = await getWikiStatus('/no/such/wiki');
    expect(st.installed).toBe(false);
  });
});
```

- [ ] **Step 3: 실패 확인**

Run: `pnpm vitest run src-main/wiki/docs.test.ts`
Expected: FAIL

- [ ] **Step 4: 구현**

```ts
// src-main/wiki/frontmatter.ts
import { parse } from 'yaml';

export function parseFrontmatter(raw: string): {
  frontmatter: Record<string, unknown> | null;
  body: string;
} {
  const m = raw.match(/^---\n([\s\S]*?)\n---\n?/);
  if (!m) return { frontmatter: null, body: raw };
  const body = raw.slice(m[0].length);
  try {
    const fm = parse(m[1]);
    return { frontmatter: typeof fm === 'object' && fm !== null ? fm : null, body };
  } catch {
    return { frontmatter: null, body };
  }
}
```

```ts
// src-main/wiki/docs.ts
import { existsSync, readFileSync, readdirSync } from 'node:fs';
import { basename, join, resolve, sep } from 'node:path';
import type { DocContent, TreeNode, WikiStatus } from '../../src/wiki/shared/types';
import { parseFrontmatter } from './frontmatter';
import { isRepo, remoteAhead } from './git';

const SKIP_DIRS = new Set(['node_modules', '.git']);

export class DocService {
  constructor(private allowedRoots: () => string[]) {}

  private assertAllowed(path: string): void {
    const abs = resolve(path);
    const ok = this.allowedRoots().some((root) => abs === root || abs.startsWith(root + sep));
    if (!ok) throw new Error('PATH_NOT_ALLOWED');
  }

  readDoc(path: string): DocContent {
    this.assertAllowed(path);
    if (!existsSync(path)) throw new Error('FILE_NOT_FOUND');
    const raw = readFileSync(path, 'utf8');
    const { frontmatter, body } = parseFrontmatter(raw);
    return { content: body, frontmatter };
  }

  buildTree(root: string): TreeNode {
    this.assertAllowed(root);
    const walk = (dir: string): TreeNode => {
      const children: TreeNode[] = [];
      for (const e of readdirSync(dir, { withFileTypes: true })) {
        if (SKIP_DIRS.has(e.name)) continue;
        const p = join(dir, e.name);
        if (e.isDirectory()) {
          const sub = walk(p);
          if (sub.children && sub.children.length > 0) children.push(sub);
        } else if (e.isFile() && e.name.endsWith('.md')) {
          children.push({ name: e.name, path: p, type: 'file' });
        }
      }
      children.sort((a, b) => (a.type === b.type ? a.name.localeCompare(b.name) : a.type === 'dir' ? -1 : 1));
      return { name: basename(dir), path: dir, type: 'dir', children };
    };
    return walk(root);
  }

  resolveLink(name: string, wikiRoot: string): string | null {
    this.assertAllowed(wikiRoot);
    let byAlias: string | null = null;
    const walk = (dir: string): string | null => {
      for (const e of readdirSync(dir, { withFileTypes: true })) {
        if (SKIP_DIRS.has(e.name)) continue;
        const p = join(dir, e.name);
        if (e.isDirectory()) {
          const found = walk(p);
          if (found) return found;
        } else if (e.isFile() && e.name.endsWith('.md')) {
          if (e.name === `${name}.md`) return p;
          if (!byAlias) {
            const { frontmatter } = parseFrontmatter(readFileSync(p, 'utf8'));
            const aliases = frontmatter?.aliases;
            if (Array.isArray(aliases) && aliases.includes(name)) byAlias = p;
          }
        }
      }
      return null;
    };
    return walk(wikiRoot) ?? byAlias;
  }
}

export async function getWikiStatus(localPathAbs: string): Promise<WikiStatus> {
  const indexPath = join(localPathAbs, '20_wiki', 'index.md');
  if (!existsSync(indexPath)) {
    return { installed: false, localPath: localPathAbs, version: null, remoteAhead: false };
  }
  const { frontmatter } = parseFrontmatter(readFileSync(indexPath, 'utf8'));
  const version = typeof frontmatter?.version === 'string' ? frontmatter.version : null;
  const ahead = (await isRepo(localPathAbs)) ? await remoteAhead(localPathAbs) : false;
  return { installed: true, localPath: localPathAbs, version, remoteAhead: ahead };
}
```

- [ ] **Step 5: 통과 확인·커밋**

Run: `pnpm vitest run src-main/wiki/docs.test.ts`
Expected: PASS

```bash
git add src-main/wiki/frontmatter.ts src-main/wiki/docs.ts src-main/wiki/docs.test.ts
git commit -m "feat(wiki): 문서 읽기·트리·wikilink 해석 추가"
```

---

### Task 8: search 서비스

**Files:**
- Create: `src-main/wiki/search.ts`
- Test: `src-main/wiki/search.test.ts`

**Interfaces:**
- Consumes: Task 7의 `parseFrontmatter`, Task 3의 타입
- Produces:
  - `collectCorpus(wikiRoot: string, projects: Array<{ name: string; path: string; status: string }>, linkName: string): Array<{ path: string; source: 'wiki' | 'project'; projectName?: string }>`
  - `class SearchService { search(query: string, corpus: CorpusEntry[], opts?: { limit?: number }): SearchHit[] }` mtime 캐시 내장

- [ ] **Step 1: 실패하는 테스트 작성**

```ts
// src-main/wiki/search.test.ts
import { mkdirSync, mkdtempSync, symlinkSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import { SearchService, collectCorpus } from './search';

function fixture() {
  const root = mkdtempSync(join(tmpdir(), 'ws-sea-'));
  const wiki = join(root, 'wiki');
  mkdirSync(join(wiki, '20_wiki'), { recursive: true });
  mkdirSync(join(wiki, '00_context'), { recursive: true });
  writeFileSync(
    join(wiki, '20_wiki', 'commit-convention.md'),
    '---\ntitle: 커밋 컨벤션\naliases: [커밋 컨벤션]\n---\n# 커밋 컨벤션\n\nsubject는 한국어 명사형으로 쓴다.\n',
  );
  writeFileSync(join(wiki, '00_context', 'writing-style.md'), '# 글쓰기\n\nem dash를 쓰지 않는다.\n');
  const proj = join(root, 'proj');
  mkdirSync(join(proj, 'docs'), { recursive: true });
  writeFileSync(join(proj, 'docs', 'worklog.md'), '# 작업 기록\n\n커밋 규칙을 정리했다.\n');
  writeFileSync(join(proj, 'AGENTS.md'), '# AGENTS\n위키를 참조해 작업한다.\n');
  symlinkSync(wiki, join(proj, 'frontend-wiki'));
  return { wiki, proj };
}

describe('collectCorpus', () => {
  it('위키 md + linked 프로젝트 docs·AGENTS·CLAUDE를 모으고 링크는 안 따라간다', () => {
    const { wiki, proj } = fixture();
    const corpus = collectCorpus(wiki, [{ name: 'proj', path: proj, status: 'linked' }], 'frontend-wiki');
    const paths = corpus.map((c) => c.path);
    expect(paths.some((p) => p.endsWith('commit-convention.md'))).toBe(true);
    expect(paths.some((p) => p.endsWith('worklog.md'))).toBe(true);
    expect(paths.some((p) => p.endsWith('AGENTS.md'))).toBe(true);
    // 프로젝트 안 심볼릭링크 경유 수집 금지
    expect(paths.some((p) => p.includes(join('proj', 'frontend-wiki')))).toBe(false);
  });
});

describe('SearchService', () => {
  it('한국어 부분 문자열 매칭 + title 매칭이 본문 매칭보다 상위', () => {
    const { wiki, proj } = fixture();
    const corpus = collectCorpus(wiki, [{ name: 'proj', path: proj, status: 'linked' }], 'frontend-wiki');
    const hits = new SearchService().search('커밋', corpus);
    expect(hits.length).toBeGreaterThanOrEqual(2);
    expect(hits[0].path.endsWith('commit-convention.md')).toBe(true); // title 매칭 우선
    expect(hits[0].snippet).toContain('커밋');
  });
  it('다중 토큰은 AND', () => {
    const { wiki } = fixture();
    const corpus = collectCorpus(wiki, [], 'frontend-wiki');
    expect(new SearchService().search('커밋 명사형', corpus).length).toBe(1);
    expect(new SearchService().search('커밋 없는단어', corpus).length).toBe(0);
  });
});
```

- [ ] **Step 2: 실패 확인**

Run: `pnpm vitest run src-main/wiki/search.test.ts`
Expected: FAIL

- [ ] **Step 3: 구현**

```ts
// src-main/wiki/search.ts
import { existsSync, readFileSync, readdirSync, statSync } from 'node:fs';
import { basename, join } from 'node:path';
import type { SearchHit } from '../../src/wiki/shared/types';
import { parseFrontmatter } from './frontmatter';

export type CorpusEntry = { path: string; source: 'wiki' | 'project'; projectName?: string };

const SKIP_DIRS = new Set(['node_modules', '.git']);
const WIKI_DIRS = ['20_wiki', '00_context', '10_raw'];

function walkMd(dir: string, skipNames: Set<string>, out: string[]): void {
  if (!existsSync(dir)) return;
  for (const e of readdirSync(dir, { withFileTypes: true })) {
    if (SKIP_DIRS.has(e.name) || skipNames.has(e.name)) continue;
    const p = join(dir, e.name);
    if (e.isSymbolicLink()) continue; // 링크는 따라가지 않는다
    if (e.isDirectory()) walkMd(p, skipNames, out);
    else if (e.isFile() && e.name.endsWith('.md')) out.push(p);
  }
}

export function collectCorpus(
  wikiRoot: string,
  projects: Array<{ name: string; path: string; status: string }>,
  linkName: string,
): CorpusEntry[] {
  const entries: CorpusEntry[] = [];
  for (const d of WIKI_DIRS) {
    const files: string[] = [];
    walkMd(join(wikiRoot, d), new Set(), files);
    entries.push(...files.map((path) => ({ path, source: 'wiki' as const })));
  }
  for (const proj of projects) {
    if (proj.status !== 'linked') continue;
    const files: string[] = [];
    walkMd(join(proj.path, 'docs'), new Set([linkName]), files);
    for (const name of ['AGENTS.md', 'CLAUDE.md']) {
      const p = join(proj.path, name);
      if (existsSync(p)) files.push(p);
    }
    entries.push(...files.map((path) => ({ path, source: 'project' as const, projectName: proj.name })));
  }
  return entries;
}

type CacheEntry = { mtimeMs: number; body: string; title: string; aliases: string[]; headings: string[]; mtime: number };

export class SearchService {
  private cache = new Map<string, CacheEntry>();

  private read(path: string): CacheEntry | null {
    let st;
    try {
      st = statSync(path);
    } catch {
      this.cache.delete(path);
      return null;
    }
    const hit = this.cache.get(path);
    if (hit && hit.mtimeMs === st.mtimeMs) return hit;
    const raw = readFileSync(path, 'utf8');
    const { frontmatter, body } = parseFrontmatter(raw);
    const entry: CacheEntry = {
      mtimeMs: st.mtimeMs,
      mtime: st.mtimeMs,
      body,
      title: typeof frontmatter?.title === 'string' ? frontmatter.title : basename(path, '.md'),
      aliases: Array.isArray(frontmatter?.aliases) ? (frontmatter.aliases as string[]) : [],
      headings: body.split('\n').filter((l) => l.startsWith('#')),
    };
    this.cache.set(path, entry);
    return entry;
  }

  search(query: string, corpus: CorpusEntry[], opts?: { limit?: number }): SearchHit[] {
    const tokens = query.toLowerCase().split(/\s+/).filter(Boolean);
    if (tokens.length === 0) return [];
    const hits: SearchHit[] = [];

    for (const c of corpus) {
      const e = this.read(c.path);
      if (!e) continue;
      const lowerBody = e.body.toLowerCase();
      const lowerTitle = (e.title + ' ' + e.aliases.join(' ')).toLowerCase();
      const lowerName = basename(c.path).toLowerCase();
      const inDoc = (t: string) =>
        lowerBody.includes(t) || lowerTitle.includes(t) || lowerName.includes(t);
      if (!tokens.every(inDoc)) continue;

      let score = 0;
      for (const t of tokens) {
        if (lowerTitle.includes(t)) score += 100;
        if (e.headings.some((h) => h.toLowerCase().includes(t))) score += 40;
        if (lowerName.includes(t)) score += 40;
        let idx = -1;
        while ((idx = lowerBody.indexOf(t, idx + 1)) !== -1) score += 1;
      }
      if (c.source === 'wiki') score += 5;
      score += Math.min(e.mtime / 1e13, 1); // 최근 수정 미세 가중

      const lines = e.body.split('\n');
      const first = tokens[0];
      const lineIdx = Math.max(0, lines.findIndex((l) => l.toLowerCase().includes(first)));
      const snippet = lines[lineIdx] ?? e.title;
      const start = snippet.toLowerCase().indexOf(first);
      hits.push({
        path: c.path,
        source: c.source,
        projectName: c.projectName,
        title: e.title,
        line: lineIdx + 1,
        snippet,
        highlights: start >= 0 ? [{ start, end: start + first.length }] : [],
        score,
      });
    }

    hits.sort((a, b) => b.score - a.score);
    return hits.slice(0, opts?.limit ?? 50);
  }
}
```

- [ ] **Step 4: 통과 확인·커밋**

Run: `pnpm vitest run src-main/wiki/search.test.ts`
Expected: PASS

```bash
git add src-main/wiki/search.ts src-main/wiki/search.test.ts
git commit -m "feat(wiki): 통합 검색 서비스 추가"
```

---

### Task 9: setup 서비스

**Files:**
- Create: `src-main/wiki/setup.ts`
- Test: `src-main/wiki/setup.test.ts`

**Interfaces:**
- Consumes: Task 5의 `resolveProjectStatus`, Task 7의 `parseFrontmatter`, Task 3의 타입
- Produces:
  - `previewSetup(projectPath: string, wikiAbsPath: string, linkName: string): SetupPlan`
  - `runSetup(projectPath: string, wikiAbsPath: string, linkName: string, enabled: SetupItemKey[]): SetupReport`
  - `verifyProject(projectPath: string, wikiAbsPath: string, linkName: string): VerifyCheck[]`
  - `extractAgentsTemplate(wikiAbsPath: string): string | null` `20_wiki/operations/agent-instruction-guide.md`의 첫 ```md 코드펜스 추출

- [ ] **Step 1: 실패하는 테스트 작성**

```ts
// src-main/wiki/setup.test.ts
import { existsSync, mkdirSync, mkdtempSync, readFileSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import { extractAgentsTemplate, previewSetup, runSetup, verifyProject } from './setup';

const AGENTS_GUIDE = [
  '---',
  'title: 에이전트 지침 파일 작성 가이드',
  '---',
  '# 가이드',
  '',
  '```md',
  '# AGENTS.md',
  '',
  '이 프로젝트의 모든 에이전트는 공통 위키를 참조해 작업한다.',
  '```',
  '',
].join('\n');

function fixture() {
  const root = mkdtempSync(join(tmpdir(), 'ws-set-'));
  const wiki = join(root, 'wiki');
  mkdirSync(join(wiki, '20_wiki', 'operations'), { recursive: true });
  writeFileSync(join(wiki, '20_wiki', 'index.md'), '# index');
  writeFileSync(join(wiki, '20_wiki', 'operations', 'agent-instruction-guide.md'), AGENTS_GUIDE);
  const proj = join(root, 'proj');
  mkdirSync(proj);
  return { wiki, proj };
}

describe('extractAgentsTemplate', () => {
  it('가이드 문서의 첫 md 코드펜스를 추출한다', () => {
    const { wiki } = fixture();
    const t = extractAgentsTemplate(wiki);
    expect(t).toContain('# AGENTS.md');
  });
});

describe('preview → run → verify', () => {
  it('빈 프로젝트에는 전 항목 create/append 계획', () => {
    const { wiki, proj } = fixture();
    const plan = previewSetup(proj, wiki, 'frontend-wiki');
    const byKey = Object.fromEntries(plan.items.map((i) => [i.key, i]));
    expect(byKey.symlink.action).toBe('create');
    expect(byKey.agents.action).toBe('create');
    expect(byKey.worklog.action).toBe('propose');
    expect(byKey.worklog.enabledByDefault).toBe(false);
  });

  it('run은 파일을 만들고 verify가 전부 통과한다', () => {
    const { wiki, proj } = fixture();
    runSetup(proj, wiki, 'frontend-wiki', ['symlink', 'gitignore', 'agents', 'claude']);
    expect(existsSync(join(proj, 'AGENTS.md'))).toBe(true);
    expect(readFileSync(join(proj, 'CLAUDE.md'), 'utf8').trim()).toBe('@AGENTS.md');
    expect(readFileSync(join(proj, '.gitignore'), 'utf8')).toContain('frontend-wiki');
    const checks = verifyProject(proj, wiki, 'frontend-wiki');
    const required = checks.filter((c) => c.key !== 'worklog');
    expect(required.every((c) => c.pass)).toBe(true);
  });

  it('멱등: 2회째 preview는 전부 skip, 기존 AGENTS.md를 덮지 않는다', () => {
    const { wiki, proj } = fixture();
    writeFileSync(join(proj, 'AGENTS.md'), '기존 내용');
    runSetup(proj, wiki, 'frontend-wiki', ['symlink', 'gitignore', 'agents', 'claude']);
    expect(readFileSync(join(proj, 'AGENTS.md'), 'utf8')).toBe('기존 내용');
    const plan2 = previewSetup(proj, wiki, 'frontend-wiki');
    const actions = plan2.items.filter((i) => i.key !== 'worklog').map((i) => i.action);
    expect(actions.every((a) => a === 'skip')).toBe(true);
  });
});
```

- [ ] **Step 2: 실패 확인**

Run: `pnpm vitest run src-main/wiki/setup.test.ts`
Expected: FAIL

- [ ] **Step 3: 구현**

```ts
// src-main/wiki/setup.ts
import { appendFileSync, existsSync, readFileSync, symlinkSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import type { SetupItemKey, SetupPlan, SetupPlanItem, SetupReport, SetupReportItem, VerifyCheck } from '../../src/wiki/shared/types';
import { resolveProjectStatus } from './registry';

const GITIGNORE_LINES = (linkName: string) => [linkName, '.superpowers/'];

export function extractAgentsTemplate(wikiAbsPath: string): string | null {
  const guide = join(wikiAbsPath, '20_wiki', 'operations', 'agent-instruction-guide.md');
  if (!existsSync(guide)) return null;
  const raw = readFileSync(guide, 'utf8');
  const m = raw.match(/```md\n([\s\S]*?)```/);
  return m ? m[1] : null;
}

function missingGitignoreLines(projectPath: string, linkName: string): string[] {
  const p = join(projectPath, '.gitignore');
  const existing = existsSync(p) ? readFileSync(p, 'utf8').split('\n').map((l) => l.trim()) : [];
  return GITIGNORE_LINES(linkName).filter((l) => !existing.includes(l));
}

export function previewSetup(projectPath: string, wikiAbsPath: string, linkName: string): SetupPlan {
  const status = resolveProjectStatus(projectPath, wikiAbsPath, linkName);
  const items: SetupPlanItem[] = [];

  items.push(
    status === 'linked'
      ? { key: 'symlink', action: 'skip', reason: '유효한 링크가 이미 있음', enabledByDefault: false }
      : status === 'broken'
        ? { key: 'symlink', action: 'recreate', reason: '링크가 깨져 있어 재생성 필요', enabledByDefault: true }
        : { key: 'symlink', action: 'create', reason: '링크 없음', enabledByDefault: true },
  );

  const missing = missingGitignoreLines(projectPath, linkName);
  items.push(
    missing.length === 0
      ? { key: 'gitignore', action: 'skip', reason: '필요 항목이 이미 등록됨', enabledByDefault: false }
      : { key: 'gitignore', action: 'append', reason: `누락 ${missing.length}건 추가`, enabledByDefault: true },
  );

  items.push(
    existsSync(join(projectPath, 'AGENTS.md'))
      ? { key: 'agents', action: 'skip', reason: '이미 존재, 덮어쓰지 않음', enabledByDefault: false }
      : { key: 'agents', action: 'create', reason: '위키 템플릿으로 생성', enabledByDefault: true },
  );
  items.push(
    existsSync(join(projectPath, 'CLAUDE.md'))
      ? { key: 'claude', action: 'skip', reason: '이미 존재, 덮어쓰지 않음', enabledByDefault: false }
      : { key: 'claude', action: 'create', reason: '@AGENTS.md 포인터 생성', enabledByDefault: true },
  );
  items.push(
    existsSync(join(projectPath, 'docs', 'worklog.md'))
      ? { key: 'worklog', action: 'skip', reason: '이미 존재', enabledByDefault: false }
      : { key: 'worklog', action: 'propose', reason: '사용자 동의 시에만 생성', enabledByDefault: false },
  );

  return { projectPath, items };
}

export function runSetup(
  projectPath: string,
  wikiAbsPath: string,
  linkName: string,
  enabled: SetupItemKey[],
): SetupReport {
  const plan = previewSetup(projectPath, wikiAbsPath, linkName);
  const items: SetupReportItem[] = [];

  for (const item of plan.items) {
    if (!enabled.includes(item.key) || item.action === 'skip') {
      items.push({ key: item.key, state: 'skipped', message: item.reason });
      continue;
    }
    try {
      switch (item.key) {
        case 'symlink': {
          const linkPath = join(projectPath, linkName);
          if (item.action === 'recreate') {
            const { rmSync } = require('node:fs') as typeof import('node:fs');
            rmSync(linkPath, { force: true });
          }
          symlinkSync(wikiAbsPath, linkPath);
          break;
        }
        case 'gitignore': {
          const lines = missingGitignoreLines(projectPath, linkName);
          appendFileSync(join(projectPath, '.gitignore'), lines.join('\n') + '\n');
          break;
        }
        case 'agents': {
          const tpl = extractAgentsTemplate(wikiAbsPath);
          if (!tpl) throw new Error('TEMPLATE_NOT_FOUND: agent-instruction-guide.md에서 템플릿을 찾지 못함');
          writeFileSync(join(projectPath, 'AGENTS.md'), tpl);
          break;
        }
        case 'claude':
          writeFileSync(join(projectPath, 'CLAUDE.md'), '@AGENTS.md\n');
          break;
        case 'worklog': {
          const { mkdirSync } = require('node:fs') as typeof import('node:fs');
          mkdirSync(join(projectPath, 'docs'), { recursive: true });
          writeFileSync(join(projectPath, 'docs', 'worklog.md'), '# 작업 기록\n');
          break;
        }
      }
      items.push({ key: item.key, state: 'done' });
    } catch (e) {
      items.push({ key: item.key, state: 'failed', message: e instanceof Error ? e.message : String(e) });
    }
  }
  return { projectPath, items };
}

export function verifyProject(projectPath: string, wikiAbsPath: string, linkName: string): VerifyCheck[] {
  const status = resolveProjectStatus(projectPath, wikiAbsPath, linkName);
  const gitignoreOk = missingGitignoreLines(projectPath, linkName).length === 0;
  return [
    { key: 'symlink', label: '심볼릭링크 유효', pass: status === 'linked' },
    { key: 'index', label: 'index.md 열림', pass: status === 'linked' },
    { key: 'gitignore', label: 'gitignore 등록', pass: gitignoreOk },
    { key: 'agents', label: 'AGENTS.md 존재', pass: existsSync(join(projectPath, 'AGENTS.md')) },
    { key: 'claude', label: 'CLAUDE.md 존재', pass: existsSync(join(projectPath, 'CLAUDE.md')) },
    { key: 'worklog', label: 'worklog 존재', pass: existsSync(join(projectPath, 'docs', 'worklog.md')), info: '정보성 항목' },
  ];
}
```

주의: `rmSync`·`mkdirSync`의 `require` 두 곳은 상단 import로 정리한다.

- [ ] **Step 4: 통과 확인·커밋**

Run: `pnpm vitest run src-main/wiki/setup.test.ts`
Expected: PASS

```bash
git add src-main/wiki/setup.ts src-main/wiki/setup.test.ts
git commit -m "feat(wiki): 프로젝트 셋업 preview·run·verify 추가"
```

---

### Task 10: ai 프롬프트 조립과 세션 어댑터

**Files:**
- Create: `src-main/wiki/prompt.ts`, `src-main/wiki/orca-session-adapter.ts`
- Test: `src-main/wiki/prompt.test.ts`

**Interfaces:**
- Consumes: Task 3의 `AskAgentRequest`, Task 2 조사의 세션 생성 API
- Produces:
  - `buildAgentPrompt(req: AskAgentRequest): string`
  - `interface OrcaSessionAdapter { startSession(opts: { cwd: string; prompt: string; agent: string | null }): Promise<{ sessionId: string }> }`
  - `createOrcaSessionAdapter(): OrcaSessionAdapter` Orca 내부 API 호출 구현. **Orca 의존은 이 파일 하나에만 둔다.**

- [ ] **Step 1: 실패하는 테스트 작성**

```ts
// src-main/wiki/prompt.test.ts
import { describe, expect, it } from 'vitest';
import { buildAgentPrompt } from './prompt';

describe('buildAgentPrompt', () => {
  it('문서 경로와 질문을 포함한다', () => {
    const p = buildAgentPrompt({
      question: '커밋 컨벤션 요약해줘',
      docPaths: ['/wiki/20_wiki/operations/commit-convention.md'],
    });
    expect(p).toContain('commit-convention.md');
    expect(p).toContain('커밋 컨벤션 요약해줘');
    expect(p).toContain('직접 읽고');
  });
  it('문서 없이 질문만도 허용', () => {
    const p = buildAgentPrompt({ question: '안녕', docPaths: [] });
    expect(p).toContain('안녕');
  });
});
```

- [ ] **Step 2: 실패 확인**

Run: `pnpm vitest run src-main/wiki/prompt.test.ts`
Expected: FAIL

- [ ] **Step 3: 구현**

```ts
// src-main/wiki/prompt.ts
import type { AskAgentRequest } from '../../src/wiki/shared/types';

export function buildAgentPrompt(req: AskAgentRequest): string {
  const lines: string[] = [];
  if (req.docPaths.length > 0) {
    lines.push('아래 문서를 직접 읽고, 그 내용을 근거로 답해라.');
    lines.push('');
    for (const p of req.docPaths) lines.push(`- ${p}`);
    lines.push('');
  }
  lines.push(`질문: ${req.question}`);
  return lines.join('\n');
}
```

```ts
// src-main/wiki/orca-session-adapter.ts
export interface OrcaSessionAdapter {
  startSession(opts: { cwd: string; prompt: string; agent: string | null }): Promise<{ sessionId: string }>;
}

// 구현은 docs/research/orca-codebase.md의 "세션 생성 API" 절에 기록된
// 실제 함수를 호출한다. Orca 내부 의존은 이 파일에만 허용된다.
export function createOrcaSessionAdapter(): OrcaSessionAdapter {
  return {
    async startSession(opts) {
      // Task 2에서 확정한 Orca 세션 생성 함수를 여기서 import·호출한다.
      // 예상 형태: const session = await createSession({ cwd: opts.cwd, initialPrompt: opts.prompt, agent: opts.agent ?? undefined });
      // 반환: { sessionId: session.id }
      throw new Error('NOT_WIRED: Task 2 조사 결과로 구현');
    },
  };
}
```

이 태스크의 완료 조건은 prompt 테스트 통과다. 어댑터 실구현은 Task 11에서 조사 결과와 함께 배선하고, 그 전까지 NOT_WIRED 상태를 유지한다.

- [ ] **Step 4: 통과 확인·커밋**

Run: `pnpm vitest run src-main/wiki/prompt.test.ts`
Expected: PASS

```bash
git add src-main/wiki/prompt.ts src-main/wiki/prompt.test.ts src-main/wiki/orca-session-adapter.ts
git commit -m "feat(wiki): 에이전트 프롬프트 조립과 세션 어댑터 골격 추가"
```

---

### Task 11: IPC 등록과 어댑터 배선

**Files:**
- Create: `src-main/wiki/wiki-ipc.ts`
- Modify: Orca main 진입점 (Task 2 조사로 확정한 파일), preload 스크립트, `src-main/wiki/orca-session-adapter.ts`
- Test: `src-main/wiki/wiki-ipc.test.ts`

**Interfaces:**
- Consumes: Task 4~10의 전 서비스
- Produces: 렌더러가 쓰는 전체 채널. `window.whiteSnakeWiki.<method>` 형태로 preload 노출. contextBridge 키는 `whiteSnakeWiki`.
  - 채널: `wiki:get-config` `wiki:update-config` `wiki:list-projects` `wiki:add-project` `wiki:remove-project` `wiki:status` `wiki:install` `wiki:sync` `wiki:read-doc` `wiki:resolve-link` `wiki:tree` `wiki:search` `wiki:preview-setup` `wiki:run-setup` `wiki:verify-project` `wiki:ask-agent` `wiki:open-in-editor`

- [ ] **Step 1: 실패하는 테스트 작성**

핸들러 함수를 ipcMain 없이 직접 호출 가능한 형태로 만들어 테스트한다.

```ts
// src-main/wiki/wiki-ipc.test.ts
import { mkdirSync, mkdtempSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import { createWikiHandlers } from './wiki-ipc';

function ctx() {
  const root = mkdtempSync(join(tmpdir(), 'ws-ipc-'));
  const wiki = join(root, 'wiki');
  mkdirSync(join(wiki, '20_wiki'), { recursive: true });
  writeFileSync(join(wiki, '20_wiki', 'index.md'), '---\nversion: "1.0.0"\n---\n# i');
  return createWikiHandlers({
    configPath: join(root, 'wiki-config.json'),
    overrides: { wikiLocalPath: wiki },
    sessionAdapter: { startSession: async () => ({ sessionId: 's1' }) },
  });
}

describe('wiki handlers', () => {
  it('성공은 ok:true 봉투로 감싼다', async () => {
    const h = ctx();
    const r = await h['wiki:status']();
    expect(r.ok).toBe(true);
    if (r.ok) expect(r.data.installed).toBe(true);
  });
  it('실패는 ok:false + code', async () => {
    const h = ctx();
    const r = await h['wiki:read-doc']('/etc/hosts');
    expect(r.ok).toBe(false);
    if (!r.ok) expect(r.error.code).toBe('PATH_NOT_ALLOWED');
  });
});
```

- [ ] **Step 2: 실패 확인**

Run: `pnpm vitest run src-main/wiki/wiki-ipc.test.ts`
Expected: FAIL

- [ ] **Step 3: 핸들러 구현**

```ts
// src-main/wiki/wiki-ipc.ts
import { join } from 'node:path';
import type { IpcResult } from '../../src/wiki/shared/types';
import { ConfigStore } from './config-store';
import { DocService, getWikiStatus } from './docs';
import { clone, hasGit, pullFfOnly } from './git';
import { expandTilde } from './paths';
import type { OrcaSessionAdapter } from './orca-session-adapter';
import { buildAgentPrompt } from './prompt';
import { Registry } from './registry';
import { SearchService, collectCorpus } from './search';
import { previewSetup, runSetup, verifyProject } from './setup';

type HandlerMap = Record<string, (...args: never[]) => Promise<IpcResult<unknown>>>;

function ok<T>(data: T): IpcResult<T> {
  return { ok: true, data };
}
function err(e: unknown): IpcResult<never> {
  const msg = e instanceof Error ? e.message : String(e);
  const code = msg.split(':')[0].trim().replace(/\s+/g, '_').toUpperCase();
  return { ok: false, error: { code, message: msg } };
}
async function wrap<T>(fn: () => Promise<T> | T): Promise<IpcResult<T>> {
  try {
    return ok(await fn());
  } catch (e) {
    return err(e);
  }
}

export function createWikiHandlers(opts: {
  configPath: string;
  overrides?: { wikiLocalPath?: string };
  sessionAdapter: OrcaSessionAdapter;
}) {
  const store = new ConfigStore(opts.configPath);
  const registry = new Registry(store);
  const searchSvc = new SearchService();

  const wikiPath = () => opts.overrides?.wikiLocalPath ?? expandTilde(store.load().wiki.localPath);
  const allowedRoots = () => [wikiPath(), ...store.load().projects.map((p) => p.path)];
  const docs = new DocService(allowedRoots);

  const handlers = {
    'wiki:get-config': () => wrap(() => store.load()),
    'wiki:update-config': (patch: object) => wrap(() => store.update(patch)),
    'wiki:list-projects': () => wrap(() => registry.list(wikiPath())),
    'wiki:add-project': (path: string) => wrap(() => registry.add(path)),
    'wiki:remove-project': (id: string) => wrap(() => registry.remove(id)),
    'wiki:status': () => wrap(() => getWikiStatus(wikiPath())),
    'wiki:install': () =>
      wrap(async () => {
        if (!(await hasGit())) throw new Error('GIT_NOT_FOUND: git이 설치되어 있지 않음');
        await clone(store.load().wiki.repoUrl, wikiPath());
      }),
    'wiki:sync': () => wrap(() => pullFfOnly(wikiPath())),
    'wiki:read-doc': (path: string) => wrap(() => docs.readDoc(path)),
    'wiki:resolve-link': (name: string) => wrap(() => docs.resolveLink(name, wikiPath())),
    'wiki:tree': () => wrap(() => docs.buildTree(wikiPath())),
    'wiki:search': (q: { query: string; limit?: number }) =>
      wrap(() => {
        const projects = registry.list(wikiPath());
        const corpus = collectCorpus(wikiPath(), projects, store.load().wiki.linkName);
        return searchSvc.search(q.query, corpus, { limit: q.limit });
      }),
    'wiki:preview-setup': (projectPath: string) =>
      wrap(() => previewSetup(projectPath, wikiPath(), store.load().wiki.linkName)),
    'wiki:run-setup': (a: { projectPath: string; enabled: string[] }) =>
      wrap(() => runSetup(a.projectPath, wikiPath(), store.load().wiki.linkName, a.enabled as never)),
    'wiki:verify-project': (projectPath: string) =>
      wrap(() => verifyProject(projectPath, wikiPath(), store.load().wiki.linkName)),
    'wiki:ask-agent': (req: { question: string; docPaths: string[]; projectPath?: string }) =>
      wrap(() =>
        opts.sessionAdapter.startSession({
          cwd: req.projectPath ?? wikiPath(),
          prompt: buildAgentPrompt(req),
          agent: store.load().ai.defaultAgent,
        }),
      ),
    'wiki:open-in-editor': (path: string) =>
      wrap(async () => {
        const { shell } = await import('electron');
        await shell.openPath(path);
      }),
  } satisfies Record<string, (...args: never[]) => Promise<IpcResult<unknown>>>;

  return handlers as HandlerMap & typeof handlers;
}

export function registerWikiIpc(ipcMain: Electron.IpcMain, handlers: ReturnType<typeof createWikiHandlers>) {
  for (const [channel, fn] of Object.entries(handlers)) {
    ipcMain.handle(channel, (_e, ...args) => (fn as (...a: unknown[]) => unknown)(...args));
  }
}
```

- [ ] **Step 4: 통과 확인**

Run: `pnpm vitest run src-main/wiki/wiki-ipc.test.ts`
Expected: PASS

- [ ] **Step 5: Orca 진입점 배선**

Task 2 조사 문서를 열고, 기록된 위치대로 세 가지를 배선한다.

1. main 진입점에서 `createWikiHandlers` + `registerWikiIpc` 호출. configPath는 `join(app.getPath('userData'), 'wiki-config.json')`.
2. preload에 `whiteSnakeWiki` 키로 채널 호출 함수 노출. Orca의 기존 contextBridge 패턴을 그대로 복사해 따른다.
3. `orca-session-adapter.ts`의 NOT_WIRED를 조사된 세션 생성 함수 호출로 교체.

- [ ] **Step 6: 수동 확인·커밋**

`pnpm dev` 부팅 후 DevTools 콘솔:

```js
await window.whiteSnakeWiki.status();
```

Expected: `{ ok: true, data: { installed: ..., ... } }`

```bash
git add -A src-main/wiki/ && git add <배선한 Orca 파일들>
git commit -m "feat(wiki): IPC 등록과 orca 세션 어댑터 배선"
```

---

### Task 12: 렌더러 기반, shadcn/ui와 Wiki 패널 등록

**Files:**
- Create: `src/wiki/api.ts`, `src/wiki/wiki-panel.tsx`, `src/wiki/components/` (shadcn 산출물)
- Modify: Orca 내비게이션 정의 파일 (Task 2 조사로 확정)

**Interfaces:**
- Consumes: Task 11이 노출한 preload `window.whiteSnakeWiki`
- Produces:
  - `src/wiki/api.ts`: 채널별 타입 안전 래퍼. `wikiApi.status(): Promise<IpcResult<WikiStatus>>` 형태.
  - `WikiPanel`: Wiki 화면 루트 컴포넌트. 내부 뷰 상태 `view: 'browse' | 'search' | 'project' | 'setup'`.

- [ ] **Step 1: shadcn 초기화**

Task 2 조사의 Tailwind 항목 확인 후:

```bash
npx shadcn@latest init --base base
npx shadcn@latest add button input checkbox badge dialog tabs
```

Tailwind가 Orca에 없으면 shadcn init이 요구하는 설정을 Wiki 패널 범위로 한정한다. 산출 컴포넌트는 `src/wiki/components/`로 이동시키고 import 경로를 맞춘다.

- [ ] **Step 2: api 래퍼 작성**

```ts
// src/wiki/api.ts
import type {
  AskAgentRequest, DocContent, IpcResult, Project, ProjectWithStatus,
  SearchHit, SetupItemKey, SetupPlan, SetupReport, TreeNode, VerifyCheck,
  WikiConfig, WikiStatus,
} from './shared/types';

declare global {
  interface Window {
    whiteSnakeWiki: {
      getConfig(): Promise<IpcResult<WikiConfig>>;
      updateConfig(patch: object): Promise<IpcResult<WikiConfig>>;
      listProjects(): Promise<IpcResult<ProjectWithStatus[]>>;
      addProject(path: string): Promise<IpcResult<Project>>;
      removeProject(id: string): Promise<IpcResult<void>>;
      status(): Promise<IpcResult<WikiStatus>>;
      install(): Promise<IpcResult<void>>;
      sync(): Promise<IpcResult<{ ok: boolean; message: string }>>;
      readDoc(path: string): Promise<IpcResult<DocContent>>;
      resolveLink(name: string): Promise<IpcResult<string | null>>;
      tree(): Promise<IpcResult<TreeNode>>;
      search(q: { query: string; limit?: number }): Promise<IpcResult<SearchHit[]>>;
      previewSetup(projectPath: string): Promise<IpcResult<SetupPlan>>;
      runSetup(a: { projectPath: string; enabled: SetupItemKey[] }): Promise<IpcResult<SetupReport>>;
      verifyProject(projectPath: string): Promise<IpcResult<VerifyCheck[]>>;
      askAgent(req: AskAgentRequest): Promise<IpcResult<{ sessionId: string }>>;
      openInEditor(path: string): Promise<IpcResult<void>>;
    };
  }
}

export const wikiApi = () => window.whiteSnakeWiki;
```

- [ ] **Step 3: 패널 루트 작성**

```tsx
// src/wiki/wiki-panel.tsx
import { useEffect, useState } from 'react';
import { wikiApi } from './api';
import type { WikiStatus } from './shared/types';

export type WikiView =
  | { kind: 'browse'; docPath?: string }
  | { kind: 'search'; query: string }
  | { kind: 'project'; projectId: string }
  | { kind: 'setup'; projectPath: string };

export function WikiPanel() {
  const [status, setStatus] = useState<WikiStatus | null>(null);
  const [view, setView] = useState<WikiView>({ kind: 'browse' });

  useEffect(() => {
    void wikiApi().status().then((r) => r.ok && setStatus(r.data));
  }, []);

  if (status && !status.installed) return <div>온보딩: Task 15에서 구현</div>;
  return (
    <div className="flex h-full">
      <div>트리: Task 13</div>
      <div>본문: view.kind = {view.kind}</div>
    </div>
  );
}
```

- [ ] **Step 4: 내비게이션 등록**

Task 2 조사 문서의 "내비게이션·패널 등록" 절대로, Orca 사이드바에 Wiki 아이콘을 추가하고 클릭 시 `WikiPanel`을 렌더한다. 기존 항목 하나의 등록 코드를 복사해 이름·아이콘·컴포넌트만 바꾼다.

- [ ] **Step 5: 수동 확인·커밋**

`pnpm dev` → 사이드바에 Wiki 아이콘 → 클릭 시 패널 표시.

```bash
git add src/wiki/ <내비게이션 수정 파일>
git commit -m "feat(wiki): 렌더러 패널 골격과 내비게이션 등록"
```

---

### Task 13: 트리·문서 뷰어

**Files:**
- Create: `src/wiki/views/tree-sidebar.tsx`, `src/wiki/views/doc-viewer.tsx`
- Modify: `src/wiki/wiki-panel.tsx`
- Test: `src/wiki/views/doc-viewer.test.tsx`

**Interfaces:**
- Consumes: Task 12의 `wikiApi`
- Produces:
  - `TreeSidebar({ onSelect: (path: string) => void })`
  - `DocViewer({ docPath: string; onNavigate: (path: string) => void; onAsk: (docPath: string) => void })`

- [ ] **Step 1: 마크다운 렌더러 의존성**

Task 2 조사에서 Orca에 렌더러가 있으면 재사용. 없으면:

```bash
pnpm add react-markdown remark-gfm
```

- [ ] **Step 2: 실패하는 테스트 작성**

```tsx
// src/wiki/views/doc-viewer.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { DocViewer } from './doc-viewer';

describe('DocViewer', () => {
  it('본문을 렌더하고 wikilink를 버튼으로 바꾼다', async () => {
    window.whiteSnakeWiki = {
      readDoc: vi.fn().mockResolvedValue({
        ok: true,
        data: { content: '# 제목\n\n[[naming-convention]] 참고', frontmatter: { title: '테스트' } },
      }),
      resolveLink: vi.fn().mockResolvedValue({ ok: true, data: '/wiki/naming-convention.md' }),
    } as never;
    render(<DocViewer docPath="/wiki/doc.md" onNavigate={vi.fn()} onAsk={vi.fn()} />);
    await waitFor(() => expect(screen.getByText('제목')).toBeInTheDocument());
    expect(screen.getByRole('button', { name: 'naming-convention' })).toBeInTheDocument();
  });
});
```

- [ ] **Step 3: 실패 확인**

Run: `pnpm vitest run src/wiki/views/doc-viewer.test.tsx`
Expected: FAIL

- [ ] **Step 4: 구현**

```tsx
// src/wiki/views/doc-viewer.tsx
import { useEffect, useState } from 'react';
import Markdown from 'react-markdown';
import remarkGfm from 'remark-gfm';
import { wikiApi } from '../api';
import type { DocContent } from '../shared/types';

// [[링크]]를 마크다운 렌더 전에 전용 마커로 치환하고 커스텀 컴포넌트로 렌더한다.
function replaceWikilinks(md: string): string {
  return md.replace(/\[\[([^\]|]+)(\|[^\]]+)?\]\]/g, (_m, name: string, label?: string) => {
    const text = label ? label.slice(1) : name;
    return `[${text}](wikilink:${encodeURIComponent(name)})`;
  });
}

export function DocViewer(props: {
  docPath: string;
  onNavigate: (path: string) => void;
  onAsk: (docPath: string) => void;
}) {
  const [doc, setDoc] = useState<DocContent | null>(null);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    setDoc(null);
    void wikiApi()
      .readDoc(props.docPath)
      .then((r) => (r.ok ? setDoc(r.data) : setError(r.error.message)));
  }, [props.docPath]);

  const followLink = async (name: string) => {
    const r = await wikiApi().resolveLink(name);
    if (r.ok && r.data) props.onNavigate(r.data);
  };

  if (error) return <div role="alert">{error}</div>;
  if (!doc) return <div>불러오는 중</div>;

  return (
    <article className="prose max-w-none p-4">
      <div className="mb-2 flex gap-2">
        <button onClick={() => props.onAsk(props.docPath)}>에이전트에 질문</button>
        <button onClick={() => void wikiApi().openInEditor(props.docPath)}>에디터에서 열기</button>
        <button onClick={() => void navigator.clipboard.writeText(props.docPath)}>경로 복사</button>
      </div>
      {doc.frontmatter && (
        <details className="mb-2">
          <summary>{String(doc.frontmatter.title ?? '메타')}</summary>
          <pre>{JSON.stringify(doc.frontmatter, null, 2)}</pre>
        </details>
      )}
      <Markdown
        remarkPlugins={[remarkGfm]}
        components={{
          a: ({ href, children }) =>
            href?.startsWith('wikilink:') ? (
              <button onClick={() => void followLink(decodeURIComponent(href.slice(9)))}>{children}</button>
            ) : (
              <a href={href} target="_blank" rel="noreferrer">{children}</a>
            ),
        }}
      >
        {replaceWikilinks(doc.content)}
      </Markdown>
    </article>
  );
}
```

```tsx
// src/wiki/views/tree-sidebar.tsx
import { useEffect, useState } from 'react';
import { wikiApi } from '../api';
import type { TreeNode } from '../shared/types';

function Node({ node, onSelect }: { node: TreeNode; onSelect: (p: string) => void }) {
  const [open, setOpen] = useState(false);
  if (node.type === 'file') {
    return (
      <button className="block w-full text-left" onClick={() => onSelect(node.path)}>
        {node.name.replace(/\.md$/, '')}
      </button>
    );
  }
  return (
    <div>
      <button className="block w-full text-left font-medium" onClick={() => setOpen(!open)}>
        {open ? '▾' : '▸'} {node.name}
      </button>
      {open && <div className="pl-3">{node.children?.map((c) => <Node key={c.path} node={c} onSelect={onSelect} />)}</div>}
    </div>
  );
}

export function TreeSidebar({ onSelect }: { onSelect: (path: string) => void }) {
  const [tree, setTree] = useState<TreeNode | null>(null);
  useEffect(() => {
    void wikiApi().tree().then((r) => r.ok && setTree(r.data));
  }, []);
  if (!tree) return <div>트리 불러오는 중</div>;
  return <nav className="w-56 overflow-auto border-r p-2">{tree.children?.map((c) => <Node key={c.path} node={c} onSelect={onSelect} />)}</nav>;
}
```

`wiki-panel.tsx`의 자리표시 div를 두 컴포넌트로 교체한다.

- [ ] **Step 5: 통과 확인·커밋**

Run: `pnpm vitest run src/wiki/views/doc-viewer.test.tsx`
Expected: PASS

```bash
git add src/wiki/views/ src/wiki/wiki-panel.tsx
git commit -m "feat(wiki): 트리 사이드바와 문서 뷰어 추가"
```

---

### Task 14: 검색 화면과 에이전트 질문 연결

**Files:**
- Create: `src/wiki/views/search-view.tsx`, `src/wiki/views/ask-dialog.tsx`
- Modify: `src/wiki/wiki-panel.tsx`
- Test: `src/wiki/views/search-view.test.tsx`

**Interfaces:**
- Consumes: Task 12의 `wikiApi`, Task 3의 `SearchHit`
- Produces:
  - `SearchView({ onOpenDoc: (path: string) => void })` 다중 선택 + "선택 문서로 질문"
  - `AskDialog({ docPaths: string[]; open: boolean; onClose: () => void })` 질문 입력 → `askAgent` 호출

- [ ] **Step 1: 실패하는 테스트 작성**

```tsx
// src/wiki/views/search-view.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { SearchView } from './search-view';

const HITS = [
  {
    path: '/wiki/20_wiki/operations/commit-convention.md',
    source: 'wiki', title: '커밋 컨벤션', line: 5,
    snippet: 'subject는 한국어 명사형으로 쓴다', highlights: [], score: 100,
  },
];

describe('SearchView', () => {
  it('검색 결과를 출처 배지와 함께 렌더한다', async () => {
    window.whiteSnakeWiki = {
      search: vi.fn().mockResolvedValue({ ok: true, data: HITS }),
    } as never;
    render(<SearchView onOpenDoc={vi.fn()} />);
    await userEvent.type(screen.getByRole('searchbox'), '커밋');
    await waitFor(() => expect(screen.getByText('커밋 컨벤션')).toBeInTheDocument());
    expect(screen.getByText('wiki')).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: 실패 확인**

Run: `pnpm vitest run src/wiki/views/search-view.test.tsx`
Expected: FAIL

- [ ] **Step 3: 구현**

```tsx
// src/wiki/views/search-view.tsx
import { useEffect, useRef, useState } from 'react';
import { wikiApi } from '../api';
import type { SearchHit } from '../shared/types';
import { AskDialog } from './ask-dialog';

export function SearchView({ onOpenDoc }: { onOpenDoc: (path: string) => void }) {
  const [query, setQuery] = useState('');
  const [hits, setHits] = useState<SearchHit[]>([]);
  const [selected, setSelected] = useState<Set<string>>(new Set());
  const [askOpen, setAskOpen] = useState(false);
  const timer = useRef<ReturnType<typeof setTimeout>>(undefined);

  useEffect(() => {
    clearTimeout(timer.current);
    if (!query.trim()) return setHits([]);
    timer.current = setTimeout(() => {
      void wikiApi().search({ query }).then((r) => r.ok && setHits(r.data));
    }, 200);
    return () => clearTimeout(timer.current);
  }, [query]);

  const toggle = (path: string) => {
    const next = new Set(selected);
    next.has(path) ? next.delete(path) : next.add(path);
    setSelected(next);
  };

  return (
    <div className="flex-1 overflow-auto p-4">
      <input
        type="search" role="searchbox" value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="위키·프로젝트 문서 검색" className="mb-3 w-full border p-2"
      />
      {selected.size > 0 && (
        <button className="mb-2" onClick={() => setAskOpen(true)}>
          선택 문서 {selected.size}개로 질문
        </button>
      )}
      <ul>
        {hits.map((h) => (
          <li key={h.path + h.line} className="mb-2 flex items-start gap-2">
            <input type="checkbox" checked={selected.has(h.path)} onChange={() => toggle(h.path)} />
            <div>
              <button className="font-medium" onClick={() => onOpenDoc(h.path)}>{h.title}</button>
              <span className="ml-2 rounded border px-1 text-xs">{h.source === 'wiki' ? 'wiki' : h.projectName}</span>
              <p className="text-sm">{h.snippet}</p>
            </div>
          </li>
        ))}
      </ul>
      <AskDialog docPaths={[...selected]} open={askOpen} onClose={() => setAskOpen(false)} />
    </div>
  );
}
```

```tsx
// src/wiki/views/ask-dialog.tsx
import { useState } from 'react';
import { wikiApi } from '../api';

export function AskDialog(props: { docPaths: string[]; open: boolean; onClose: () => void }) {
  const [question, setQuestion] = useState('');
  const [error, setError] = useState<string | null>(null);

  if (!props.open) return null;

  const ask = async () => {
    const r = await wikiApi().askAgent({ question, docPaths: props.docPaths });
    if (r.ok) {
      props.onClose();
    } else {
      // 폴백: 프롬프트 클립보드 복사 안내는 main 쪽 폴백 결과 메시지를 그대로 표시
      setError(r.error.message);
    }
  };

  return (
    <div role="dialog" className="fixed inset-0 grid place-items-center bg-black/40">
      <div className="w-[480px] rounded bg-white p-4">
        <h2 className="mb-2 font-medium">에이전트에 질문</h2>
        <p className="mb-2 text-sm">첨부 문서 {props.docPaths.length}개</p>
        <textarea className="mb-2 w-full border p-2" rows={4} value={question} onChange={(e) => setQuestion(e.target.value)} />
        {error && <p role="alert" className="mb-2 text-sm">{error}</p>}
        <div className="flex justify-end gap-2">
          <button onClick={props.onClose}>취소</button>
          <button disabled={!question.trim()} onClick={() => void ask()}>질문</button>
        </div>
      </div>
    </div>
  );
}
```

`wiki-panel.tsx`에 검색 뷰 라우팅과 DocViewer의 `onAsk` → AskDialog 연결을 추가한다.

- [ ] **Step 4: 통과 확인·커밋**

Run: `pnpm vitest run src/wiki/views/search-view.test.tsx`
Expected: PASS

```bash
git add src/wiki/views/ src/wiki/wiki-panel.tsx
git commit -m "feat(wiki): 검색 화면과 에이전트 질문 다이얼로그 추가"
```

---

### Task 15: 프로젝트 목록·셋업 마법사·온보딩·설정

**Files:**
- Create: `src/wiki/views/projects-view.tsx`, `src/wiki/views/setup-wizard.tsx`, `src/wiki/views/onboarding.tsx`, `src/wiki/views/wiki-settings.tsx`
- Modify: `src/wiki/wiki-panel.tsx`
- Test: `src/wiki/views/setup-wizard.test.tsx`

**Interfaces:**
- Consumes: Task 12의 `wikiApi`, Task 3의 `SetupPlan`·`SetupReport`·`VerifyCheck`
- Produces:
  - `ProjectsView({ onSetup: (projectPath: string) => void })` 목록 + 상태 배지 + 추가/제거
  - `SetupWizard({ projectPath: string; onDone: () => void })` preview 계획표 → 실행 → 리포트 + verify
  - `Onboarding({ onInstalled: () => void })` repoUrl·경로 확인 → install
  - `WikiSettings()` 설정 4개 필드 편집

- [ ] **Step 1: 실패하는 테스트 작성**

```tsx
// src/wiki/views/setup-wizard.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { SetupWizard } from './setup-wizard';

const PLAN = {
  projectPath: '/p',
  items: [
    { key: 'symlink', action: 'create', reason: '링크 없음', enabledByDefault: true },
    { key: 'worklog', action: 'propose', reason: '사용자 동의 시에만 생성', enabledByDefault: false },
  ],
};

describe('SetupWizard', () => {
  it('계획표를 렌더하고 worklog는 기본 해제', async () => {
    window.whiteSnakeWiki = {
      previewSetup: vi.fn().mockResolvedValue({ ok: true, data: PLAN }),
      runSetup: vi.fn().mockResolvedValue({ ok: true, data: { projectPath: '/p', items: [{ key: 'symlink', state: 'done' }] } }),
      verifyProject: vi.fn().mockResolvedValue({ ok: true, data: [] }),
    } as never;
    render(<SetupWizard projectPath="/p" onDone={vi.fn()} />);
    await waitFor(() => expect(screen.getByText('링크 없음')).toBeInTheDocument());
    const boxes = screen.getAllByRole('checkbox');
    expect((boxes[0] as HTMLInputElement).checked).toBe(true);
    expect((boxes[1] as HTMLInputElement).checked).toBe(false);
    await userEvent.click(screen.getByRole('button', { name: '실행' }));
    await waitFor(() => expect(window.whiteSnakeWiki.runSetup).toHaveBeenCalledWith({ projectPath: '/p', enabled: ['symlink'] }));
  });
});
```

- [ ] **Step 2: 실패 확인**

Run: `pnpm vitest run src/wiki/views/setup-wizard.test.tsx`
Expected: FAIL

- [ ] **Step 3: 구현**

```tsx
// src/wiki/views/setup-wizard.tsx
import { useEffect, useState } from 'react';
import { wikiApi } from '../api';
import type { SetupItemKey, SetupPlan, SetupReport, VerifyCheck } from '../shared/types';

const LABELS: Record<SetupItemKey, string> = {
  symlink: '심볼릭링크',
  gitignore: '.gitignore 등록',
  agents: 'AGENTS.md 생성',
  claude: 'CLAUDE.md 생성',
  worklog: 'docs/worklog.md 생성',
};

export function SetupWizard({ projectPath, onDone }: { projectPath: string; onDone: () => void }) {
  const [plan, setPlan] = useState<SetupPlan | null>(null);
  const [enabled, setEnabled] = useState<Set<SetupItemKey>>(new Set());
  const [report, setReport] = useState<SetupReport | null>(null);
  const [checks, setChecks] = useState<VerifyCheck[] | null>(null);

  useEffect(() => {
    void wikiApi().previewSetup(projectPath).then((r) => {
      if (!r.ok) return;
      setPlan(r.data);
      setEnabled(new Set(r.data.items.filter((i) => i.enabledByDefault).map((i) => i.key)));
    });
  }, [projectPath]);

  const run = async () => {
    const r = await wikiApi().runSetup({ projectPath, enabled: [...enabled] });
    if (!r.ok) return;
    setReport(r.data);
    const v = await wikiApi().verifyProject(projectPath);
    if (v.ok) setChecks(v.data);
  };

  if (!plan) return <div>계획 계산 중</div>;

  return (
    <div className="p-4">
      <h2 className="mb-3 font-medium">셋업 계획: {projectPath}</h2>
      <ul className="mb-3">
        {plan.items.map((i) => (
          <li key={i.key} className="mb-1 flex items-center gap-2">
            <input
              type="checkbox"
              checked={enabled.has(i.key)}
              disabled={i.action === 'skip'}
              onChange={() => {
                const next = new Set(enabled);
                next.has(i.key) ? next.delete(i.key) : next.add(i.key);
                setEnabled(next);
              }}
            />
            <span>{LABELS[i.key]}</span>
            <span className="text-sm text-gray-500">{i.action} · {i.reason}</span>
          </li>
        ))}
      </ul>
      {!report && <button onClick={() => void run()}>실행</button>}
      {report && (
        <div>
          <h3 className="font-medium">결과</h3>
          <ul>{report.items.map((i) => <li key={i.key}>{LABELS[i.key]}: {i.state}{i.message ? `, ${i.message}` : ''}</li>)}</ul>
        </div>
      )}
      {checks && (
        <div className="mt-3">
          <h3 className="font-medium">검증</h3>
          <ul>{checks.map((c) => <li key={c.key}>{c.pass ? '✓' : '✗'} {c.label}</li>)}</ul>
          <button className="mt-2" onClick={onDone}>완료</button>
        </div>
      )}
    </div>
  );
}
```

ProjectsView·Onboarding·WikiSettings도 같은 패턴으로 작성한다. 핵심 요구:

```tsx
// src/wiki/views/projects-view.tsx 핵심
// - listProjects로 목록, 상태 배지 색: linked 초록, broken 빨강, unlinked 노랑, missing 회색
// - "폴더 추가" 버튼: Electron dialog로 폴더 선택(wiki:add-project는 경로 문자열 수신)
// - 각 행: verify 재실행 버튼, 셋업 버튼(onSetup), 제거 버튼
```

```tsx
// src/wiki/views/onboarding.tsx 핵심
// - status.installed false일 때 표시. repoUrl·localPath 입력 초기값 config
// - "설치" 클릭: updateConfig 후 install 호출, 성공 시 onInstalled()
// - 실패 시 error.message 그대로 표시 + 재시도 버튼
```

```tsx
// src/wiki/views/wiki-settings.tsx 핵심
// - getConfig로 4개 필드(repoUrl·localPath·linkName·defaultAgent) 폼
// - 저장 시 updateConfig. localPath 변경 시 "기존 위키를 옮기지 않음" 경고 문구 표시
```

- [ ] **Step 4: 통과 확인·커밋**

Run: `pnpm vitest run src/wiki/views/setup-wizard.test.tsx`
Expected: PASS

```bash
git add src/wiki/views/ src/wiki/wiki-panel.tsx
git commit -m "feat(wiki): 프로젝트 목록·셋업 마법사·온보딩·설정 화면 추가"
```

---

### Task 16: 브랜딩 교체

**Files:**
- Modify: `package.json`(name·productName), electron-builder 설정(appId·아이콘), 앱 메뉴·창 제목 (Task 2 경로 매핑 참조)
- Create: `resources/white-snake-icon.icns`. 기존 white-snake 아이콘 재사용 또는 신규 제작

**Interfaces:**
- Produces: 앱 이름 White Snake, identifier `ai.cnai.white-snake`, 자동 업데이트 비활성.

- [ ] **Step 1: 교체 지점 목록화**

```bash
grep -rn "Orca" package.json electron-builder* --include="*.json" --include="*.yml" --include="*.ts" | grep -iv "orca-session"
grep -rn "autoUpdater\|update-electron-app" -l --include="*.ts"
```

- [ ] **Step 2: 교체 실행**

- `productName: "White Snake"`, `appId: "ai.cnai.white-snake"`.
- 창 제목·About 메뉴 문자열 교체.
- 자동 업데이트 코드가 있으면 호출부를 조건 분기로 비활성화. 삭제하지 않는다. upstream merge 충돌을 줄이기 위해서다.
- LICENSE에 Orca 저작권 고지 유지 확인.

- [ ] **Step 3: 확인·커밋**

`pnpm dev` 부팅 → 창 제목 White Snake 확인.

```bash
git add -A && git commit -m "chore(brand): 앱 이름·identifier White Snake로 교체"
```

---

### Task 17: 스모크 체크리스트·DMG·worklog

**Files:**
- Create: `docs/smoke-checklist.md`
- Modify: `docs/worklog.md`

**Interfaces:**
- Produces: 수동 검증 절차 문서, 설치 가능한 DMG, worklog 항목.

- [ ] **Step 1: 스모크 체크리스트 작성**

```markdown
# 스모크 체크리스트

upstream merge 후와 릴리즈 전에 전부 수동 실행한다.

## Orca 원본 무손상
- [ ] 앱 부팅
- [ ] 에이전트 세션 생성·터미널 동작
- [ ] worktree 생성·diff 뷰

## Wiki 기능
- [ ] Wiki 패널 진입, 트리 표시
- [ ] 문서 열람, wikilink 이동, frontmatter 카드
- [ ] 검색: 한국어 질의로 위키·프로젝트 문서 반환
- [ ] 위키 미설치 상태에서 온보딩 → clone → 열람. localPath를 임시 폴더로 바꿔 재현한다
- [ ] 프로젝트 등록 → 셋업 preview → run → verify 전부 초록
- [ ] 셋업 2회째: 전부 skip, 기존 파일 무변경
- [ ] 검색 결과 선택 → 질문 → 에이전트 세션 생성, 답변이 문서 근거 포함
- [ ] sync: remoteAhead 배지 → pull 성공 / 로컬 변경 시 안내 후 중단
```

- [ ] **Step 2: 체크리스트 전체 실행**

전 항목 통과할 때까지 수정. 실패 항목은 해당 태스크로 돌아가 고친다.

- [ ] **Step 3: DMG 빌드**

```bash
pnpm build   # Orca 빌드 스크립트 이름은 package.json에서 확인
```

Expected: dist 폴더에 .dmg 산출. ad-hoc 서명으로 로컬 설치 확인.

- [ ] **Step 4: worklog 기재·커밋**

`docs/worklog.md` 최신 항목 추가. log-writing-guide 형식:

```text
YYYY-MM-DD (정회석) — Orca 포크에 Wiki 모듈 구현. 검색·셋업·에이전트 질문 동작 확인, DMG 산출. version 0.2.0.
```

```bash
git add docs/ && git commit -m "docs: 스모크 체크리스트와 worklog 추가"
```

---

## Self-Review 기록

- 스펙 커버리지 대응표:

| 스펙 | 태스크 |
| --- | --- |
| §2 아키텍처 | Task 1·2·11·12 |
| §3 데이터 모델 | Task 3·4 |
| §4 IPC | Task 11 |
| §5 검색 | Task 8·14 |
| §6 셋업·온보딩 | Task 9·15 |
| §7 UI·shadcn | Task 12~15 |
| §8 에러 처리 | 각 서비스 태스크 + Task 11 응답 봉투 |
| §9 테스트 | 전 태스크 TDD + Task 17 스모크 |
| §10 배포·브랜딩 | Task 16·17 |
| §11 성공 기준 | Task 17 체크리스트와 1:1 대응 |
| §12 조사 | Task 2 |
| §13 범위 밖 | 준수 확인 |

- 미해결 의존: Orca 내부 API 3종, 곧 패널 등록·preload 패턴·세션 생성은 Task 2가 실증 후 문서화하고 Task 11·12가 소비한다. 실증 실패 시 사용자 보고 후 중단이 계획된 동작이다.
- 타입 일관성: 채널명·타입명은 Task 3과 Task 11·12 선언이 일치함을 확인.
