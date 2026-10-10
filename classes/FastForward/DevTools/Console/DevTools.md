
Wraps the fast-forward console tooling suite conceptually as an isolated application instance.

Extending the base application, it MUST provide default command injections safely.

***

* Full name: `\FastForward\DevTools\Console\DevTools`
* Parent class: [`Application`](../../../Symfony/Component/Console/Application)
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Constants

| Constant          | Visibility | Type   | Value                      |
|-------------------|------------|--------|----------------------------|
| `ENV_AUTO_UPDATE` | public     | string | 'FAST_FORWARD_AUTO_UPDATE' |

## Methods

### __construct

Initializes the DevTools global context and dependency graph.

```php
public __construct(\Symfony\Component\Console\CommandLoader\CommandLoaderInterface $commandLoader, \FastForward\DevTools\SelfUpdate\WorkingDirectorySwitcherInterface $workingDirectorySwitcher, \FastForward\DevTools\SelfUpdate\VersionCheckNotifierInterface $versionCheckNotifier, \FastForward\DevTools\SelfUpdate\SelfUpdateRunnerInterface $selfUpdateRunner, \FastForward\DevTools\SelfUpdate\SelfUpdateScopeResolverInterface $selfUpdateScopeResolver, \FastForward\DevTools\SelfUpdate\VersionCheckerInterface $versionChecker, \FastForward\DevTools\Environment\EnvironmentInterface $environment, \FastForward\DevTools\Environment\RuntimeEnvironmentInterface $runtimeEnvironment): mixed
```

The method MUST define default configurations and MAY accept an explicit command provider.
It SHALL instruct the runner to treat the `standards` command generically as its default endpoint.

**Parameters:**

| Parameter                   | Type                                                                   | Description                                                    |
|-----------------------------|------------------------------------------------------------------------|----------------------------------------------------------------|
| `$commandLoader`            | **\Symfony\Component\Console\CommandLoader\CommandLoaderInterface**    | the command loader responsible for providing command instances |
| `$workingDirectorySwitcher` | **\FastForward\DevTools\SelfUpdate\WorkingDirectorySwitcherInterface** | switches the process working directory                         |
| `$versionCheckNotifier`     | **\FastForward\DevTools\SelfUpdate\VersionCheckNotifierInterface**     | emits non-blocking version freshness warnings                  |
| `$selfUpdateRunner`         | **\FastForward\DevTools\SelfUpdate\SelfUpdateRunnerInterface**         | runs explicit or automatic self-update flows                   |
| `$selfUpdateScopeResolver`  | **\FastForward\DevTools\SelfUpdate\SelfUpdateScopeResolverInterface**  | resolves whether the active binary is global                   |
| `$versionChecker`           | **\FastForward\DevTools\SelfUpdate\VersionCheckerInterface**           | resolves the installed DevTools version for metadata output    |
| `$environment`              | **\FastForward\DevTools\Environment\EnvironmentInterface**             | reads environment flags for optional auto-update behavior      |
| `$runtimeEnvironment`       | **\FastForward\DevTools\Environment\RuntimeEnvironmentInterface**      | resolves runtime environment capabilities                      |

***

### getDefaultInputDefinition

Returns the application-level input definition with DevTools runtime options.

```php
protected getDefaultInputDefinition(): \Symfony\Component\Console\Input\InputDefinition
```

**Return Value:**

the global application input definition

***

### doRun

Runs the application after applying global runtime options.

```php
public doRun(\Symfony\Component\Console\Input\InputInterface $input, \Symfony\Component\Console\Output\OutputInterface $output): int
```

**Parameters:**

| Parameter | Type                                                  | Description            |
|-----------|-------------------------------------------------------|------------------------|
| `$input`  | **\Symfony\Component\Console\Input\InputInterface**   | the application input  |
| `$output` | **\Symfony\Component\Console\Output\OutputInterface** | the application output |

**Return Value:**

the application status code

***
