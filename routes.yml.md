- 기본사용
  - [http method] [endpoint]: [Class]->[method]
  - http method: map, get, post, put, patch, delete, options
    - map: 모두 허용
  - endpoint: url로 사용되는 endpoint
    - 생략가능, 생략하는 경우 group 으로 지정한 path가 endpoint
    - 파라미터 사용: users/{userId}
      - 정규식 filtering: users/{userId:[0-9]+}
  - class: 실행되는 컨트롤러의 namespace + Class
  - method: 실행되는 컨트롤러의 method
  - example
    - get: \\App\\Controllers\\Index->index
      - GET https://local.com/
    - get info: \\App\\Controllers\\Index->info
      - GET https://local.com/info

- any
  - 여러개의 [http method]를 사용하고자 하는 경우 사용
  - any [http method1]|[http method2]|...: [Class]->[method]
  - example
    - any put|patch users/{userId}: \\App\\Controllers\\User->update
      - PUT https://local.com/users/1
      - PATCH https://local.com/users/1

- param
  - [endpoint]에 사용된 파라미터에 대한 체크
  - false 를 리턴하는 경우 어플리케이션 종료.
    - return false가 아닌 exception 처리하는 방식은 어떨까?
  - example
    - param userId: \\App\\Controllers\\User->checkUserId
    - get users/{userId}: \\App\\Controllers\\User->get
      - GET https://local.com/users/1 요청 시
      - checkUserId 실행 -> get 실행 순으로 실행됨.

- group
  - group [endpoint]:
  - 지정한 path가 endpoint의 prefix가 됨.

- before

- after
