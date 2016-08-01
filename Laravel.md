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
```php
./vendor/bin/phpunit
```