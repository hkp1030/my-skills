---
name: codex-cli
description: 오케스트레이션 중 다른 에이전트나 셸에서 OpenAI Codex CLI(`codex`)를 비대화형으로 호출해 분석, 구현, 코드 리뷰를 위임할 때 사용한다. `codex exec`, `codex exec review`, 샌드박스 기준, 세션 재개, 결과 수집 기준이 필요할 때 사용한다.
---

# Codex CLI

메인 에이전트가 `codex` CLI를 비대화형 하위 작업자로 호출해 분석, 구현, 검증, 리뷰를 위임할 때 사용하는 실행 가이드다. 세부 플래그와 서브커맨드 사용법은 `codex --help`, `codex exec --help`, `codex exec review --help`로 확인한다.

## 기본 실행

비대화형 실행에는 `codex exec`(단축 `codex e`)를 사용한다. 진행 로그는 `stderr`, 최종 응답은 `stdout`으로 출력된다.

```bash
# 작업 위임·분석·검증 (최소 workspace-write 이상 사용)
codex exec -s workspace-write "원인을 분석하고 수정한 뒤 관련 테스트 결과를 보고해줘"

# stdin으로 긴 프롬프트를 전달하고 최종 응답만 파일에 저장
codex exec -s workspace-write -o /tmp/codex-result.md - < prompt.txt

# 전용 코드 리뷰 실행
codex exec -s workspace-write review --uncommitted
codex exec -s workspace-write review --base main

# 직전 세션 또는 특정 세션 이어가기 (-s는 resume 앞에 지정)
codex exec -s workspace-write resume --last "지적한 항목 중 1번만 수정해줘"
codex exec -s workspace-write resume <session-id> "추가 확인 사항을 반영해줘"
```

## 핵심 옵션

- `-s`, `--sandbox`: 최소 `workspace-write` 이상을 지정한다. 더 넓은 권한이 필요한 격리 환경에서는 `danger-full-access`를 사용한다.
- `-C`, `--cd <dir>` / `--add-dir <dir>`: 작업 루트와 추가 쓰기 허용 디렉터리를 지정한다.
- `-o`, `--output-last-message <file>` / `--json`: 최종 응답 파일 저장 또는 JSONL 스트림 출력에 사용한다.
- 그 밖의 옵션과 최신 문법은 실행 전 `codex exec --help` 또는 `codex exec review --help`로 확인한다.

## 오케스트레이션 원칙

- 테스트·린트·빌드 등 명령 실행이 파일 쓰기 제한으로 막히지 않도록 항상 최소 `-s workspace-write` 이상으로 실행한다.
- 사용자가 명시적으로 요청하지 않는 한 `-m`(`--model`), `model_reasoning_effort`로 기본 모델과 추론 강도를 바꾸지 않는다.
- 프롬프트에는 작업 목표, 수정 허용 범위, 실행할 검증 명령, 원하는 출력 형식을 명시한다.
- 비대화형 자동 실행에서 `stdin` 입력을 넘기지 않을 때 대기가 걸리면 `< /dev/null`로 입력을 닫는다.
- 여러 `codex` 프로세스를 병렬 실행할 때는 작업 대상 범위나 `git worktree`를 분리한다.
- 작업이 끝나면 `git diff`와 테스트 결과로 실제 변경을 직접 확인한다.
- 코드 리뷰 결과는 일괄 수용하지 않고 실제 버그, 데이터 정합성 오류, 보안 취약점 등 수정 가치가 높은 항목만 선별해 반영한다. (발생 가능성이 낮은 예외 시나리오나 과도한 방어 코드는 제외)
