
Switches the process working directory before command execution starts.

***

* Full name: `\FastForward\DevTools\SelfUpdate\WorkingDirectorySwitcherInterface`

## Methods

### switchTo

Switches to the provided working directory when one is configured.

```php
public switchTo(string|null $workingDirectory): void
```

**Parameters:**

| Parameter           | Type             | Description                                                       |
|---------------------|------------------|-------------------------------------------------------------------|
| `$workingDirectory` | **string\|null** | the target working directory, or null when no switch is requested |

***
