Загрузчик Factory очень сильно похож на [Service](Service) лишь с тем отличием что **функция вызывается каждый раз** и каждый раз возвращается новый результат.

## Пример
```php
use Psr\Container\ContainerInterface;
use Smpl\Mydi\Container;
use Smpl\Mydi\Loader\Factory;
use Smpl\Mydi\Provider\KeyValue;

$providers = [];
$providers[] = new KeyValue([
    'db_type' => 'mysql',
    'db.username' => 'root',
    'db.password' => 'password',
    'db_host' => '127.0.0.1'
]);
$providers[] = new KeyValue([
    \PDO::class => new Factory(function (ContainerInterface $container) {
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
var_dump($pdo === $container->get(\PDO::class)); // false - new object
```

Единственное отличие от сервиса в последней строке.