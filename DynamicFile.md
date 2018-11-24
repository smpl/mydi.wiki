DynamicFile преобразует имя контейнера в путь до файла php, если файл существует, то он будет исполнен и то что он возвращает будет считаться значением.

При создание провайдера необходимо указать директорию в которой будут хранится файлы конфигураций каждого контейнера.

```php
// app/dynamic/SomeVendor/Package/Class.php
return 123;
```

```php
// app/di.php

use Smpl\Mydi\Container;
use Smpl\Mydi\Provider\DynamicFile;

$providers = [];
$providers[] = new DynamicFile(__DIR__ . '/dynamic');
$container = new Container(... $providers);
$container->get('\SomeVendor\Package\Class'); // 123
```

В приведенном примере $basePath это app/dynamic, а имя контейнера \SomeVendor\Package\Class которое при преобразование заменяет '\' на DIRECTORY_SEPARATOR и в конец добавляет расширение '.php', в итоге он проверит существование файла app/dynamic/SomeVendor/Package/Class.php и если он существует то что возвращает и будет считать результатом.

## Использование загрузчиков

В качестве результата можно вернуть загрузчик, который поможет получить другие зависимости.

```php
// app/dynamic/PDO.php
use Psr\Container\ContainerInterface;
use Smpl\Mydi\Loader\Service;

return new Service(function (ContainerInterface $container) {
    $type = $container->get('db_type');
    $name = $container->get('db_name');
    $username = $container->get('db_username');
    $password = $container->get('db_password');
    $host = $container->get('db_host');
    $dsn = "{$type}:dbname={$name};host={$host};charset=UTF8";
    $pdo = new \PDO($dsn, $username, $password);
    return $pdo;
});
```
```php
// app/di.php
use Smpl\Mydi\Container;
use Smpl\Mydi\Provider\DynamicFile;
use Smpl\Mydi\Provider\KeyValue;

$providers = [];
$providers[] = new KeyValue([
    'db_type' => 'mysql',
    'db.username' => 'root',
    'db.password' => 'password',
    'db_host' => '127.0.0.1'
]);
$providers[] = new DynamicFile(__DIR__ . '/dynamic');
$container = new Container(... $providers);
$container->get(\PDO::class); // Вызовется анонимная функция
```
Подробней смотри [загрузчики](Loaders) и [KeyValue](KeyValue) и [Service](Service)

## transformClosureToService

Метод провайдера transformClosureToService активирует возможность преобразования анонимной функции в загрузчик Service, некоторым может понравится такой "сахар".

[Смотри пример в KeyValue](https://github.com/smpl/mydi/wiki/KeyValue#transformclosuretoservice) принцип тот же.

Подробней смотри [загрузчики](Loaders) и [Service](Service)