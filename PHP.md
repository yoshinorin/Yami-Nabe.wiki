コンストラクタ
```php
<? php

class Base
{
    public function __construct($message){
        var_dump($message);
        var_dump('基底クラスのコンストラクタ');
    }
}

<? php
class child extends Base
{
    public function __construct($message){
        parent::__construct($message)
    	var_dump('派生クラスのコンストラクター');
}
```