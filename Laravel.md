```php
//ログの場所
home/storage/logs/laravel-yyyy-mm-dd.log

//tinker
php artisan tinker

//tinker 終了
exit();

//Laravel SQL log
DB::enableQueryLog();
var_dump(DB::getQueryLog());
```

## PHPUnit
### composer
```json
	"require-dev": {
		"phpunit/phpunit": "~4.*",
		"mockery/mockery": "~0.*",
	}
```


`tests`ディレクトリにテストコードを記述する。
クラス名は`****Test.php`メソッドは`test*****`とすることでテスト対象と認識される。

デフォルトは`app/tests`ディレクトリ以下がテスト対象となる。
変更する場合はルートディレクトリの`phpunit.xml`を編集する。

### tests以下全ディレクトリをテストする
```php
./vendor/bin/phpunit
```

### 特定のクラスを指定する場合
```php
./vendor/bin/phpunit app/tests/exapmle/ExampleTest.php
``` 

### サンプル
```php
<?php
//TestCaseを継承する
class ExampleTest extends TestCase
{
	public function testA()
	{
		$this->assertEquals(1,1);
	}
	
	public function testB()
	{
		$this->assertEquals(1,2);
	}
}

```
### 結果
```php
./vendor/bin/phpunit app/tests/exapmle/ExampleTest.php
```

```sh
PHPUnit 4.8.23 by Sebastian Bergmann and contributors.

.F

Time: 247 ms, Memory: 18.00Mb

There was 1 failure:

1) ExampleTest::testB
Failed asserting that 2 matches expected 1.

/app/tests/exapmle/ExampleTest.php:8

FAILURES!
Tests: 2, Assertions: 2, Failures: 1.
```