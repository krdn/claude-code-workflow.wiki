# MCP 서버 설정 예제

Model Context Protocol (MCP) 서버 설정 예제입니다.

## MCP 개요

MCP는 Claude Code가 외부 시스템과 상호작용할 수 있게 해주는 프로토콜입니다.

## 설정 위치

```
~/.claude/settings.json
```

---

## 1. 데이터베이스 서버

PostgreSQL, SQLite, Redis 등 데이터베이스 연동 설정입니다.

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://user:password@localhost:5432/mydb"
      ],
      "description": "PostgreSQL 데이터베이스 연동",
      "env": {
        "PGPASSWORD": "${POSTGRES_PASSWORD}"
      }
    },
    "sqlite": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-sqlite",
        "--db-path",
        "./data/app.db"
      ],
      "description": "SQLite 로컬 데이터베이스"
    },
    "redis": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-server-redis",
        "--url",
        "redis://localhost:6379"
      ],
      "description": "Redis 캐시 서버 연동"
    }
  }
}
```

---

## 2. 브라우저 자동화

Playwright, Puppeteer 등 브라우저 자동화 설정입니다.

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "-y",
        "@anthropic/mcp-server-playwright"
      ],
      "description": "Playwright 브라우저 자동화",
      "env": {
        "PLAYWRIGHT_HEADLESS": "true"
      }
    },
    "puppeteer": {
      "command": "npx",
      "args": [
        "-y",
        "@anthropic/mcp-server-puppeteer"
      ],
      "description": "Puppeteer 브라우저 제어",
      "env": {
        "PUPPETEER_HEADLESS": "true"
      }
    },
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "@anthropic/mcp-server-chrome-devtools"
      ],
      "description": "Chrome DevTools 연동"
    }
  }
}
```

---

## 3. 파일 시스템

파일 시스템, Git, 메모리 저장 등 설정입니다.

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "--allowed-directories",
        "/home/user/projects,/tmp"
      ],
      "description": "파일 시스템 확장 접근"
    },
    "git": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-git"
      ],
      "description": "Git 저장소 고급 기능"
    },
    "memory": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-memory"
      ],
      "description": "세션 간 메모리 저장"
    }
  }
}
```

---

## 4. 커스텀 API

GitHub, Slack, Notion, Linear 등 외부 API 연동 설정입니다.

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "description": "GitHub API 연동",
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "slack": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-slack"
      ],
      "description": "Slack API 연동",
      "env": {
        "SLACK_BOT_TOKEN": "${SLACK_BOT_TOKEN}"
      }
    },
    "notion": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-server-notion"
      ],
      "description": "Notion API 연동",
      "env": {
        "NOTION_API_KEY": "${NOTION_API_KEY}"
      }
    },
    "linear": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-server-linear"
      ],
      "description": "Linear 이슈 트래커 연동",
      "env": {
        "LINEAR_API_KEY": "${LINEAR_API_KEY}"
      }
    }
  }
}
```

---

## 5. 전체 설정 예제

여러 MCP 서버를 조합한 전체 설정 예제입니다.

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://user:password@localhost:5432/mydb"
      ],
      "env": {
        "PGPASSWORD": "${POSTGRES_PASSWORD}"
      }
    },
    "playwright": {
      "command": "npx",
      "args": [
        "-y",
        "@anthropic/mcp-server-playwright"
      ],
      "env": {
        "PLAYWRIGHT_HEADLESS": "true"
      }
    },
    "github": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "--allowed-directories",
        "/home/user/projects"
      ]
    },
    "memory": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-memory"
      ]
    }
  },
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(git *)",
      "Read",
      "Write",
      "Edit"
    ],
    "deny": [
      "Bash(rm -rf /)",
      "Bash(sudo *)"
    ]
  },
  "preferences": {
    "autoApprove": false,
    "verboseOutput": true
  }
}
```

---

## 관련 문서

- [[Hooks 예제|Examples-Hooks]]
- [[모범 사례|Best-Practices]]
