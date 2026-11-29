# 🤝 팀 협업 규칙 (GitHub Convention)

두 명의 팀원(`KMDW1334`, `Drifter0721`)이 충돌 없이 일관된 코드 품질을 유지하기 위해 수립한 협업 규칙입니다.

---

## 1. 🌿 브랜치 전략 (GitHub Flow)
- `main` 브랜치는 항상 **정상 동작이 검증된 배포 가능 상태**만 유지합니다.
- 모든 작업은 반드시 `Issue`를 먼저 등록한 뒤, 최신 `main`에서 목적별 브랜치를 분기하여 진행합니다.

| 브랜치 접두사 | 용도 설명 | 실제 사용 브랜치 예시 |
| :---: | :--- | :--- |
| `feat/` | 새로운 기능 추가 및 핵심 로직 고도화 | `feat/timer-controls`, `feat/todo-and-validation` |
| `style/` | UI 레이아웃 설계, CSS 스타일링, 다크모드 테마 적용 | `style/base-layout`, `style/dark-mode` |
| `fix/` | 버그 수정 및 입력값 유효성 예외 처리 | `feat/todo-and-validation` (통합 진행) |
| `docs/` | README.md 및 프로젝트 문서 보완 | `style/dark-mode` (v2.0 릴리즈 문서 통합) |

---

## 2. 💬 커밋 메시지 컨벤션 (Commit Convention)
한 번의 커밋에는 하나의 논리적 변경 사항만 담으며, 아래 형식을 준수합니다.

```text
타입: 변경 사항에 대한 명확한 한글 요약
```

- **`init:`** 프로젝트 초기 파일 생성 (v0.1 프로토타입)
- **`feat:`** 새로운 기능, 마크업 요소 또는 스크립트 로직 추가
- **`style:`** CSS 디자인 추가/수정 및 명도 대비 개선
- **`refactor:`** 코드 리뷰 피드백을 반영한 동작 개선 및 구조 정리
- **`docs:`** `README.md`, `Wiki` 등 문서 작성 및 수정
- **`chore:`** 초기 환경 세팅 및 기타 설정 변경

---

## 3. 🔍 Issue · Pull Request · 코드 리뷰 원칙
1. **Issue 선행 등록:** 모든 작업 전 할 일 체크리스트, 담당자(`Assignees`), 성격(`Labels`), 목표 버전(`Milestone`), 칸반 보드(`Projects`)를 지정합니다.
2. **이슈 자동 종료 연동:** PR 본문에 `Closes #이슈번호` 키워드를 명시하여 병합 시 이슈와 칸반 보드 상태가 자동 완료(`Done`)되도록 관리합니다.
3. **상호 교차 리뷰 의무화:** 본인이 작성한 PR은 스스로 병합하지 않으며, 반드시 상대 팀원의 코드 리뷰(`Approve` 또는 `Request changes`)를 거친 뒤 리뷰어가 최종 병합합니다.