---
name: agy-cli
description: 오케스트레이션 중 다른 에이전트나 셸에서 Antigravity CLI(`agy`)를 비대화형으로 호출해 분석, 구현, 코드 리뷰를 위임할 때 사용한다. `agy -p`, 실행 모드, 출력 형식, 대화 재개 기준이 필요할 때 사용한다.
---

# Agy CLI

메인 에이전트가 Antigravity CLI(`agy`)를 비대화형 하위 작업자로 호출해 분석, 구현, 검증, 리뷰를 위임할 때 사용하는 실행 가이드다. 세부 플래그와 서브커맨드 사용법은 `agy --help`, `agy help <subcommand>`로 확인한다.

## 기본 실행

비대화형 단일 프롬프트 실행에는 `-p`(`--print`, `--prompt`)를 사용한다. 최종 응답은 `stdout`, 진행 상태와 진단은 `stderr`로 출력된다.

```bash
# 작업 위임·분석·검증 (최소 auto 모드 이상 사용)
agy --mode auto -p "원인을 분석하고 수정한 뒤 관련 테스트 결과를 보고해줘"

# JSON 결과 수집
agy --mode auto --output-format json -p "변경 영향 범위를 요약해줘"

# 이전 대화 이어가기
agy -r <conversation-id> --mode auto -p "1번 항목부터 구현해줘"
```

## 핵심 옵션

- `--mode`: 최소 `auto` 이상을 지정한다. 추가 승인이 필요한 작업까지 막힘 없이 실행해야 하는 격리 환경에서는 `--dangerously-skip-permissions`를 사용한다.
- `--output-format <text|json|stream-json>`: 출력 형식을 지정한다.
- `--add-dir <dir>`: 추가 작업 디렉터리를 지정한다.
- `-c`, `--continue` / `-r`, `--resume <id>`: 최근 대화 또는 특정 대화 ID를 이어간다.
- 그 밖의 옵션과 최신 문법은 실행 전 `agy --help`로 확인한다.

## 오케스트레이션 원칙

- 테스트·린트·빌드나 파일 수정이 권한 제한으로 막히지 않도록 최소 `--mode auto` 이상으로 실행한다.
- 사용자가 명시적으로 요청하지 않는 한 `--model`, `--effort`로 기본 모델과 추론 강도를 바꾸지 않는다.
- `-p` 바로 뒤에 프롬프트 문자열을 전달한다. 일반 텍스트 모드(`-p`)는 `stdin` 파이프를 자동 결합하지 않으므로 참조할 파일 경로를 프롬프트에 명시한다.
- 여러 `agy` 프로세스를 병렬 실행할 때는 작업 대상 범위나 `git worktree`를 분리한다.
- 작업이 끝나면 `git diff`와 테스트 결과로 실제 변경을 직접 확인하고, 리뷰 의견은 수정 가치가 높은 항목만 선별해 반영한다.
