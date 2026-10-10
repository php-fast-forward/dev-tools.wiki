
Detects console output capabilities without requiring PTY-backed processes.

***

* Full name: `\FastForward\DevTools\Console\Output\OutputCapabilityDetectorInterface`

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
