Этот провайдер который автоматически создает конфигурацию на основе конструктора класса.

Пример того как он работает для класса Magic
```php
class Magic
{
    public function __construct(\stdClass $arg1, int $arg2)
    {
    }
}
```
При создание класса аргументами будет передано следующее:
```php
$arg1 = $container->get(\stdClass::class);
$arg2 = $container->get('arg2'); 
```