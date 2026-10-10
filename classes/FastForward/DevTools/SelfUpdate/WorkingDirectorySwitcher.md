
Applies Composer-like working-directory switching for the standalone binary.

***

* Full name: `\FastForward\DevTools\SelfUpdate\WorkingDirectorySwitcher`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\SelfUpdate\WorkingDirectorySwitcherInterface`](./WorkingDirectorySwitcherInterface)
* This class is a **Final class**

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
