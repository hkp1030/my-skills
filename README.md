# My Skills

Codex, Claude Code, Antigravity에서 사용하는 개인 스킬을 관리하는 저장소입니다.

## 포함된 스킬

### `agy-cli`

오케스트레이션 중 Antigravity CLI(`agy`)를 비대화형으로 호출해 분석, 구현, 리뷰를 위임할 때 사용하는 스킬입니다.

- `agy -p` 비대화형 실행과 최소 `--mode auto` 이상 실행 기준
- `--output-format`, `--add-dir`, `-c`/`-r` 대화 재개 등 핵심 옵션 정리
- 세부 플래그와 서브커맨드는 `agy --help`로 확인
- 병렬 위임 시 작업 범위 분리와 결과 검증 원칙

### `claude-cli`

오케스트레이션 중 Claude Code CLI(`claude`)를 비대화형으로 호출해 분석, 구현, 리뷰를 위임할 때 사용하는 스킬입니다.

- `claude -p` 비대화형 실행과 최소 `--permission-mode auto` 이상 실행 기준
- `stdin` 파이프, `--output-format json`, `--no-session-persistence`, `-r` 세션 제어
- 세부 플래그는 `claude --help`로 확인
- 병렬 위임 시 작업 범위 분리와 결과 선별 반영 원칙

### `codex-cli`

오케스트레이션 중 Codex CLI(`codex`)를 비대화형으로 호출해 분석, 구현, 코드 리뷰를 위임할 때 사용하는 스킬입니다.

- `codex exec`, `codex exec review` 비대화형 실행과 최소 `-s workspace-write` 이상 실행 기준
- `stdin` 전달, `-o`, `--json`, `codex exec resume` 등 핵심 옵션 정리
- 세부 플래그와 서브커맨드는 `codex --help` / `codex exec --help`로 확인
- 병렬 위임 시 작업 범위 분리와 리뷰 항목 선별 반영 원칙

### `django-orm-query-tuning`

Django ORM `QuerySet`의 성능을 개선하되 결과 동일성을 유지해야 하는 작업에 사용하는 스킬입니다.

- `django shell`에서 대표 쿼리를 재현
- `QuerySet.explain()`으로 실행 계획 비교
- 인덱스 변경 필요 여부 판단
- 결과 동일성 검증 범위 기록

### `readable-code-style`

코드 가독성을 높이기 위한 단순화와 정리에 사용하는 스킬입니다.

- 복잡한 분기와 중첩 축소
- 과도한 구조화와 불필요한 방어 코드 제거
- 직접적이고 읽기 쉬운 흐름 우선
- 명시적으로 `$readable-code-style`(Codex) 또는 `/readable-code-style`(Claude Code, Antigravity)로 호출

### `write-focused-tests`

테스트 대상 모듈의 범위 안에서 꼭 필요한 테스트만 작성하기 위한 원칙 스킬입니다.

- 대상 모듈의 책임 범위 안에서만 검증
- 라이브러리·프레임워크 동작을 다시 확인하는 테스트 제외
- 기존 테스트와 중복되는 테스트 추가 방지
- 구현 세부가 아닌 관찰 가능한 동작 검증

### `write-polished-docs`

문서 초안과 검토 내용을 최종 독자가 읽을 수 있는 문장으로 정리하는 스킬입니다.

- 대화와 검토 흔적 제거
- 사실, 결정, 근거 중심의 문서 재구성
- 중복 설명 정리
- 요구사항, 설계 문서, 회의 메모 등 문서 유형별 구조화

## 디렉터리 구조

```text
.
├── README.md
└── skills
    ├── agy-cli
    │   ├── SKILL.md
    │   └── agents
    │       └── openai.yaml
    ├── claude-cli
    │   ├── SKILL.md
    │   └── agents
    │       └── openai.yaml
    ├── codex-cli
    │   ├── SKILL.md
    │   └── agents
    │       └── openai.yaml
    ├── django-orm-query-tuning
    │   ├── SKILL.md
    │   └── agents
    │       └── openai.yaml
    ├── readable-code-style
    │   ├── SKILL.md
    │   └── agents
    │       └── openai.yaml
    ├── write-focused-tests
    │   ├── SKILL.md
    │   └── agents
    │       └── openai.yaml
    └── write-polished-docs
        ├── SKILL.md
        └── agents
            └── openai.yaml
```

## 사용 방법

필요한 스킬 디렉터리를 각 도구의 스킬 디렉터리로 복사해서 사용합니다.

### Codex

```bash
mkdir -p ~/.codex/skills
cp -R skills/agy-cli ~/.codex/skills/
cp -R skills/claude-cli ~/.codex/skills/
cp -R skills/codex-cli ~/.codex/skills/
cp -R skills/django-orm-query-tuning ~/.codex/skills/
cp -R skills/readable-code-style ~/.codex/skills/
cp -R skills/write-focused-tests ~/.codex/skills/
cp -R skills/write-polished-docs ~/.codex/skills/
```

### Claude Code

```bash
mkdir -p ~/.claude/skills
cp -R skills/agy-cli ~/.claude/skills/
cp -R skills/claude-cli ~/.claude/skills/
cp -R skills/codex-cli ~/.claude/skills/
cp -R skills/django-orm-query-tuning ~/.claude/skills/
cp -R skills/readable-code-style ~/.claude/skills/
cp -R skills/write-focused-tests ~/.claude/skills/
cp -R skills/write-polished-docs ~/.claude/skills/
```

Claude Code는 `SKILL.md`의 frontmatter(`name`, `description`)만으로 스킬을 인식하며, 함께 복사되는 `agents/openai.yaml`은 사용하지 않고 무시합니다.

### Antigravity

```bash
mkdir -p ~/.gemini/config/skills
cp -R skills/agy-cli ~/.gemini/config/skills/
cp -R skills/claude-cli ~/.gemini/config/skills/
cp -R skills/codex-cli ~/.gemini/config/skills/
cp -R skills/django-orm-query-tuning ~/.gemini/config/skills/
cp -R skills/readable-code-style ~/.gemini/config/skills/
cp -R skills/write-focused-tests ~/.gemini/config/skills/
cp -R skills/write-polished-docs ~/.gemini/config/skills/
```

`~/.gemini/config/skills/`는 Antigravity CLI(`agy`), 데스크톱 앱, IDE가 함께 읽는 전역 스킬 디렉터리입니다. 실행 중인 `agy` 세션에는 `/skills reload`로 반영합니다.

Antigravity도 `SKILL.md`의 frontmatter(`name`, `description`)만으로 스킬을 인식하며, 함께 복사되는 `agents/openai.yaml`은 사용하지 않고 무시합니다.

## 관리 원칙

- 스킬은 `skills/` 아래에서 디렉터리 단위로 관리합니다.
- 스킬 설명 변경은 `SKILL.md`에서 관리합니다. `SKILL.md`는 Codex, Claude Code, Antigravity가 공통으로 사용합니다.
- 에이전트 설정 변경은 `agents/` 아래에서 관리합니다. `agents/openai.yaml`은 Codex 전용 인터페이스 파일입니다.
