# 저장소 구조

이 문서는 Claude Code Workflow 저장소의 전체 구조와 각 파일의 역할을 설명합니다.

## 📊 전체 구조

```
claude-code-workflow/
├── .github/                    # GitHub 설정
│   ├── CODEOWNERS             # 코드 소유자
│   ├── dependabot.yml         # 의존성 자동 업데이트
│   ├── FUNDING.yml            # 후원 설정
│   ├── labeler.yml            # PR 자동 라벨링 규칙
│   ├── ISSUE_TEMPLATE/        # Issue 템플릿 (6개)
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/             # GitHub Actions (5개)
├── .editorconfig              # 에디터 설정
├── .gitignore                 # Git 무시 파일
├── .markdownlint.json         # 마크다운 린트 규칙
├── CODE_OF_CONDUCT.md         # 행동 강령
├── CONTRIBUTING.md            # 기여 가이드
├── LICENSE                    # MIT 라이선스
├── README.md                  # 프로젝트 소개
├── SECURITY.md                # 보안 정책
├── SUPPORT.md                 # 지원 안내
├── docs/                      # 핵심 문서
├── examples/                  # 예제
│   ├── hooks/
│   ├── mcp/
│   └── prompts/
├── templates/                 # 템플릿
└── workflows/                 # 워크플로 패턴
```

---

## 📁 루트 파일

### 커뮤니티 표준 파일

| 파일 | 설명 | 상세 |
|------|------|------|
| `README.md` | 프로젝트 소개 | Badge, 목차, 시작 가이드 |
| `CONTRIBUTING.md` | 기여 가이드 | Fork, PR, 커밋 컨벤션 |
| `CODE_OF_CONDUCT.md` | 행동 강령 | Contributor Covenant 2.1 |
| `SECURITY.md` | 보안 정책 | 취약점 신고 방법 |
| `SUPPORT.md` | 지원 안내 | 도움 받는 방법, FAQ |
| `LICENSE` | 라이선스 | MIT License |

### 설정 파일

| 파일 | 설명 |
|------|------|
| `.gitignore` | Git에서 무시할 파일 (OS, IDE, Node.js, Python 등) |
| `.editorconfig` | 에디터 일관성 설정 (인코딩, 들여쓰기, 줄 끝) |
| `.markdownlint.json` | 마크다운 린트 규칙 |

---

## 📂 .github 디렉토리

### Issue Templates

| 파일 | 아이콘 | 용도 | 자동 Label |
|------|--------|------|------------|
| `bug_report.yml` | 🐛 | 버그 리포트 | `type: bug` |
| `feature_request.yml` | ✨ | 기능 요청 | `type: enhancement` |
| `docs_improvement.yml` | 📚 | 문서 개선 | `category: docs` |
| `workflow_proposal.yml` | 🔄 | 워크플로 제안 | `category: workflow`, `type: research` |
| `question.yml` | ❓ | 질문 | `type: question` |
| `config.yml` | ⚙️ | 설정 | 빈 이슈 비활성화, 외부 링크 |

### 기타 설정 파일

| 파일 | 설명 |
|------|------|
| `PULL_REQUEST_TEMPLATE.md` | PR 생성 시 자동 적용되는 템플릿 |
| `CODEOWNERS` | 코드 소유자 지정 (자동 리뷰어 할당) |
| `FUNDING.yml` | GitHub Sponsors 후원 버튼 |
| `dependabot.yml` | 의존성 자동 업데이트 설정 |
| `labeler.yml` | PR 경로 기반 자동 라벨링 규칙 |

### GitHub Actions Workflows

| 워크플로 | 파일 | 트리거 | 기능 |
|----------|------|--------|------|
| **Markdown Lint** | `markdown-lint.yml` | Push/PR (*.md) | 마크다운 문법/스타일 검사 |
| **Link Check** | `link-check.yml` | Push/PR, 매주 월요일 | 깨진 링크 자동 검사 |
| **Auto Label** | `auto-label.yml` | PR Open | 경로 기반 자동 라벨링 |
| **Welcome** | `welcome.yml` | Issue/PR Open | 첫 기여자 환영 메시지 |
| **Stale** | `stale.yml` | 매일 09:00 (KST) | 오래된 이슈/PR 관리 |

---

## 🏷️ GitHub Labels

### 카테고리 (category:)

| Label | 색상 | 설명 |
|-------|------|------|
| `category: docs` | 🔵 파랑 | 문서 관련 |
| `category: workflow` | 🟣 보라 | 워크플로 패턴 |
| `category: example` | 🩵 청록 | 예제 코드 |
| `category: template` | 🩵 하늘 | 템플릿 |
| `category: principle` | 🟢 초록 | 핵심 원칙 |

### 영역 (area:)

| Label | 설명 |
|-------|------|
| `area: hooks` | Hooks 관련 |
| `area: mcp` | MCP 서버 관련 |
| `area: prompts` | 프롬프트 관련 |
| `area: code-review` | 코드 리뷰 워크플로 |
| `area: debugging` | 디버깅 워크플로 |
| `area: refactoring` | 리팩토링 워크플로 |

### 타입 (type:)

| Label | 색상 | 설명 |
|-------|------|------|
| `type: enhancement` | 🩵 시안 | 새 기능, 개선 |
| `type: bug` | 🔴 빨강 | 버그 |
| `type: question` | 🟣 분홍 | 질문 |
| `type: research` | 🟢 연초록 | 연구, 조사 |

### 우선순위 (priority:)

| Label | 색상 | 설명 |
|-------|------|------|
| `priority: high` | 🔴 빨강 | 긴급 |
| `priority: medium` | 🟡 노랑 | 중간 |
| `priority: low` | 🟢 초록 | 낮음 |

### 기타

| Label | 설명 |
|-------|------|
| `good first issue` | 초보자에게 좋은 이슈 |
| `help wanted` | 도움이 필요한 이슈 |
| `duplicate` | 중복된 이슈 |
| `wontfix` | 수정하지 않을 이슈 |

---

## 📚 콘텐츠 디렉토리

### docs/

핵심 문서가 위치합니다.

| 파일 | 설명 |
|------|------|
| `getting-started.md` | 시작 가이드 |
| `principles.md` | 핵심 원칙 |
| `best-practices.md` | 모범 사례 |

### workflows/

워크플로 패턴 문서입니다.

| 파일 | 설명 |
|------|------|
| `code-review.md` | 코드 리뷰 워크플로 |
| `debugging.md` | 디버깅 워크플로 |
| `refactoring.md` | 리팩토링 워크플로 |

### examples/

예제 코드 및 설정입니다.

| 디렉토리 | 설명 |
|----------|------|
| `hooks/` | Claude Code Hooks 예제 |
| `mcp/` | MCP 서버 설정 예제 |
| `prompts/` | 효과적인 프롬프트 예제 |

### templates/

프로젝트에서 바로 사용할 수 있는 템플릿입니다.

| 파일 | 설명 |
|------|------|
| `CLAUDE.md` | 프로젝트별 CLAUDE.md 템플릿 |

---

## 🔗 관련 문서

- [기여 가이드](Contributing)
- [Labels 가이드](Contributing-Labels)
- [Issue Templates](Contributing-Issue-Templates)
- [Pull Request 가이드](Contributing-Pull-Request)
