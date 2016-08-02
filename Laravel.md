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

`PDOException: SQLSTATE[HY000]: 1 no such table: テーブル名 (SQL: 実行したいSQL)`

`app/config/testing/database.php`

`.env.local.php`

```php
<?php

return array(
	'fetch' => PDO::FETCH_ASSOC,
	'default' => 'mysql',
	'connections' => array(
		'mysql' => array(
			'driver'    => 'mysql',
			'host'      => '***.***.***.***', //ローカルでやる場合は127.0.0.1でないとだめ
			'port'      => '****',
			'database'  => '****',
			'username'  => '********',
			'password'  => '********',
			'charset'   => 'utf8',
			'collation' => 'utf8_general_ci',
			'prefix'    => '',
		),
	),
	'migrations' => 'migrations',
);
```

```php
	public function setUp()
	{
		parent::setUp();
		Artisan::call('migrate',array('--path' => 'app/database/migrations/testing'));
	}
```