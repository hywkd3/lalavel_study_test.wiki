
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