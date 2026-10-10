
Converts buffered command output objects into serializable context entries.

JSON payloads are decoded eagerly so parent command envelopes can expose
nested structured output without re-encoding it as an escaped string.

***

* Full name: `\FastForward\DevTools\Console\Logger\Processor\CommandOutputProcessor`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Console\Logger\Processor\ContextProcessorInterface`](./ContextProcessorInterface)
* This class is a **Final class**

## Methods

### process

```php
public process(array<string,mixed> $context): array<string,mixed>
```

**Parameters:**

| Parameter  | Type                    | Description |
|------------|-------------------------|-------------|
| `$context` | **array<string,mixed>** |             |

***
