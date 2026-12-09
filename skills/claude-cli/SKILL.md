---
name: claude-cli
description: 오케스트레이션 중 다른 에이전트나 셸에서 Claude Code CLI(`claude`)를 비대화형으로 호출해 분석, 구현, 코드 리뷰를 위임할 때 사용한다. `claude -p`, 권한 모드, 출력 형식, 세션 제어 기준이 필요할 때 사용한다.
---

# Claude CLI

메인 에이전트가 `claude` CLI를 비대화형 하위 작업자로 호출해 분석, 구현, 검증, 리뷰를 위임할 때 사용하는 실행 가이드다. 세부 플래그와 최신 옵션은 `claude --help`로 확인한다.

## 기본 실행

비대화형 실행에는 `-p`(`--print`)를 사용한다. `stdin` 파이프 입력을 자동으로 함께 받는다.

```bash
# 작업 위임·분석·검증 (최소 auto 모드 이상 사용)
claude -p "원인을 분석하고 수정한 뒤 관련 테스트 결과를 보고해줘" --permission-mode auto

# stdin으로 diff를 넘겨 일회성 리뷰 실행
git diff main | claude -p "실제 버그와 회귀 위험 중심으로 리뷰해줘" --permission-mode auto --no-session-persistence

# JSON 출력으로 session_id와 결과 메타데이터 수집
claude -p "변경 영향 범위를 정리해줘" --permission-mode auto --output-format json

# 이전 세션 이어가기
claude -r <session-id> -p "방금 제안한 2번 방안으로 패치를 작성해줘" --permission-mode auto
```

## 핵심 옵션

- `--permission-mode`: 최소 `auto` 이상을 지정한다. 권한 제한 없이 실행해야 하는 격리 환경에서는 `bypassPermissions`(`--dangerously-skip-permissions`)를 사용한다.
- `--output-format <text|json|stream-json>`: 출력 형식을 지정한다. `json`은 `result`, `session_id`, `is_error` 등 메타데이터를 포함한 단일 객체를 반환하고, `stream-json`은 `--verbose`와 함께 지정한다.
- `--add-dir <dir>`: 추가 작업 디렉터리를 지정한다(현재 권한 모드가 함께 적용된다).
- `--no-session-persistence` / `-c`, `-r <session-id>`: 일회성 실행과 세션 재개를 제어한다.
- 그 밖의 옵션과 최신 문법은 실행 전 `claude --help`로 확인한다.

## 오케스트레이션 원칙

- 비대화형 실행이 권한 승인이나 쓰기 제한으로 막히지 않도록 최소 `--permission-mode auto` 이상으로 실행한다.
- 사용자가 명시적으로 요청하지 않는 한 `--model`, `--effort`로 기본 모델과 추론 강도를 바꾸지 않는다.
- 일회성 서브태스크에는 `--no-session-persistence`를 붙여 세션 목록 오염을 줄이고, 후속 턴이 필요할 때만 `--output-format json`에서 `session_id`를 받아 `-r`로 이어간다.
- 여러 `claude` 프로세스를 병렬 실행할 때는 작업 대상 범위나 `git worktree`를 분리한다.
- 작업이 끝나면 `git diff`와 테스트 결과로 실제 변경을 직접 확인하고, 리뷰 의견은 수정 가치가 높은 항목만 선별해 반영한다.
