
Updates the installed DevTools package through Composer.

***

* Full name: `\FastForward\DevTools\Console\Command\SelfUpdateCommand`
* Parent class: [`Command`](../../../../Symfony/Component/Console/Command/Command)
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(\FastForward\DevTools\SelfUpdate\SelfUpdateRunnerInterface $selfUpdateRunner, \FastForward\DevTools\SelfUpdate\SelfUpdateScopeResolverInterface $scopeResolver): mixed
```

**Parameters:**

| Parameter           | Type                                                                  | Description                                              |
|---------------------|-----------------------------------------------------------------------|----------------------------------------------------------|
| `$selfUpdateRunner` | **\FastForward\DevTools\SelfUpdate\SelfUpdateRunnerInterface**        | the runner that executes Composer's update command       |
| `$scopeResolver`    | **\FastForward\DevTools\SelfUpdate\SelfUpdateScopeResolverInterface** | resolves whether the active binary is globally installed |

***

### getCommandNames

Returns the command name and aliases declared through AsCommand.

```php
public static getCommandNames(): list<string>
```

* This method is **static**.
***

### configure

Configures the self-update command.

```php
protected configure(): void
```

***

### execute

Executes the Composer update flow.

```php
protected execute(\Symfony\Component\Console\Input\InputInterface $input, \Symfony\Component\Console\Output\OutputInterface $output): int
```

**Parameters:**

| Parameter | Type                                                  | Description        |
|-----------|-------------------------------------------------------|--------------------|
| `$input`  | **\Symfony\Component\Console\Input\InputInterface**   | the command input  |
| `$output` | **\Symfony\Component\Console\Output\OutputInterface** | the command output |

**Return Value:**

the command status code

***
