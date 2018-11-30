# Установка
С помощью [composer](https://getcomposer.org). 
```
composer require smpl/mydi
```
Требуется PHP 7.0 или выше.

# Пример использования

Давайте рассмотрим очень упрощенный пример, допустим есть объект A который зависит от B и нам нужно получить объект A.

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
# app/di.php

$providers = [];
$providers[] = new \Smpl\Mydi\Provider\Autowire();
return new \Smpl\Mydi\Container(... $providers);
```

Теперь осталось все это использовать:
```php
// public/index.php
require __DIR__ . '/../vendor/autoload.php';
/** @var \Psr\Container\ContainerInterface $container */
$container = require __DIR__ . '/../app/di.php';

$a = $container->get(A::class);
```