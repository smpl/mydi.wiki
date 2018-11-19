# Установка
С помощью [composer](https://getcomposer.org). 
```
composer require smpl/mydi
```
Требуется PHP 7.0 или выше.

# Настройка

Для вашего удобства рекомендую сделать отдельный файл с настройками mydi, который будет возвращать Container, пример файла.

```php
// app/di.php

$providers = [];
// Здесь подключаем нужные вам провайдеры и делаем настройку
return new \Smpl\Mydi\Container(... $providers);
```
[Подробней о провайдерах](Providers(Провайдеры))

# Пример использования

Давайте рассмотрим очень упрощенный пример, допустим есть объект A который зависит от B и нам нужно получить объект A.

Пример кода наших объектов A и B:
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

Для данного примера я использовал только один провайдер Autowire, с помощью reflection анализирует конструктор класс и необходимые ему аргументы запрашивает у контейнера.

Теперь осталось все это использовать:
```php
// public/index.php
require __DIR__ . '/../vendor/autoload.php';
/** @var \Psr\Container\ContainerInterface $container */
$container = require __DIR__ . '/../app/di.php';

$a = $container->get(A::class);
```

Autowire позволяет нам автоматически генерировать конфигурацию на основе конструктора, но к сожалению такое возможно не всегда и иногда надо что то настраивать с помощью других провайдеров.

Я рекомендую для имен контейнеров по возможности использовать ::class чтобы имена представляли FQCN (Full Quality Class Name)

Если вы используете ide PHPSTORM, то рекомендую использовать плагин [PHP-DI](https://plugins.jetbrains.com/plugin/7694-php-di-plugin) который поможет генерировать подсказки ide.