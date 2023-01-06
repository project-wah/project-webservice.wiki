# 1. Commit Message Convention

Codehiker의 commit message convention은 [Angular Commit Guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)을 참고했다.

## 기본 구조

```
<타입>(<적용 범위(optional)>): <설명>

[본문(optional)]

[꼬리말(optional)]
```

## 타입

- **build**: 빌드 관련 파일 수정 또는 외부 종속성에 영향을 미치는 변경 사항
- **ci**: ci 관련 파일에 대한 변경 사항
- **chore**
  - production code(프로그램 구현을 담당하는 부분, 사용자가 실제 사용하는 소스 코드)에 영향을 미치지 않는 작업 (e.g., `.gitignore`)
  - `chore`가 아닌 다른 타입에 해당되지 않는 경우
- **docs**: 문서 변경 사항
- **feat**: 어플리케이션이나 라이브러리에 새로운 기능이 추가
- **fix**: 어플리케이션에 대한 버그 해결
- **perf**: 성능 향상에 도움을 준 코드 변경 사항
- **refactor**: bug fix 또는 새로운 기능 추가(feat)에 해당되지 않는 코드 변경 사항
- **style**: 코드의 본래 의도에 영향을 미치지 않는 변경 사항(공백, 세미콜론 누락 등)
- **test**: 테스트 코드를 추가 또는 기존 테스트 코드 수정

# 2. Branch Naming Convention

브랜치 명명 규칙은 보조 브랜치인 feature와 hotfix에 적용합니다.

```shell
# feature branch naming convention
feature/<저자>-<issue번호>-<issue요약>

# feature branch example
feature/MrKeeplearning-51-comment-crud

# hotfix branch naming convention
hotfix/<version>

# hotfix branch example (version 1 second hotfix)
hotfix/v1.2
```

<br/>
<br/>

### Ref.

* [Angular Commit Guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)
* [conventionalcommits.org](https://www.conventionalcommits.org/en/v1.0.0/)