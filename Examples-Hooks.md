# Claude Code Hooks 예제

Claude Code 훅을 활용한 자동화 예제입니다.

## 훅 개요

Claude Code는 다양한 이벤트에 반응하는 훅을 지원합니다:

| 이벤트 | 설명 |
|--------|------|
| `PreToolUse` | 도구 실행 전 |
| `PostToolUse` | 도구 실행 후 |
| `Notification` | 알림 발생 시 |
| `Stop` | 작업 완료 시 |

## 설정 위치

```
~/.claude/settings.json
```

---

## 1. 자동 린트 (auto-lint)

파일 수정 후 자동으로 ESLint를 실행합니다.

```json
{
  "$schema": "https://claude.ai/schemas/hooks.json",
  "description": "파일 수정 후 자동으로 린트를 실행하는 훅",
  "hooks": {
    "PostToolUse": [
      {
        "matcher": {
          "tool_name": "Edit|Write"
        },
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint:fix -- $CLAUDE_FILE_PATH",
            "description": "수정된 파일에 대해 ESLint 자동 수정 실행",
            "timeout": 30000,
            "on_error": "warn"
          }
        ]
      }
    ]
  }
}
```

---

## 2. 커밋 가드 (commit-guard)

git commit 전에 테스트와 린트를 검증합니다.

```json
{
  "$schema": "https://claude.ai/schemas/hooks.json",
  "description": "git commit 전에 테스트와 린트를 검증하는 훅",
  "hooks": {
    "PreToolUse": [
      {
        "matcher": {
          "tool_name": "Bash",
          "command_pattern": "git commit"
        },
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint && npm test",
            "description": "커밋 전 린트 및 테스트 실행",
            "timeout": 120000,
            "on_error": "block",
            "error_message": "린트 또는 테스트 실패. 커밋이 차단되었습니다."
          }
        ]
      }
    ]
  }
}
```

---

## 3. Slack 알림 (notification-slack)

작업 완료 및 에러 발생 시 Slack으로 알림을 보냅니다.

```json
{
  "$schema": "https://claude.ai/schemas/hooks.json",
  "description": "작업 완료 시 Slack으로 알림을 보내는 훅",
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "curl -X POST -H 'Content-type: application/json' --data '{\"text\":\"Claude Code 작업이 완료되었습니다: $CLAUDE_TASK_SUMMARY\"}' $SLACK_WEBHOOK_URL",
            "description": "Slack 웹훅으로 완료 알림 전송",
            "timeout": 10000,
            "on_error": "warn"
          }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": {
          "level": "error"
        },
        "hooks": [
          {
            "type": "command",
            "command": "curl -X POST -H 'Content-type: application/json' --data '{\"text\":\"⚠️ Claude Code 에러 발생: $CLAUDE_NOTIFICATION_MESSAGE\"}' $SLACK_WEBHOOK_URL",
            "description": "에러 발생 시 Slack 알림",
            "timeout": 10000,
            "on_error": "ignore"
          }
        ]
      }
    ]
  }
}
```

---

## 4. 테스트 자동 실행 (test-runner)

테스트 파일 또는 소스 파일 수정 시 관련 테스트를 자동 실행합니다.

```json
{
  "$schema": "https://claude.ai/schemas/hooks.json",
  "description": "테스트 파일 수정 시 자동으로 해당 테스트를 실행하는 훅",
  "hooks": {
    "PostToolUse": [
      {
        "matcher": {
          "tool_name": "Edit|Write",
          "file_pattern": "**/*.test.{ts,tsx,js,jsx}|**/*.spec.{ts,tsx,js,jsx}"
        },
        "hooks": [
          {
            "type": "command",
            "command": "npm test -- --findRelatedTests $CLAUDE_FILE_PATH --passWithNoTests",
            "description": "수정된 테스트 파일 실행",
            "timeout": 60000,
            "on_error": "warn"
          }
        ]
      },
      {
        "matcher": {
          "tool_name": "Edit|Write",
          "file_pattern": "src/**/*.{ts,tsx,js,jsx}",
          "exclude_pattern": "**/*.test.*|**/*.spec.*"
        },
        "hooks": [
          {
            "type": "command",
            "command": "npm test -- --findRelatedTests $CLAUDE_FILE_PATH --passWithNoTests",
            "description": "소스 파일 수정 시 관련 테스트 실행",
            "timeout": 60000,
            "on_error": "warn"
          }
        ]
      }
    ]
  }
}
```

---

## 관련 문서

- [[MCP 서버 예제|Examples-MCP]]
- [[모범 사례|Best-Practices]]
