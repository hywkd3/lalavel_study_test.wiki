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