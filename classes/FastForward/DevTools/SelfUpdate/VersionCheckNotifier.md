
Emits update warnings while ensuring version checks never block the requested command.

***

* Full name: `\FastForward\DevTools\SelfUpdate\VersionCheckNotifier`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\SelfUpdate\VersionCheckNotifierInterface`](./VersionCheckNotifierInterface)
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(\FastForward\DevTools\SelfUpdate\VersionCheckerInterface $versionChecker, \FastForward\DevTools\Environment\RuntimeEnvironmentInterface $environment): mixed
```

**Parameters:**

| Parameter         | Type                                                              | Description                                         |
|-------------------|-------------------------------------------------------------------|-----------------------------------------------------|
| `$versionChecker` | **\FastForward\DevTools\SelfUpdate\VersionCheckerInterface**      | the checker used to resolve latest release metadata |
| `$environment`    | **\FastForward\DevTools\Environment\RuntimeEnvironmentInterface** | resolves runtime environment capabilities           |

***

### notify

Warns when a newer stable DevTools version is available.

```php
public notify(\Symfony\Component\Console\Output\OutputInterface $output): void
```

**Parameters:**

| Parameter | Type                                                  | Description                                         |
|-----------|-------------------------------------------------------|-----------------------------------------------------|
| `$output` | **\Symfony\Component\Console\Output\OutputInterface** | the command output receiving a non-blocking warning |

***
