# 2020.02.02. 회고
## 진행한 일
**pitaka-server**
1. posts table에 published column(boolean) 추가
2. /posts/published/, /posts/draft/ API 추가(routes, controllers)
3. (지난 주에 이어서) GraphQL에 대해, [Django](https://docs.graphene-python.org/projects/django/en/latest/)와 [Rails](https://graphql-ruby.org/getting_started)에 대한 server library들 중심으로 실제 백엔드 프레임워크에의 적용을 우선해서 이해하는 중

**pitaka-web**
1. 기능 구현 진행하며 html, css 리마인드
2. Posts Page, Post Detail Page 기본적 구현 완료(routes, templates)
3. navBar와 기존 page들의 style 개선, bootstrap 일부 적용

## 부족했던 점 및 어려웠던 점
1. 일요일 전에 Posts Page 관련 기능 구현을 모두 마쳐 PR을 한 상태면 좋았을 것(현재 기능적으로는 마무리한 상태).
2. html에 style을 포함해서 기술했는데, css 파일을 따로 분리해내고 싶다는 생각도 했으나 해당 파일을 연결시키는 것이 좀 어려워서 일단 이렇게 함
3. html에서 반복되는 div 등을 분리해내서 모듈화를 잘 하면 좋겠다고 생각했는데, React로만 frontend를 접했다보니 머리로는 이렇게 하면 되겠다 싶은데 직접 하기엔 아직 능숙하지 못한 경우가 자주 있었다. tmpl이 이런 것과 관련된 것인가? 아무튼 좀 더 하면서 공부해야 할듯.

## 프로젝트 전반에 대한 추가적인 고민 및 제안
1. pitaka-web을 구현하다보니, 같은 것을 `static/templates/` 내부에서 javascript로 구현할 수도 있고, 그 전에 `routes.go`에서 go로 구현할 수도 있네, 라는 상황을 벌써 자주 맞닥뜨렸다. 일단 의식적으로 `routes.go`에서 더 처리하려고 했는데, 이런 방식(`routes.go`라는 한 파일에 코드를 몰빵한다는 의미보다는(그건 그냥 파일을 나누거나 함수를 분리해내면 개선되는 문제니까), go로 사전에 최대한 처리해서 html으로 넘겨주는 방식이라는 의미)이 얼마나 좋은 것인지, 굳이 이렇게 하는 건 아닌지 하는 고민이 들었다. 물론 go는 조금씩 익히게 되긴 하는데, 그리 복잡한 처리들을 이 단계에서 얼마나 하게 될까 싶기도 하고(즉 이 정도로 짜면서 go 실력을 더 키울 수 있을까 하는 회의), 일단 pitaka-web repo에서 html의 비중이 이미 go를 넘어섰다... 그리고 page 구현이 복잡해짐에 따라 html, tmpl 파일 내에 javascript 코드가 갈수록 늘어날 수 있다고 생각한다. frontend에서 javascript(및 그 파생 언어들)의 위엄을 제대로 느끼고 있다.

## 앞으로의 계획
1. Posts Page 마무리(오늘 안에)
2. blog, user 관련 설계와 스펙을 확정하고 이에 대한 기능 구현
3. GraphQL 이해와 함께 실제 API에 적용하기
4. Go(backend로서의 Go 포함), Gin에 더더 가까워지기


# 2020.01.26. 회고
## 진행한 일
**pitaka-server**
1. Heroku Pipeline을 이용해 배포가 자동으로 PR, develop, master 단위에서 이뤄지도록 함
2. 2020.01.12.주차에 설계한 모든 모델(당장의 필요성이 없는 Image 제외)을 구현하고 이에 대한 테스트 작성 - 이 과정에서 RoR에서의 enum type, User model, test 작성, rails console 이용에 대한 이해를 키움
3. GraphQL에 대해, [Django](https://docs.graphene-python.org/projects/django/en/latest/)와 [Rails](https://graphql-ruby.org/getting_started)에 대한 server library들 중심으로 실제 백엔드 프레임워크에의 적용을 우선해서 이해하는 중

**pitaka-web**
1. Go 언어에 대한 기본적 이해
2. /posts/published/, /posts/editing/ page 구현을 위한 pitaka-web side 이해 진행 중

## 부족했던 점
1. RoR app 내부를 root 자체로 삼은 아쉬움이 있음 - 이에 대해 추후 root의 하위 위치를 기준으로 Heroku 배포가 이뤄지도록 하게 하는 방법을 찾아볼 필요가 있음
2. 여전히 Go, runnable code snippet 등 frontend에 대한 시간 투자는 별로 하지 못함

## 추가적인 고민 및 제안
1. 꾸준히 열심히 하자! 드디어 속도를 본격적으로 조금씩 낼 수 있지 않을까
2. 나중에 Go로 만든 server를 경험하고 적용해볼 기회가 있어도 좋을 듯(정말 막연한 생각)
3. pitaka-web에 open해주신 issue들을 통해 어떤 식으로 기본 page들을 구상하고 있는지 처음 접하게 되었는데(무난하다고 생각), 이런 것에 대한 사전 합의나 간단한 UI/UX 디자인('예쁘게'의 의미가 아니라)에 대한 사전 논의 및 설계가 있어야 하지 않을까. 이미 만들고 난 후 PR 단위에서 이런 것을 리뷰할 수는 없고 만들기 전에 기본적으로 서로 어떤 느낌으로 해당 page의 front를 구성하려 하고 있는지 알고 있어야 할 것 같습니다. 예를 들어, /posts/editing/이라는 page는 나름 생소하게 느껴졌습니다.(나쁘다거나 어떻다는 것이 아니라) url(API url은 당연하고 user가 사용할 frontend 측의 url)에 대한 사전 합의도 있어야 할 것 같습니다.

## 앞으로의 계획
1. /posts/published/, /posts/editing/ page에 대한 구현(frontend와 backend 연결 포함)
2. 추가적인 feature 작은 것이라면 2개, 큰 것이라면 1개 정도 추가 구현
3. GraphQL 이해와 함께 실제 API에 적용하기
4. Go에 더 가까워지기(frontend, backend로서의 Go 모두)


# 2020.01.20. 회고
## 진행한 일
**pitaka-server**
1. public organization(codepitaka) 만들고 다시 pitaka-server repository 만들기
2. Ruby on Rails pitaka 앱을 만들고 Blog와 Post 모델 만들기
3. Blog와 Post에 대한 controller, routes, view 및 관련 test 작성 (GET /posts/, /posts/:id/, /blogs/)
4. 환경 구축 및 2~3.에 대한 설명, Rubocop와 Travis CI 설정을 포함한 PR & 해당 PR의 review에 대한 comment 및 반영 

## 부족했던 점
1. Heroku에 배포 관련 환경 설정을 하지 못함: 초기에 frontend와 하나의 repository에서 작업하게 될 것이라 예상하고 미루게 되었고, repository 분화 결정 이후 여행 일정으로 손대지 못함
2. Go, runnable code snippet 등 frontend와 이후 작업에 대한 고민과 조사 부족

## 추가적인 고민 및 제안
1. #general에 린범이 언급했듯, Go가 backend쪽으로 더 많이 쓰이고 있다는 것을 알고 있습니다. 어느 정도 Ruby on Rails에 대한 경험이 쌓였다 싶으면, Go로 server를 짜보는 것에도 관심이 있기는 합니다. 다만 한 번에 너무 많은 것을 할 수는 없다고 생각하고, 학습의 효율적인 측면에서도 좋지 않다고 생각합니다. frontend 관련해서도 언급하신 web assembly 등에 대해 관심을 갖고 시도하는 것은 좋은데, 언급하셨듯 우리 둘 모두에 있어 learning curve에 대한 우려와 고민이 듭니다. 자칫 감당하기 어렵게, 하려는 일에 비해 마중물을 붓는 노력이 너무 커지지 않도록 어느 정도 계산과 계획이 투명하게 잘 제시되어야 할 거 같아요. 그런 공유가 되는 상황에서 과감하고 재밌는 시도들을 하는 것은 물론 좋습니다. 그게 우리 성장 동력이기도 할테니까요.
2. 지속적으로 언급했듯, 저도 backend에만, Ruby on Rails에만 관심이 있는 것이 아니니까 서로 pitaka-web과 pitaka-server 모두에서 적극적으로 작업할 기회들도 후에 주어지면 좋겠습니다. 경계를 나누는 것은 깔끔하고 좋은데, 이것이 별개의 팀처럼 되지 않도록 계속 신경 쓸 필요가 있다고 생각합니다.

## 앞으로의 계획
1. GraphQL에 대한 이해 및 해당 개념과 관련 도구를 활용한 API 작업(가능하고 적절하다면)
2. 지난 주에 설계한 모델들에 대한 추가 작업 및 기본 API들 추가
3. User 모델과 sign up, log in/out에 대한 구현
4. Heroku에 자동 배포 연결 설정 마무리
5. Go에 더 가까워지기(frontend, backend로서의 Go 모두)


# 2020.01.12. 회고
## 진행한 일
**pitaka-server**
- Ruby 및 Ruby on Rails에 대한 기초적 이해 시작
- local 환경에서 PostgreSQL 연결
- Heroku에 자동 배포 연결 설정 (진행 중)
- Travis CI 기본 설정 (진행 중)
- Ruby on Rails 초기화
- 기초적 모델 설계
<img width="1022" alt="스크린샷 2020-01-05 23 39 19" src="https://user-images.githubusercontent.com/35535636/72228624-c2341000-35eb-11ea-9d64-da4351981e1f.png">

## 부족했던 점
- Ruby on Rails에 좀 더 많은 시간을 썼으면 좋았을 것
- GraphQL에 대해 더 알아보았으면 좋았을 것
- 정해진 시간에 한 주 돌아보기를 제 때 작성하지 않은 것

## 앞으로의 계획
- Heroku에 자동 배포 연결 설정 마무리
- 기초적 모델 설계에 따라 Ruby on Rails 모델 코드 및 테스트 작성, PR
- sign up, login, post 리스트 및 낱개 불러오기 API 만들기, PR
- Go 및 runnable code snippet 관련해서 꾸준히 관심 갖고 찾아보기
- pitaka-web에 지속적으로 관심 갖고 코드 리뷰도 성실히 하기