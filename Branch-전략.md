## branch 전략
### 기본 규칙
- dev: 개발완료 된 feature 소스가 merge되는 브랜치로 다음 릴리즈 배포에 포함될 대상 소스를 관리하는 브랜치
- main: 현재 서비스 중인 운영서버와 싱크가 맞는 소스를 관리하는 브랜치

### Feature 브랜치
- 브랜치 나오는 곳: dev
- 브랜치 들어가는 곳: dev
- 브랜치 이름 규칙: feature/{#issue}
  - BE랑 FE 구분을 위해 prefix 추가하는 건 어떨지 의논 필요.
    <del>둘이 배포가 어떻게 될지 아직 모르겠는데 repo가 submodule같은 걸로 엮이게 되면 구분하는게 좋긴 함. 상관없으면 통일.</del>
  - feature/1
  - feature/be-1 와 feature/fe-1
  - feature/cakey-backend-1 와 feature/cakey-frontend-1
  - 등등
- 관리 정책
  - 새로운 기능을 추가할 때마다 feature 단위로 생성
  - feature에 매칭되는 issue가 반드시 같이 존재할 것
  - 협업이 필요한 경우 origin으로 push 하여 공유
  - dev로 merge하기 위해서는 PR 생성 후 리뷰 필요

### Release 브랜치 (서비스 운영 이후에 필요)
- 브랜치 나오는 곳: dev
- 브랜치 들어가는 곳: dev, main
- 브랜치 이름 규칙: release/rb-YYYYMMDD(배포일)