# Установка
С помощью [composer](https://getcomposer.org). 
```
composer require smpl/mydi
```
Требуется PHP 7.0 или выше.

# Пример использования

Допустим есть объект A который зависит от B и нам нужно получить объект A.

1. Создать файлы с классами A (**src/A.php**) и B (**src/B.php**)
2. Сделаем файл конфигурации(**app/di.php**) который вернет Container.
3. Пример использования (**public/index.php**).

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
```php
// app/di.php
use Smpl\Mydi\Container;
use Smpl\Mydi\Provider\Autowire;

$providers = [];
$providers[] = Autowire::withoutCache();
return new Container(... $providers);
```
```php
// public/index.php
use Psr\Container\ContainerInterface;

require __DIR__ . '/../vendor/autoload.php';
/** @var ContainerInterface $container */
$container = require __DIR__ . '/../app/di.php';

$a = $container->get(A::class);
```

Основная конфигурация описывается в **app/di.php** с помощью различных [провайдеров](Providers).