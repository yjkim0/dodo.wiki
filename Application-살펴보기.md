# Application 살펴보기

## autoload
- 기존(php5 이전)에는 file or class를 불러오기 위해 include, require 등을 사용.
- OOP를 지향하면서 다수의 class를 편리하게 불러오는 방법이 필요하게 됨.
  - include_path에 존재하는 class중 사용한 class가 있으면 사용시점에 include 함.
  - PSR4에 따르면 기본 include_path를 지정하고 namespace가 directory path, class명을 file명으로 이용하는걸 추천.
    - example

      ```json
      // composer.json
      "require": {
          "yejune/peanut": "dev-master"
      },
      ```

      ```json
      // yejune/peanut's composer.json
      "autoload": {
          "psr-4": {
              "Peanut\\": "src/Peanut/"
          }
      },   
      ```

      ```php
      // index.php
      use \Peanut\Phalcon\Mvc\Micro;
      ```

      ```
      Micro class의 실제 디렉토리 경로
      vendor/yejune/peanut/src/Peanut/Phalcon\Mvc\Micro.php
      ```

- autoload 방법
  - set_include_path
    - include_path 지정
    - http://php.net/manual/kr/function.set-include-path.php
  - \_\_autoload
    - http://php.net/manual/kr/function.autoload.php
  - spl_autoload_register
    - http://php.net/manual/kr/function.spl-autoload-register.php

- composer를 사용하는 경우 autoload 찾는 방법
  - 현재 프로젝트의 composer.json의 autoload에 정의된 내용 확인
  - dependency로 지정된 모듈의 composer.json의 autoload 내용 확인
  - vendor/composer/autoload_*.php 내용 확인

## magic method
- \_\_construct(), \_\_destruct(), \_\_call(), \_\_callStatic(), \_\_get(), \_\_set(), \_\_isset(), \_\_unset(), \_\_sleep(), \_\_wakeup(), \_\_toString(), \_\_invoke(), \_\_set_state(), \_\_clone() and \_\_debugInfo()
- http://php.net/manual/kr/language.oop5.magic.php
- https://torrious.wordpress.com/2013/03/11/php-magic-method/

## 시작점
- public/index.php

```php
use \App\Bootstrap;
use \Peanut\Phalcon\Mvc\Micro;
use \Phalcon\DI\FactoryDefault as Di;

try {
    define('__BASE__', dirname(dirname(__FILE__)));
    // __FILE__ === '/var/www/public/index.php'
    // dirname(__FILE__) === '/var/www/public'
    // dirname(dirname(__FILE__)) === '/var/www'

    include_once __BASE__.'/vendor/autoload.php';
    // composer로 사용하는 모듈 autoload 하기 위함
    include_once __BASE__.'/app/helpers/function.php';
    // 사용자정의 함수
    // pr(__BASE__); // print_r 을 편하고 보기좋게 꾸며놓은 함수?

    $bootstrap = new Bootstrap(new Di());
    // 1. Di(\Phalcon\DI\FactoryDefault) instance를 생성하고
    //   1-1. parent::__construct()로 \Phalcon\Di 의 __construct를 실행
    //      https://github.com/phalcon/cphalcon/blob/master/phalcon/di/factorydefault.zep#L37
    //   1-2. \Phalcon\Di 에서 self::_default에 this를 할당 
    //   1-3. router, response, request 등 default service 등록
    //      https://github.com/phalcon/cphalcon/blob/master/phalcon/di/factorydefault.zep#L39

    // 2. 1의 instance를 Bootstrap(\App\Bootstrap)의 instance를 생성할때 인자값으로 넘김.
    //   2-1. \Peanut\Bootstrap\Yaml class를 상속받은 \App\Bootstrap 인스턴스 생성
    //   2-2. \App\Bootstrap 은 생성자(__construct)가 없으므로 부모의 생성자 실행
    //   2-3. 생성자에서 파라미터로 넘겨받은 1의 인스턴스를 멤버변수에 할당


    $bootstrap(new Micro())->handle();
    // 1. Micro(\Peanut\Phalcon\Mvc\Micro) instance 생성
    //   1-1. Micro는 \Phalcon\Mvc\Micro를 상속받음.
    //   1-2. Micro는 생성자가 없어서 부모의 생성자를 실행
    //   1-3. 인스턴스 생성 시 파라미터를 넘기지 않으므로 아무런일도 하지 않음.
    //      https://github.com/phalcon/cphalcon/blob/master/phalcon/mvc/micro.zep#L81

    // 2. $bootstrap(new Micro()) => $bootstrap 의 __invoke 실행, 1의 인스턴스를 파라미터로 사용
    //   2-1. \App\Bootstrap 은 __invoke 가 정의되지 않음.
    //   2-2. 부모(\Peanut\Bootstrap\Yam)의 __invoke 실행
    /*
          public function __invoke(\Phalcon\Mvc\Micro $app)
          {
              // config 를 읽어옴.
              $config = $this->getConfigFile(__BASE__.'/Bootfile.yml');

              // run 실행.
              return $this->run($app, $config);
          }
     */
    //   2-3. run 실행.
    /*
          private function run(\Phalcon\Mvc\Micro $app, array $config)
          {
              $this->initConfig($config);
              $this->initRequest(); // \Peanut\Phalcon\Http\Request
              $this->initResponse(); // \Peanut\Phalcon\Http\Response
              $this->initEnvironment(); // 오버라이딩 됨.
              $this->initRouter(); // \Peanut\Phalcon\Mvc\Router

              $this->initialize($app); // 오버라이딩 됨.

              $app->setDI($this->di);
              $app->notFound(
                  function () use ($app) {
                      $app->response->setStatusCode(404, 'Not Found');
                      $app->response->setContent('404 Page or File Not Found');

                      return $app->response;
                  }
              );
              $app->error(
                  function ($e) use ($app) {
                      pr($e);
                  }
              );
              $app->get('/', function () {
                  echo '/';
              });

              return $app;
          }
     */
    //   2-4. initialize 실행
    /*
          public function initialize(\Phalcon\Mvc\Micro $app)
          {

              $this->initCors(); // https://en.wikipedia.org/wiki/Cross-origin_resource_sharing
              $this->initDatabase();
              $this->initSession();
              $this->initFilter();
              $this->initTemplate();
              //$this->initDebug();

          }
     */
    //   2-5. 1에서 생성한 instance(\Peanut\Phalcon\Mvc\Micro) 리턴

    // 3. 2의 __invoke에서 리턴한 인스턴스의 handle 메소드 실행
    //   3-1. \Peanut\Phalcon\Mvc\Micro 의 handle 메소드(오버라이딩 됨.) 실행
    //   3-2. 라우팅에 적용된 룰(routes.yml)을 이용하여 어플리케이션 실행.

} catch (\Exception $e) {
    echo '<pre>';
    print_r($e->getMessage());
    echo "\n\n";
    print_r($e->getTraceAsString());
    echo '</pre>';
}
```
