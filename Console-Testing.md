
## Console TESTING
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