Этот провайдер на входе принимает массив состоящий из ключ => значение, ключи массива становятся контейнерами которые доступны для загрузки, а значение результатом.

```php
// app/di.php

$providers = [];
$providers[] = new \Smpl\Mydi\Provider\KeyValue([
    'key' => 'some value',
    'isDev' => false
]);
$container = new \Smpl\Mydi\Container(... $providers);
$container->get('key');   // some value
$container->get('isDev'); // false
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
$providers[] = KeyValue::fromPhp(__DIR__ . '/example.php');
$container = new Container(... $providers);

$container->get('username'); // root
$container->get('password'); // 12345
```

## Любой формат файла

Разные разработчики предпочитают разные форматы конфигурационных файлов (YAML, ENV, INI и тд.), для их чтения 
используются различные парсеры.

Нужно на основе результата парсинга создать провайдер KeyValue, пример для YAML

Установим парсер, если не установлен
```
composer require symfony/yaml
```

```yaml
# app/example.yaml
username: root
password: 12345
```

```php
// app/di.php

use Smpl\Mydi\Container;
use Smpl\Mydi\Provider\KeyValue;
use Symfony\Component\Yaml\Yaml;

$providers = [];
$providers[] = new KeyValue(Yaml::parseFile(__DIR__ . '/example.yaml'));
$container = new Container(... $providers);

$container->get('username'); // root
$container->get('password'); // 12345
```

## Ручная настройка сложных зависимостей.

В качестве значения можно использовать загрузчики которые помогут создавать объекты с зависимостями, например подключение к базе данных зависит от разных параметров, которые могут поставляться другими провайдерами.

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
        $dsn = "{$type}:dbname={$name};host={$host};charset=UTF8";
        $pdo = new \PDO($dsn, $username, $password);
        return $pdo;
    })
]);

$container = new Container(... $providers);
$container->get(\PDO::class); // Вызовется анонимная функция
```

Подробней смотри [загрузчики](Loaders.md)

## transformClosureToService

Метод провайдера transformClosureToService активирует возможность преобразования анонимной функции в загрузчик Service, некоторым может понравится такой "сахар".

```php
// app/di.php

use Psr\Container\ContainerInterface;
use Smpl\Mydi\Container;
use Smpl\Mydi\Provider\KeyValue;

$withTransorm = new KeyValue([
    'with auto transform' => function (ContainerInterface $container) {
        return 1;
    }
]);
$withTransorm->transformClosureToService();
$withoutTransform = new KeyValue([
    'without auto transform' => function (ContainerInterface $container) {
        return 2;
    }
]);
$container = new Container($withTransorm, $withoutTransform);

$container->get('with auto transform');               // 1
$closure = $container->get('without auto transform'); // Closure
$closure($container);                                 // 2
```