# LARAVEL TESTING

   dsfsfsdf

## TESTING

- 기본적으로 ExampleTest.php  파일 생성
- Phpunit  명령어로 테스트 실행  
> ex)  phpunit  “파일”  
vendor\bin\phpunit tests\Unit
- 환경은 phpunit.xml에 설정
- .env 정보를 정의
- Session, cache 등은 array 형태로 자동설정.
- 새로운 테스트 케이스 실행ex) php artisan make:test  UserTest

## TESTING 종류

- Unit  TEST
	- 클래스, 모델, 리포지토리 등을 테스트
- Feature TEST
	- 코드, 리디렉션 및 액션을 테스트

## HTTP TESTING

- HTTP request-요청을 하고, 결과를 검사
- API 검사 시 사용.
	- 요청 header, contents 등을 설정할 수 있음.
	- 응답 status,  리턴값 등을 설정할 수 있음.
- dump, dumpHeaders
	- 응답내용을 검사할 수 있음.

- Basic Feature Test Example
```
<?php
namespace Tests\Feature;

use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Foundation\Testing\WithoutMiddleware;

class ExampleTest extends TestCase
{
	public function testBasicTest()
	{
		$response = $this->get('/');
		$response->assertStatus(200);
	}
}
```
Json Http request Example
```
<?php
class ExampleTest extends TestCase
{

public function testBasicExample()
{
	$response = $this->withHeaders([
		'X-Header' => 'Value',
	])->json('POST', '/user', ['name' => 'Sally']);

	$response->assertStatus(201)
			->assertJson([
			'created' => true,
		]);
	}
}
```
|   code                                     |          기능                   |
|--------------------------------------------|---------------------------------|
| $this->assertAuthenticated($guard = null); | 사용자가 인증되었는지 확인.        |
| $this->assertGuest($guard = null);         | 사용자가 인증되지 않은 것을 확인.   |
| $this->assertAuthenticatedAs($user, $guard = null);| 주어진 사용자가 인증되었는지 확인. |
| $this->assertCredentials(array $credentials, $guard = null);| 주어진 인증정보가 유효한지 확인.|
| $this->assertInvalidCredentials(array $credentials, $guard = null);|주어진 인증정보가 유효하지 않은 것을 확인.|

# Console TESTING
- 사용자 입력을 요구하는 콘솔 애플리케이션을 테스트하기위한 간단한 API를 제공
```
Artisan::command('question', function () {
	$name = $this
		->ask('What is your name?');
	$language = $this->choice('Which language do you program in?', [
		'PHP',
		'Ruby',
		'Python',
	]);
	$this->line('Your name is '.$name.' and you program in '.$language.'.');
});
```
```
public function testConsoleCommand()
{
	$this->artisan('question')
		->expectsQuestion('What is your name?', 'Taylor Otwell')
		->expectsQuestion('Which language do you program in?', 'PHP')
		->expectsOutput('Your name is Taylor Otwell and you program in PHP.')
		->assertExitCode(0);
}
```

## Browser TESTING

### 설치하기
- JDK 나 Selenium 호환도 가능
- 라라벨  Dusk 사용
- 설치하기
	- Command: composer require --dev laravel/dusk  
	- 설치완료 후: php artisan dusk:install
>  서비스 프로바이더를 수동으로 등록하는 경우, 실서버 환경에서는 절대로 이를 등록하면 안됨.

- 다른 버전의 크롬 드라이버 설치를 하고 싶을 때
	- php artisan dusk:chrome-driver 74
- 크롬이 아닌 다른 브라우저 test 가능

### 실행하기

- Dusk test 생성
	- php artisan dusk:make  LoginTest
- 실행하기  
	- php artisan dusk 파일 이름
- 테스트 시 phpunit에 전달할 수 있는  인자를 받을 수 있다.
- DuskTestCase에서 환경설정
- 브라우저의 여러 환경설정이 가능
	- 여러 개의 생성  가능
	- 시나리오 생성 가능
	- 크롬이 아닌 타브라우저로 생성가능.

## Database TESTING

- DB에 존재 여부를 확인하는 테스트 가능
- 팩토리를 먼저 생성해야 한다.
	- Php  artisan  make:factory  PostFactory  –model=Post
	- database/factories 디렉토리에 생성
- 팩토리
	- fake dbData


|메소드|설명|
|----------|----------------|
|$this->assertDatabaseHas($table, array $data);|데이터베이스에서 테이블에 주어진 데이터가 존재하는지 확인.|
|$this->assertDatabaseMissing($table, array $data);|데이터베이스에서 테이블에 주어진 데이터가 존재하지 않는 것을 확인.|
|$this->assertDeleted($table, array $data);|주어진 레코드가 삭제되었는지 확인.|
|$this->assertSoftDeleted($table, array $data);|주어진 레코드가 소프트 삭제 되었는지 확인.|

## Mocking TEST
- 주어진 테스트가 진행될 때 실제로 실행되지 않도록 할 수 있다.
- Mocking 객체를 생성 가능.
- Bus, Event, 파사드 등 여러 경우를 영향없이 테스트할 수 있다.

Cache 파사드 호출 TEST
```
<?php  
namespace  Tests\Feature;

use  Illuminate\Foundation\Testing\RefreshDatabase;
use  Illuminate\Foundation\Testing\WithoutMiddleware;
use  Illuminate\Support\Facades\Cache;
use  Tests\TestCase;

class UserControllerTest extends TestCase
{
	public  function testGetIndex() 
	{
		Cache::shouldReceive('get')
					->once()
					->with('key')
					->andReturn('value');
					
		$response = $this->get('/users'); 
	} 
}
```



> Written with [StackEdit](https://stackedit.io/).