Alias это ссылка на другой контейнер.

Alias удобно применять в случае использование интерфейсов, чтобы когда запрашивали интерфейс подставлялась нужная реализация.

## Пример
```php
use Smpl\Mydi\Container;
use Smpl\Mydi\Loader\Alias;
use Smpl\Mydi\Provider\KeyValue;

$providers = [];
$providers[] = new KeyValue([
    'a' => new Alias('b'),
    'b' => 'magic'
]);
$container = new Container(... $providers);
var_dump($container->get('a')); // magic 
```