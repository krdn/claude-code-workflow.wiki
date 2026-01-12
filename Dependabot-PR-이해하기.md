# Dependabot PR 이해하기

## Dependabot이란?

**Dependabot**은 GitHub에서 제공하는 자동화된 의존성 관리 봇입니다. 프로젝트의 의존성(dependencies)을 모니터링하고, 새 버전이 나오면 자동으로 Pull Request를 생성해줍니다.

## 핵심 기능

| 기능 | 설명 |
|------|------|
| **버전 업데이트** | 새 버전 출시 시 자동 PR 생성 |
| **보안 취약점 패치** | CVE 발견 시 긴급 업데이트 PR |
| **호환성 검사** | 업데이트 후 CI 테스트 자동 실행 |

## 동작 원리

```
1. Dependabot이 정기적으로 의존성 파일 스캔
   (package.json, requirements.txt, Gemfile 등)
        ↓
2. 새 버전 발견 시 자동으로 브랜치 생성
   (dependabot/npm_and_yarn/axios-1.5.0)
        ↓
3. Pull Request 생성 (변경 내용, 릴리스 노트 포함)
        ↓
4. CI 테스트 실행
        ↓
5. 개발자가 리뷰 후 머지 또는 거절
```

## PR 예시

이 프로젝트의 실제 Dependabot PR 예시:

```
chore(deps): Bump actions/labeler from 5 to 6 (#1)
chore(deps): Bump actions/first-interaction from 1 to 3 (#2)
chore(deps): Bump actions/setup-node from 4 to 6 (#3)
chore(deps): Bump actions/stale from 9 to 10 (#4)
```

## PR 구조 분석

```
chore(deps): Bump actions/labeler from 5 to 6 (#1)
│     │           │              │    │    │
│     │           │              │    │    └─ PR 번호
│     │           │              │    └─ 새 버전
│     │           │              └─ 이전 버전
│     │           └─ 업데이트 대상 패키지
│     └─ 의존성 변경
└─ 커밋 타입 (유지보수)
```

## 설정 파일

`.github/dependabot.yml`에서 설정합니다:

```yaml
version: 2
updates:
  # npm 의존성 (package.json)
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"    # 주간 검사
    labels:
      - "dependencies"

  # GitHub Actions
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

## 주요 설정 옵션

| 옵션 | 설명 | 예시 |
|------|------|------|
| `schedule.interval` | 검사 주기 | daily, weekly, monthly |
| `open-pull-requests-limit` | 동시 PR 최대 개수 | 5 (기본값) |
| `ignore` | 특정 패키지 제외 | lodash, moment |
| `versioning-strategy` | 버전 범위 전략 | auto, increase, widen |
| `labels` | PR에 자동 라벨 | dependencies |

## Dependabot PR 처리 전략

### 1. 수동 머지

개발자가 직접 검토 후 머지합니다.

### 2. 자동 머지

CI 통과 시 자동으로 머지하는 워크플로우 설정:

```yaml
# .github/workflows/dependabot-auto-merge.yml
name: Dependabot auto-merge

on: pull_request

jobs:
  dependabot:
    if: github.actor == 'dependabot[bot]'
    steps:
      - name: Auto-merge
        run: gh pr merge --auto --squash "$PR_URL"
```

## 보안 업데이트 vs 버전 업데이트

| 유형 | 트리거 | 긴급도 |
|------|--------|--------|
| **Security Updates** | CVE/취약점 발견 | 🔴 높음 |
| **Version Updates** | 새 버전 릴리스 | 🟢 낮음 |

> **권장**: 보안 업데이트는 즉시 처리, 버전 업데이트는 정기적으로 처리

## 장점과 단점

### 장점

- ✅ 의존성 관리 자동화
- ✅ 보안 취약점 빠른 대응
- ✅ 최신 버전 유지
- ✅ 릴리스 노트 자동 포함

### 단점

- ⚠️ PR이 많아질 수 있음
- ⚠️ Breaking changes로 CI 실패 가능
- ⚠️ 모든 업데이트가 필요한 것은 아님

## 실무 팁

1. **그룹화**: 관련 패키지를 묶어서 하나의 PR로 생성
2. **자동 머지**: 마이너/패치 버전은 자동 머지, 메이저는 수동 검토
3. **무시 설정**: 안정성이 중요한 패키지는 `ignore`로 제외

## 참고 자료

- [GitHub Dependabot 공식 문서](https://docs.github.com/en/code-security/dependabot)
- [Dependabot 설정 옵션](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file)
