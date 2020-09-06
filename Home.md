## Коллекции

### Базовая коллекция значений Fi1a\Collection\Collection

Реализует интерфейс Fi1a\Collection\ICollection

```php
use Fi1a\Collection\Collection;

$collection = new Collection();

$collection[] = 'foo';
$collection[] = 'bar';

foreach ($collection as $item) {
    $item; // foo, bar
}

count($collection); // 2

$collection->has(0); // true
$collection->has(1); // true
$collection->has(2); // false

...

```

### Коллекции экземпляров классов

Реализует интерфейс Fi1a\Collection\IInstanceCollection

```php
use Fi1a\Collection\AInstanceCollection;

class Foo
{
    private $value = null;

    public function __construct(string $value)
    {
        $this->value = $value;
    }

    public function getValue()
    {
        return $this->value;
    }
}

class FooCollection extends AInstanceCollection
{
    public static function factory($key, $value)
    {
        return new Foo((string) $value);
    }

    public static function isInstance($value): bool
    {
        return $value instanceof Foo;
    }
}

$collection = new FooCollection(['bar',]);
$collection[] = 'baz';
$collection[] = new Foo('qux');

foreach ($collection as $foo) {
    $foo->getValue(); // bar, baz, qux
}

...

```
