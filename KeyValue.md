Этот провайдер на входе принимает массив состоящий из ключ => значение, ключи массива становятся контейнерами которые доступны для загрузки, а значение результатом.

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

Для загрузки json конфигов, есть специальный метод **fromJson** которому необходимо указать полный путь до файла.

app/example.json
```json
{
  "username": "root",
  "password": "12345"
}
```
```php
// app/di.php

use Smpl\Mydi\Container;
use Smpl\Mydi\Provider\KeyValue;

$providers = [];
$providers[] = KeyValue::fromJson(__DIR__ . '/example.json');
$container = new Container(... $providers);

$container->get('username'); // root
$container->get('password'); // 12345
```

## PHP File

Метод **fromPhp** позволяет загрузить php файл, который должен возвращать массив ключ => значение.

```php
// app/example.php
return [
    'username' => 'root',
    'password' => '12345'
];
```
```php
// app/di.php

use Smpl\Mydi\Container;
use Smpl\Mydi\Provider\KeyValue;

$providers = [];
$providers[] = KeyValue::fromJson(__DIR__ . '/example.json');
$container = new Container(... $providers);

$container->get('username'); // root
$container->get('password'); // 12345
```


## Любой формат файла

## Ручная настройка, сложных зависимостей.

В качестве значения можно использовать [загрузчики](Loaders(Загрузчики)) которые помогут создавать объекты с зависимостями, например подключение к базе данных зависит от разных параметров, которые могут поставляться другими провайдерами.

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