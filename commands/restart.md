---
name: restart
description: Claude Code를 의도적으로 재시작합니다 (세션 유지 + 사유 컨텍스트 주입). claude-loop 래퍼 필요.
argument-hint: "[사유]"
allowed-tools: Bash
---

# Claude Code 의도적 재시작

현재 세션을 유지하면서 Claude Code를 재시작합니다. claude-loop 래퍼와 연동하여 동작합니다.

## 동작

1. 사유 결정:
   - 인자가 있으면 그대로 사유로 사용
   - 인자가 없으면 현재 대화 상태를 분석하여 사유 자동 생성
     - 컨텍스트 압축이 발생했는지
     - 도구가 반복 실패했는지
     - 작업 진행이 막혀있는지
     - 기타 재시작이 도움이 될 상황

2. 사유를 재시작 파일에 기록하고 claude 프로세스를 종료

## 실행

사유가 결정되면 아래 Bash 명령을 **단일 호출**로 실행:

```bash
mkdir -p /tmp/claude-restart
RESTART_FILE="${CLAUDE_RESTART_FILE:-$(mktemp /tmp/claude-restart/XXXXXX)}"
echo "<사유 텍스트>" > "$RESTART_FILE"
kill $PPID
```

주의: `kill $PPID` 이후에는 어떤 출력이나 도구 호출도 불가합니다. 반드시 사유 파일 기록과 kill을 하나의 Bash 호출에서 실행하세요.

## 사유 자동 생성 가이드라인

인자가 없을 때 아래를 분석하여 한 줄 사유를 생성:

| 상태 | 예시 사유 |
|------|----------|
| 컨텍스트 압축 발생 | "컨텍스트가 압축되어 정보 손실 우려" |
| 같은 도구 반복 실패 | "Bash 도구 3회 연속 실패로 재시작" |
| 작업 진행 불가 | "의존성 문제로 진행 불가, 재시작 후 재시도" |
| 사용자 요청 | "사용자 요청에 의한 재시작" |

## 전제 조건

- `claude-loop` 래퍼를 통해 실행 중이어야 합니다
- `claude-loop`이 아닌 환경에서 실행하면 claude 프로세스만 종료되고 재시작되지 않습니다
