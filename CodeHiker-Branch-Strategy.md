# Branch Strategy

CodeHiker의 브랜치 전략은 기본적으로 Git-flow를 따르며 총 4가지의 브랜치가 존재합니다.

* 메인 브랜치: master, develop
* 보조 브랜치: feature, hotfix

## 1. 브랜치 상세

### master

* 최종적으로 배포 될 컨텐츠를 담고 있는 브랜치

### develop

* 다음 출시 버전을 개발하는 브랜치
* feature 브랜치에서 개발이 완료된 사항들을 develop 브랜치에 merge합니다.
* release 브랜치를 따로 마련하지 않았기 때문에 테스트를 통한 버그 검사와 수정도 함께 진행합니다.
* 최종적으로 배포 가능한 상태가 되었을 때 master브랜치로 merge해 배포합니다.

### feature

* 최소 단위의 기능을 개발하는 브랜치
* `feat/<author>-<issue#>-<issue를 잘 나타낼 수 있는 요약>` 형식으로 작성합니다(e.g., `feat/MrKeeplearning-50-apply-rest-docs`).
* commit 기록을 정돈된 상태로 유지하기 위해 하나의 issue 단위로 squash & merge를 합니다. ([squash & merge 참고](https://sabarada.tistory.com/196))
* 발행한 하나의 issue에 해당하는 작업을 완료했다면 pull request를 올리고 코드 리뷰를 진행한 뒤 develop 브랜치에 merge 합니다.

### hotfix
* 배포된 소스에서 버그가 발생하면 생성되는 브랜치
* develop 브랜치에서 찾아내지 못했던 버그가 배포 후 발생했을 때 master 브랜치에서 새롭게 hotfix 브랜치를 생성합니다.
* hotfix 브랜치는 `hotfix/vX.X.X` 형식으로 작성합니다. 예를 들어 최초 개발 배포 버전인 `0.1.0`의 프로덕트에서 첫 번째 버그 중 API에 영향이 없는 버그가 발견되었다면 새로운 hotfix 브랜치는 `hotfix/v0.1.1`이 됩니다.
* 버전 정보는 [Semantic Versioning](https://semver.org/lang/ko/)을 따릅니다.

## 2. 유의사항

### Issue 관련
* 모든 작업은 issue를 생성하는 것에서부터 시작됩니다.
* 이후 feature 브랜치의 naming convention에 따라서 관련된 branch를 생성합니다.
* 해당 브랜치에서 계획했던 작업을 모두 끝마쳤다면 그 동안의 commit 기록들을 squash & merge를 하여 develop branch에 PR을 올립니다.
* 코드 리뷰와 conflict까지 해결 후 develop 브랜치에 merge 되면 작업했던 issue를 close합니다.

### 기타
* 개발이 완료된 보조 브랜치는 삭제합니다.
* merge 할 때는 반드시 `--no-ff` 명령을 사용하여 기록을 그룹화합니다.