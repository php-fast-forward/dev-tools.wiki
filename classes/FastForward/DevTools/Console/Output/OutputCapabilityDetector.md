
Detects ANSI-friendly output by decoration state or TTY-backed streams.

***

* Full name: `\FastForward\DevTools\Console\Output\OutputCapabilityDetector`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Console\Output\OutputCapabilityDetectorInterface`](./OutputCapabilityDetectorInterface)
* This class is a **Final class**

## Methods

### supportsAnsi

Determines whether the output supports ANSI-capable human interaction.

```php
public supportsAnsi(\Symfony\Component\Console\Output\OutputInterface $output): bool
```

**Parameters:**

| Parameter | Type                                                  | Description           |
|-----------|-------------------------------------------------------|-----------------------|
| `$output` | **\Symfony\Component\Console\Output\OutputInterface** | the output to inspect |

**Return Value:**

true when the output is decorated or connected to a TTY

***
