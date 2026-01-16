# Mastermind

여러 프로젝트의 진행 상황을 세션 분석을 통해 추적하는 Claude Code 플러그인입니다.

## 주요 기능

Mastermind는 Claude Code 대화 기록을 분석하여 구조화된 리포트를 생성합니다:

- **작업 내역 추적**: 여러 프로젝트에서 수행한 작업 기록
- **의사결정 기록**: 기술적 선택과 그 이유 보존
- **패턴 발견**: 작업 방식에서 나타나는 패턴 파악
- **컨텍스트 유지**: 프로젝트 간 전환 시에도 맥락 유지

모든 데이터는 마크다운 파일로 저장되어 Obsidian이나 일반 텍스트 에디터에서 사용할 수 있습니다.

## 사전 요구사항

- [Claude Code](https://claude.ai/code) 설치
- JSON 처리를 위한 `jq`: `brew install jq` (macOS) 또는 `apt install jq` (Linux)

## 설치

### GitHub에서 설치

```bash
# 저장소 클론
git clone https://github.com/mconcat/mastermind
cd mastermind

# 플러그인 설치
/plugin install mm@mastermind
```

### 개발용

```bash
# 현재 세션에서만 플러그인 로드
claude --plugin ./path/to/mastermind
```

## 빠른 시작

```bash
# 1. 볼트 초기화 (모든 mastermind 데이터 저장 위치)
/mm:init ~/Documents/vault

# 2. 추적할 프로젝트 등록
/mm:add my-webapp ~/projects/my-webapp
/mm:add rust-lib ~/projects/rust-lib

# 3. Claude Code 세션 기록 동기화
/mm:sync

# 4. 프로젝트 상태 확인
/mm:overview
```

## 명령어

| 명령어 | 설명 |
|--------|------|
| `/mm:init <볼트-경로>` | 새 볼트 초기화 |
| `/mm:add <이름> <경로>` | 모니터링할 프로젝트 등록 |
| `/mm:sync [프로젝트]` | 새 세션 분석 및 리포트 생성 |
| `/mm:overview` | 전체 프로젝트 대시보드 |
| `/mm:status <프로젝트>` | 특정 프로젝트 상세 보기 |
| `/mm:plan [프로젝트]` | 프로젝트 스펙 생성/수정 |
| `/mm:daily` | 크로스 프로젝트 일일 다이제스트 생성 |

**모든 명령어는 어느 디렉토리에서든 실행 가능합니다.**

## 볼트 구조

`/mm:init` 실행 후 볼트 구조:

```
vault/
├── config.yaml                     # 프로젝트 레지스트리
├── state/
│   └── sync-state.yaml             # 동기화 추적
├── projects/
│   └── my-webapp/
│       ├── spec.md                 # 프로젝트 명세
│       ├── status.md               # 현재 상태 요약
│       └── sessions/
│           ├── 2026-01-15-implementing-auth.md
│           └── 2026-01-16-fixing-token-refresh.md
└── daily/
    └── 2026-01-16.md               # 일일 다이제스트
```

세션 리포트는 정렬과 검색이 쉽도록 `YYYY-MM-DD-제목.md` 형식으로 명명됩니다.

## 세션 리포트

리포트는 Claude Code 대화에서 자동으로 생성됩니다. 각 리포트에 포함되는 내용:

- **요약**: 세션에서 달성한 것
- **의사결정**: 기술적 선택과 근거
- **문제 및 해결**: 발생한 문제와 해결 방법
- **배운 점**: 향후 작업을 위한 인사이트
- **미완료 작업**: 남은 할 일

리포트는 딱딱한 템플릿이 아닌 읽기 쉬운 내러티브 형식으로 작성됩니다.

### 리포트 예시

```markdown
# JWT 인증 구현

**프로젝트**: my-webapp
**날짜**: 2026-01-15
**세션 ID**: `a1b2c3d4-...`

이 세션에서는 JWT 기반 인증을 추가하는 작업을 진행했습니다. 구현은
순조롭게 진행되다가 토큰 갱신에서 문제가 발생했습니다—페이지 새로고침 시
사용자가 로그아웃되는 현상이 있었습니다.

**해결책**: 리프레시 토큰을 localStorage 대신 httpOnly 쿠키에 저장.
이를 통해 세션 지속성을 유지하면서 XSS 공격을 방지할 수 있습니다.

**배운 점**:
- 인증 상태는 AuthContext 프로바이더에서 관리
- 인증 플로우 디버깅에는 브라우저 개발자 도구의 네트워크 탭이 필수
```

## 워크플로우

1. **평소처럼 작업**: Claude Code로 프로젝트 개발
2. **주기적으로 동기화**: 작업 세션 종료 시 `/mm:sync` 실행
3. **리포트 검토**: `projects/*/sessions/`에서 인사이트 확인
4. **스펙 업데이트**: 프로젝트 방향이 바뀌면 `/mm:plan` 사용
5. **일일 다이제스트**: 크로스 프로젝트 요약을 위해 `/mm:daily` 실행

## 설정

### 볼트 위치

`~/.claude/mastermind.local.md`에 저장:

```markdown
# Mastermind Configuration
vault: ~/Documents/vault
```

### 프로젝트 레지스트리

볼트의 `config.yaml`:

```yaml
projects:
  my-webapp:
    path: ~/projects/my-webapp
    description: React 웹 애플리케이션
  rust-lib:
    path: ~/projects/rust-lib
    description: 데이터 처리 라이브러리
```

## 작동 원리

1. Claude Code는 대화를 `~/.claude/projects/`에 저장합니다
2. `/mm:sync`가 새 세션을 발견하고 핵심 내용만 필터링합니다
3. 분석 에이전트가 각 세션을 읽고 내러티브 리포트를 생성합니다
4. 리포트는 타임스탬프와 설명적인 제목으로 볼트에 저장됩니다
5. 상태 추적으로 이후 동기화 시 새로운 내용만 처리됩니다

## 팁

- **정기적으로 동기화**: 각 작업 세션 종료 시 `/mm:sync` 실행
- **스펙 최신 유지**: 스펙은 프로젝트 방향의 원천(source of truth)
- **리포트 읽기**: 작업 중에는 눈치채지 못한 패턴을 발견할 수 있습니다
- **Obsidian과 함께 사용**: 볼트는 단순한 마크다운—리포트 간 자유롭게 링크 가능

## 라이선스

MIT
