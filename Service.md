Сервис это загрузчик который использует функцию (Closure) первым аргументом которой он передает  ContainerInterface.

Результат функции и будет считаться контейнером.

Функция вызывается **только один раз, в дальнейшем всем возвращается один и тот же результат(или объект)**, очень похоже на Singleton

## Пример

```php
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
    \PDO::class => new Service(function (ContainerInterface $container) {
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
$pdo = $container->get(\PDO::class); // Вызовется анонимная функция
var_dump($pdo === $container->get(\PDO::class)); // true - same object
```

## Почему используется анонимная функция

Многие инструменты внедрения зависимостей для создания контейнера используют различный синтаксический сахар который построен на строителях (pattern Builder) тем самым изобретая свой "птичий язык" для создания объекта, который надо изучать, вместо того чтобы использовать обычный синтаксис языка который известен всем.

Я считаю что лучше использовать обычный синтаксис языка для создания объекта, вместо использования билдеров объектов, но вы можете не согласиться и использовать сделать свои загрузчики с нужным и привычным вам синтаксическом сахаром.