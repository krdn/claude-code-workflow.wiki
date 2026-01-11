# GitHub Labels 가이드

이 문서는 프로젝트에서 사용하는 GitHub Labels의 종류와 사용법을 설명합니다.

## 📋 Label 체계 개요

Labels는 크게 4가지 그룹으로 분류됩니다:

| 그룹 | 접두사 | 용도 |
|------|--------|------|
| 카테고리 | `category:` | 이슈가 다루는 콘텐츠 종류 |
| 영역 | `area:` | 구체적인 기능 영역 |
| 타입 | `type:` | 이슈의 성격 |
| 우선순위 | `priority:` | 작업 우선순위 |

---

## 📁 카테고리 Labels (category:)

콘텐츠의 종류를 나타냅니다. **이슈 생성 시 하나를 선택**해 주세요.

| Label | 색상 | 설명 | 사용 예시 |
|-------|------|------|----------|
| `category: docs` | 🔵 파랑 | 문서 관련 | docs/ 폴더 문서 수정, 오타 수정 |
| `category: workflow` | 🟣 보라 | 워크플로 패턴 | 새 워크플로 제안, 기존 워크플로 개선 |
| `category: example` | 🩵 청록 | 예제 코드 | examples/ 폴더 예제 추가/수정 |
| `category: template` | 🩵 하늘 | 템플릿 | CLAUDE.md 템플릿 개선 |
| `category: principle` | 🟢 초록 | 핵심 원칙 | 원칙 문서 수정, 새 원칙 제안 |

### 사용 예시

```
# 문서 오타 수정
Labels: category: docs

# 새 디버깅 워크플로 제안
Labels: category: workflow, area: debugging

# Hooks 예제 추가
Labels: category: example, area: hooks
```

---

## 🎯 영역 Labels (area:)

**구체적인 기능 영역**을 나타냅니다. 해당되는 경우 추가합니다.

| Label | 색상 | 설명 |
|-------|------|------|
| `area: hooks` | 연파랑 | Claude Code Hooks 관련 |
| `area: mcp` | 연청록 | MCP 서버 설정/활용 |
| `area: prompts` | 연보라 | 프롬프트 작성/예제 |
| `area: code-review` | 연노랑 | 코드 리뷰 워크플로 |
| `area: debugging` | 노랑 | 디버깅 워크플로 |
| `area: refactoring` | 연분홍 | 리팩토링 워크플로 |

### 조합 예시

```
# MCP 서버 예제 추가
Labels: category: example, area: mcp

# 코드 리뷰 워크플로 버그
Labels: category: workflow, area: code-review, type: bug
```

---

## 🏷️ 타입 Labels (type:)

**이슈의 성격**을 나타냅니다.

| Label | 색상 | 설명 | Issue Template |
|-------|------|------|----------------|
| `type: enhancement` | 🩵 시안 | 새 기능, 개선 사항 | ✨ 기능 요청 |
| `type: bug` | 🔴 빨강 | 오류, 버그 | 🐛 버그 리포트 |
| `type: question` | 🟣 분홍 | 질문, 논의 | ❓ 질문 |
| `type: research` | 🟢 연초록 | 연구, 조사 | 🔄 워크플로 제안 |

---

## ⚡ 우선순위 Labels (priority:)

**작업 우선순위**를 나타냅니다. 메인테이너가 주로 지정합니다.

| Label | 색상 | 설명 | 대응 시간 |
|-------|------|------|----------|
| `priority: high` | 🔴 빨강 | 긴급, 즉시 처리 필요 | 가능한 빨리 |
| `priority: medium` | 🟡 노랑 | 중요하지만 급하지 않음 | 계획된 일정 내 |
| `priority: low` | 🟢 초록 | 여유 있게 처리 가능 | 시간 있을 때 |

---

## 🔖 기타 Labels

| Label | 색상 | 설명 | 사용 시점 |
|-------|------|------|----------|
| `good first issue` | 🟣 보라 | 초보 기여자에게 적합 | 간단한 작업 |
| `help wanted` | 🟢 청록 | 도움이 필요한 이슈 | 기여자 모집 |
| `duplicate` | ⚪ 회색 | 중복된 이슈 | 기존 이슈와 중복 |
| `wontfix` | ⚪ 흰색 | 수정하지 않을 이슈 | 범위 외 요청 |

---

## 🎨 Label 조합 가이드

### 일반적인 조합 패턴

```
# 새 기능 요청
type: enhancement + category: [해당 카테고리]

# 버그 리포트
type: bug + category: [해당 카테고리] + area: [해당 영역]

# 문서 개선
category: docs + (area: [해당 영역])

# 워크플로 제안
category: workflow + type: research + area: [해당 영역]

# 질문
type: question + (category: [해당 카테고리])
```

### 실제 예시

| 상황 | Labels |
|------|--------|
| Hooks 예제에서 오타 발견 | `type: bug`, `category: example`, `area: hooks` |
| 테스트 워크플로 추가 제안 | `category: workflow`, `type: research` |
| CLAUDE.md 템플릿 개선 요청 | `type: enhancement`, `category: template` |
| MCP 서버 설정 질문 | `type: question`, `area: mcp` |
| 급한 문서 오류 수정 | `type: bug`, `category: docs`, `priority: high` |

---

## 📝 기여자를 위한 팁

1. **Issue 생성 시**: Issue Template을 사용하면 자동으로 기본 label이 지정됩니다
2. **Label 추가**: 관련 영역(`area:`) label을 추가하면 검색이 쉬워집니다
3. **불확실할 때**: 기본 label만 사용하고 메인테이너가 추가하도록 남겨두세요

---

## 🔍 Label로 검색하기

GitHub에서 label로 이슈를 필터링할 수 있습니다:

```
# 모든 버그 이슈
label:"type: bug"

# Hooks 관련 모든 이슈
label:"area: hooks"

# 높은 우선순위 + 버그
label:"priority: high" label:"type: bug"

# 초보자 환영 이슈
label:"good first issue"
```

또는 GitHub Issues 페이지에서 Labels 필터를 사용하세요.
