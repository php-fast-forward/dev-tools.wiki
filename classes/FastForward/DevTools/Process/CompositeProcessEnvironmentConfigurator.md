
Applies multiple process environment configurators in a stable order.

***

* Full name: `\FastForward\DevTools\Process\CompositeProcessEnvironmentConfigurator`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Process\ProcessEnvironmentConfiguratorInterface`](./ProcessEnvironmentConfiguratorInterface)
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(iterable<\FastForward\DevTools\Process\ProcessEnvironmentConfiguratorInterface> $configurators): mixed
```

**Parameters:**

| Parameter        | Type                                                                                | Description                       |
|------------------|-------------------------------------------------------------------------------------|-----------------------------------|
| `$configurators` | **iterable<\FastForward\DevTools\Process\ProcessEnvironmentConfiguratorInterface>** | ordered environment configurators |

***

### configure

Configures environment variables for a queued process.

```php
public configure(\Symfony\Component\Process\Process $process, \Symfony\Component\Console\Output\OutputInterface $output): void
```

**Parameters:**

| Parameter  | Type                                                  | Description                                          |
|------------|-------------------------------------------------------|------------------------------------------------------|
| `$process` | **\Symfony\Component\Process\Process**                | the queued process that will be started              |
| `$output`  | **\Symfony\Component\Console\Output\OutputInterface** | the parent output used to infer console capabilities |

***
