Reflection на основе полного имени класса (FQCN) создает объект этого класса на основе конструктора.

Основное его применение в провайдере Autowire, который автоматически на основе FQCN возвращает загрузчики Reflection.

Reflection использует \ReflectionClass для получения аргументов конструктора, а далее запрашивает каждый аргумент у ContainerInterface в качестве имени контейнера он использует следующее:

1. Если указан class аргумента, то использует полное имя этого класса
2. Если класс не указан то в качестве имени контейнера использует имя аргумента.

## Пример
```php
// src/Magic
class Magic
{
    public function __construct(stdClass $class, $a)
    {
    }
}
```
```php
// app/di.php
use Smpl\Mydi\Container;
use Smpl\Mydi\Provider\KeyValue;

$providers = [];
$providers[] = new KeyValue([
    'a' => 'magic',
    stdClass::class => new stdClass(),
    Magic::class => new \Smpl\Mydi\Loader\Reflection(Magic::class)
]);
$container = new Container(... $providers);
var_dump($container->get(Magic::class));
```