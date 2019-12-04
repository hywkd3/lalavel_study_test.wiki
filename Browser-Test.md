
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
