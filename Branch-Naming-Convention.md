# 브랜치 네이밍 규칙

이 문서는 Pigeon 프로젝트의 Git 브랜치 네이밍 컨벤션을 정의합니다.

---

## 기본 규칙

| 브랜치 유형 | 네이밍 패턴 | 설명 |
|------------|------------|------|
| 메인 | `main` | 프로덕션 배포 브랜치 |
| 개발 | `develop` | 개발 통합 브랜치 |
| 기능 | `feature/{기능명}-#{이슈번호}` | 새로운 기능 개발 |
| 버그 수정 | `fix/{버그명}-#{이슈번호}` | 버그 수정 |
| 문서 | `docs/{문서명}-#{이슈번호}` | 문서 작성/수정 |
| 릴리스 | `release-{버전}` | 릴리스 준비 |
| 핫픽스 | `hotfix/{이슈명}-#{이슈번호}` | 긴급 수정 |

> **Note**: 이슈 번호는 항상 브랜치명 맨 뒤에 `#`과 함께 위치합니다. GitHub 이슈와 연결하여 작업 추적이 용이합니다.

---

## 예시

```
feature/email-classification-#42
fix/folder-tree-rendering-#58
docs/ui-spec-#1
release-1.0.0
hotfix/login-error-#99
```

---

## 브랜치 생성 워크플로우

1. GitHub 이슈 생성
2. 이슈 번호 확인 (예: `#1`)
3. 컨벤션에 맞는 브랜치 생성
   ```bash
   git checkout -b docs/ui-spec-#1
   ```
4. 원격 저장소에 푸시
   ```bash
   git push -u origin docs/ui-spec-#1
   ```
5. 이슈에 브랜치 정보 코멘트 추가

---

## 관련 문서

- [CONVENTIONS.md](https://github.com/BuildingOwner/Pigeon/blob/main/docs/CONVENTIONS.md) - 전체 프로젝트 컨벤션
