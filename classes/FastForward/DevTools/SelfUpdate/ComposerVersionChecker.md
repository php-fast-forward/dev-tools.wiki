
Resolves DevTools freshness through Composer metadata without coupling callers to Composer commands.

***

* Full name: `\FastForward\DevTools\SelfUpdate\ComposerVersionChecker`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\SelfUpdate\VersionCheckerInterface`](./VersionCheckerInterface)
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(\FastForward\DevTools\Process\ProcessBuilderInterface $processBuilder): mixed
```

**Parameters:**

| Parameter         | Type                                                      | Description                                         |
|-------------------|-----------------------------------------------------------|-----------------------------------------------------|
| `$processBuilder` | **\FastForward\DevTools\Process\ProcessBuilderInterface** | the process builder used to query Composer metadata |

***

### check

Returns version information when it can be resolved without blocking command execution.

```php
public check(): ?\FastForward\DevTools\SelfUpdate\VersionCheckResult
```

***

### getCurrentVersion

Returns the installed DevTools version without running external Composer commands.

```php
public getCurrentVersion(): string
```

This method MUST return the package version when composer metadata is
available.
It MUST return `VERSION_UNKNOWN` when metadata is unavailable or on
resolution errors.

***
