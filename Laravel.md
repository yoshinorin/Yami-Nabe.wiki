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
		"phpunit/phpunit": "~4.3",
		"mockery/mockery": "~0.9",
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