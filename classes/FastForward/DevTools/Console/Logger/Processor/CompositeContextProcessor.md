
Applies multiple context processors in sequence.

***

* Full name: `\FastForward\DevTools\Console\Logger\Processor\CompositeContextProcessor`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Console\Logger\Processor\ContextProcessorInterface`](./ContextProcessorInterface)
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(iterable<\FastForward\DevTools\Console\Logger\Processor\ContextProcessorInterface> $processors): mixed
```

**Parameters:**

| Parameter     | Type                                                                                   | Description |
|---------------|----------------------------------------------------------------------------------------|-------------|
| `$processors` | **iterable<\FastForward\DevTools\Console\Logger\Processor\ContextProcessorInterface>** |             |

***

### process

```php
public process(array<string,mixed> $context): array<string,mixed>
```

**Parameters:**

| Parameter  | Type                    | Description |
|------------|-------------------------|-------------|
| `$context` | **array<string,mixed>** |             |

***
