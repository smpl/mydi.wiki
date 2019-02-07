Autowite этот провайдер который загружает классы, используя ReaderInterface он получает имена контейнеров которые надо передать в конструктор класс.

ReaderInterface по умолчанию использует ReflectionClass для чтения аргументов конструктора, но она может использовать кэш для ускорения.

Виды ReaderInterface:
1. WithoutCache - Без использования кэша, каждый раз используется ReflectionClass.
2. PsrCache - Использует psr/cache для кэширования обращений к ReflectionClass.
3. PsrSimpleCache - Использует psr/simple-cache для кэширования обращений к ReflectionClass.

Пример использование в [Getting started](https://github.com/smpl/mydi/wiki)

Подробней смотрите [загрузчики](Loaders)

## withoutCache

Для создания Autowire необходимо первым аргументом передать ReaderInterface, для простоты сделан метод который упрощает его создание и его вызов равносилен:

```php

use Smpl\Mydi\Provider\Autowire;
use Smpl\Mydi\Provider\Autowire\Reader\WithoutCache;

$autowire = new Autowire(new WithoutCache());
$autowire = Autowire::withoutCache();
```