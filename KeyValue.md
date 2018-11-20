Этот провайдер на входе принимает массив состоящий из ключ => значение, ключи массива становятся контейнерами которые доступны для загрузки, а значение результатом, значение может быть любого типа.

```php
// app/di.php

$providers = [];
$providers[] = new \Smpl\Mydi\Provider\KeyValue([
    'key' => 'value',
    'isDev' => false
]);
return new \Smpl\Mydi\Container(... $providers);
```

## JSON File

## PHP File

## Любой формат файла

## Значения загрузчики

В качестве значения можно использовать [загрузчики](Loaders(Загрузчики)) которые помогут создавать объекты с зависимостями, например подключение к базе данных зависит от разных параметров, которые могут поставляться в том числе и другими провайдерами.

```php
// app/di.php

use Psr\Container\ContainerInterface;
use Smpl\Mydi\Container;
use Smpl\Mydi\Loader\Service;
use Smpl\Mydi\Provider\KeyValue;

$providers = [];
$providers[] = new KeyValue([
    'db_type' => 'mysql',
    'db.username' => 'root',
    'db.password' => 'password',
    'db_host' => '127.0.0.1'
]);
$providers[] = new KeyValue([
    [\PDO::class] => new Service(function (ContainerInterface $container) {
        $type = $container->get('db_type');
        $name = $container->get('db_name');
        $username = $container->get('db_username');
        $password = $container->get('db_password');
        $host = $container->get('db_host');
        $pdo = new \PDO("{$type}:dbname={$name};host={$host};charset=UTF8", $username, $password);
        return $pdo;
    })
]);

return new Container(... $providers);
```