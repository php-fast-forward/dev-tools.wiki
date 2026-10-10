
Detects Composer global DevTools installations from known Composer home paths.

***

* Full name: `\FastForward\DevTools\SelfUpdate\ComposerSelfUpdateScopeResolver`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\SelfUpdate\SelfUpdateScopeResolverInterface`](./SelfUpdateScopeResolverInterface)
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(\FastForward\DevTools\Environment\EnvironmentInterface $environment, string|null $packagePath = null): mixed
```

**Parameters:**

| Parameter      | Type                                                       | Description                                                    |
|----------------|------------------------------------------------------------|----------------------------------------------------------------|
| `$environment` | **\FastForward\DevTools\Environment\EnvironmentInterface** | reads Composer home environment values                         |
| `$packagePath` | **string\|null**                                           | the DevTools package path; defaults to the active package root |

***

### isGlobalInstallation

Returns whether DevTools is running from Composer's global installation.

```php
public isGlobalInstallation(): bool
```

***
