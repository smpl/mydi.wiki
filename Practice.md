Здесь собраны советы которые бывают лично мне полезны на практике при использование этой библиотеки.

## Храните конфигурацию отдельно

Для вашего удобства рекомендую сделать отдельный файл с настройками mydi, который будет возвращать Container, пример файла.

```php
// app/di.php

$providers = [];
// Здесь подключаем нужные вам провайдеры и делаем настройку
return new \Smpl\Mydi\Container(... $providers);
```

Подключаем в начале вашей единой точке входа

```php
// public/index.php

use Psr\Container\ContainerInterface;

require __DIR__ . '/../vendor/autoload.php';
/** @var ContainerInterface $container */
$container = require __DIR__ . '/../app/di.php';

// use container
```

## Используйте ::class

Я рекомендую для имен контейнеров по возможности использовать ::class чтобы имена представляли FQCN (Full Quality Class Name).

Использования этого принципа позволит получить авто завершение по именам контейнеров, убережет от опечаток, при переименование класса переименует сразу везде, позволит автоматически генерировать конфигурацию через [Autowire](Autowire)

## Autocomplete

Если вы используете ide PHPSTORM, то рекомендую использовать плагин [PHP-DI](https://plugins.jetbrains.com/plugin/7694-php-di-plugin) который поможет генерировать подсказки ide.