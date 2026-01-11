# 기여 가이드

Claude Code Workflow 프로젝트에 기여해 주셔서 감사합니다! 이 문서는 프로젝트에 기여하는 방법을 안내합니다.

## 🎯 기여 방법

### 1. Issue 생성

기여를 시작하기 전에 **Issue를 먼저 생성**해 주세요. 이렇게 하면:
- 중복 작업을 방지할 수 있습니다
- 메인테이너의 피드백을 미리 받을 수 있습니다
- 다른 기여자들과 협업할 수 있습니다

#### Issue Templates

프로젝트에서 제공하는 템플릿을 사용해 주세요:

| 템플릿 | 용도 | 상세 가이드 |
|--------|------|-------------|
| 🐛 버그 리포트 | 오류, 버그 신고 | [Issue Templates 가이드](Contributing-Issue-Templates#-버그-리포트) |
| ✨ 기능 요청 | 새 기능, 개선 제안 | [Issue Templates 가이드](Contributing-Issue-Templates#-기능-요청) |
| 📚 문서 개선 | 문서 수정/추가 | [Issue Templates 가이드](Contributing-Issue-Templates#-문서-개선) |
| 🔄 워크플로 제안 | 새 워크플로 패턴 | [Issue Templates 가이드](Contributing-Issue-Templates#-워크플로-제안) |
| ❓ 질문 | 사용법 질문 | [Issue Templates 가이드](Contributing-Issue-Templates#-질문) |

### 2. Fork & Clone

```bash
# 저장소 Fork (GitHub UI에서)

# Clone
git clone https://github.com/YOUR_USERNAME/claude-code-workflow.git
cd claude-code-workflow
```

### 3. Branch 생성

```bash
# 기능 브랜치 생성
git checkout -b feature/amazing-feature

# 또는 버그 수정
git checkout -b fix/bug-description

# 또는 문서 수정
git checkout -b docs/update-description
```

### 4. 변경사항 작성

프로젝트 구조를 참고하여 적절한 위치에 변경사항을 작성합니다:

```
claude-code-workflow/
├── docs/               # 핵심 문서
├── workflows/          # 워크플로 패턴
├── examples/           # 예제
│   ├── hooks/
│   ├── mcp/
│   └── prompts/
└── templates/          # 템플릿
```

### 5. Commit

```bash
# 변경사항 스테이징
git add .

# 커밋 (컨벤션에 맞게)
git commit -m "feat: Add amazing feature"
```

#### Commit 메시지 컨벤션

| 타입 | 설명 | 예시 |
|------|------|------|
| `feat` | 새 기능 | `feat: Add testing workflow` |
| `fix` | 버그 수정 | `fix: Correct typo in principles.md` |
| `docs` | 문서 수정 | `docs: Update getting-started guide` |
| `refactor` | 리팩토링 | `refactor: Reorganize examples folder` |
| `chore` | 기타 작업 | `chore: Update issue templates` |

### 6. Push & PR

```bash
# Push
git push origin feature/amazing-feature
```

GitHub에서 Pull Request를 생성합니다.

---

## 📋 Labels

프로젝트에서 사용하는 Labels 체계입니다:

| 그룹 | 접두사 | 용도 |
|------|--------|------|
| 카테고리 | `category:` | docs, workflow, example, template, principle |
| 영역 | `area:` | hooks, mcp, prompts, code-review, debugging, refactoring |
| 타입 | `type:` | enhancement, bug, question, research |
| 우선순위 | `priority:` | high, medium, low |

자세한 내용은 [Labels 가이드](Contributing-Labels)를 참조하세요.

---

## ✅ PR 체크리스트

PR을 제출하기 전에 확인해 주세요:

- [ ] 관련 Issue가 있으면 PR에 연결했나요?
- [ ] Commit 메시지가 컨벤션을 따르나요?
- [ ] 문서를 수정한 경우 오타가 없나요?
- [ ] 예제 코드가 올바르게 동작하나요?
- [ ] 기존 문서와 일관된 스타일인가요?

---

## 🎖️ 기여 유형

### Good First Issues

처음 기여하시는 분들을 위한 이슈입니다:

- `good first issue` 라벨이 붙은 이슈를 확인하세요
- 주로 오타 수정, 간단한 문서 개선 등이 해당됩니다

### 문서 기여

- 오타/문법 수정
- 설명 보완
- 예제 추가
- 번역

### 콘텐츠 기여

- 새 워크플로 패턴 추가
- 새 예제 추가
- 프롬프트 패턴 추가
- 템플릿 개선

---

## 📞 도움이 필요하신가요?

- **GitHub Discussions**: 일반적인 질문이나 아이디어 공유
- **Issue**: 구체적인 버그나 기능 요청
- **Wiki**: 문서 확인

감사합니다! 🙏
