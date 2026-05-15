# 개입스 4주차 WIL

# Commit Convention

커밋 메시지를 일관된 형식으로 작성하기 위해 정해놓는 약속.

브랜치명과 PR명, 커밋은 하나의 흐름으로 작성되어 그 의도를 파악하기 쉬워진다.

세부 컨벤션은 팀마다, 프로젝트마다, 레포지토리마다 달라지므로 팀원들과 상의해서 정해야함

### 기본 형태

```
type[optional scope] : subject

body(optional)

footer(s)(optional)

// 각 파트는 빈줄로 구분
```

### Type

타입의 종류를 알아보자. 

feat : 새로운 기능 추가

fix : 버그 수정

docs : 문서만 수정 (README 수정 등)

style : 로직 코드 변경 없이 포맷, 세미콜론 등만 수정

refactor : 코드 리팩토링 (기능 변경 없이 코드 구조 개선)

perf : 성능 개선

test : 테스트 추가, 수정, 삭제

chore : 다른 타입들에 해당하지 않는 잡다한 것들 (CI 설정 등)

build : 빌드 시스템, 외부 의존성 변경

design : UI 수정

comment : 주석 추가, 변경

init : 프로젝트 초기 생성

rename : 파일 혹은 폴더명 수정

remove : 파일 삭제

선택적으로 괄호 안에 관련 범위를 명시해주면 좋다

### Subject

마침표 및 특수기호는 사용하지 않는다. 영문 사용 시 동사 원형을 사용한다. 완전한 서술형 문장보다는 개조식 구문으로 50자 안쪽으로 간결하게 작성한다

### Body

무엇을 왜 변경하였는지 상세히 작성한다. 한 줄에 72자를 넘지 않아야 한다

### Footer

이슈 트래커와 #이슈 번호 형식으로 작성한다. ,로 구분하여 여러개를 작성해도 된다. 이슈 트래커는 Fixes, Resolves (해결 완료), Ref(참고할만한 이슈 첨부), Related to (관련된 이슈 번호 첨부) 중에 사용하면 된다. 꼬리말은 필수가 아닌 선택이다

### 하위 호환이 깨지는 커밋의 경우

`feat! :` 처럼 타입 뒤에 느낌표를 붙이거나, footer에 `BREAKING CHANGE : 설명` 형식으로 명시해준다. 

# 브랜치 전략

Git을 이용하여 코드를 관리하는 방식을 정하는 브랜치 전략

대표적으로 GitHub flow와 Git flow가 있다

# GitHub flow

github가 제안한 단순한 전략. main 브랜치는 항상 배포 가능한 상태여야 한다.

main에서 브랜치를 만들고 새 브랜치에 커밋을 쌓고 풀 리퀘스트를 열어 리뷰를 받은 뒤 main에 merge하여 즉시 배포한다

CI/CD가 잘 갖춰진 팀, 지속적인 배포가 중요한 환경, 소규모, 빠른 이터레이션이 필요한 경우에 적합하다

# Git flow

Vincent Driessen이 2010년에 제안한 방식으로, 여러 브랜치를 명확히 분리하여 관리한다.

- main(master) : 항상 배포된 상태, 직접 커밋은 금지
- develop - 다음 릴리즈를 위한 통합 브랜치
- feature - 새로운 기능 개발을 위한 브랜치. develop에서 분기하고 develop으로 머지한다
- release - 릴리즈 준비(버그 수정, 버전 번호 등). develop에서 분기하고 main과 develop 양쪽에 머지한다
- hotfix - 프로덕션 긴급 수정. main에서 분기하여 main과 develop 양쪽에 머지한다

reference

https://www.conventionalcommits.org/en/v1.0.0/