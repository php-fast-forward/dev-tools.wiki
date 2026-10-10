
Disables Xdebug for child processes unless coverage still needs it.

***

* Full name: `\FastForward\DevTools\Process\XdebugDisablingProcessEnvironmentConfigurator`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Process\ProcessEnvironmentConfiguratorInterface`](./ProcessEnvironmentConfiguratorInterface)
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(\FastForward\DevTools\Environment\EnvironmentInterface $environment, \FastForward\DevTools\Php\ExtensionInterface $extension): mixed
```

**Parameters:**

| Parameter      | Type                                                       | Description                                |
|----------------|------------------------------------------------------------|--------------------------------------------|
| `$environment` | **\FastForward\DevTools\Environment\EnvironmentInterface** | reads parent process environment variables |
| `$extension`   | **\FastForward\DevTools\Php\ExtensionInterface**           | checks PHP extension availability          |

***

### configure

Configures Xdebug-related environment variables for nested commands.

```php
public configure(\Symfony\Component\Process\Process $process, \Symfony\Component\Console\Output\OutputInterface $output): void
```

**Parameters:**

| Parameter  | Type                                                  | Description                                          |
|------------|-------------------------------------------------------|------------------------------------------------------|
| `$process` | **\Symfony\Component\Process\Process**                | the queued process that will be started              |
| `$output`  | **\Symfony\Component\Console\Output\OutputInterface** | the parent output used to infer console capabilities |

***
