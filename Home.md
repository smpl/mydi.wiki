# Установка
С помощью [composer](https://getcomposer.org). 
```
composer require smpl/mydi
```
Требуется PHP 7.0 или выше.

# Пример использования

Допустим есть объект A который зависит от B и нам нужно получить объект A.

```php
// src/A.php
class A
{
    private $b;

    public function __construct(B $b)
    {
        $this->b = $b;
    }
}
```
```php
// src/B.php
class B{}
```

Теперь нужно сделать файл с настройками, который вернет нам Container:
```php
// app/di.php
use Smpl\Mydi\Container;
use Smpl\Mydi\Provider\Autowire;

$providers = [];
$providers[] = new Autowire();
return new Container(... $providers);
```

Теперь осталось все это использовать:
```php
// public/index.php
use Psr\Container\ContainerInterface;

require __DIR__ . '/../vendor/autoload.php';
/** @var ContainerInterface $container */
$container = require __DIR__ . '/../app/di.php';

$a = $container->get(A::class);
```