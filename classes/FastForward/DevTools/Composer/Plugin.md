
Implements the lifecycle of the Composer dev-tools extension framework.

This plugin class MUST initialize and coordinate custom script registrations securely.

***

* Full name: `\FastForward\DevTools\Composer\Plugin`
* This class is marked as **final** and can't be subclassed
* This class implements:
  `Capable`,
  [`\FastForward\DevTools\Composer\DevToolsPluginInterface`](./DevToolsPluginInterface),
  `EventSubscriberInterface`
* This class is a **Final class**

## Methods

### getCapabilities

Resolves the implemented Composer capabilities structure.

```php
public getCapabilities(): array<string,string>
```

This method MUST map the primary capability handlers to custom implementations.
It SHALL describe how tools seamlessly integrate into the execution layer.

**Return Value:**

the capability mapping configurations

***

### getSubscribedEvents

Retrieves the comprehensive map of events this listener SHALL handle.

```php
public static getSubscribedEvents(): array<string,string>
```

This method MUST define the lifecycle triggers for script installation and
synchronization during Composer package operations.

* This method is **static**.
**Return Value:**

the event mapping registry

***

### runSyncCommand

Handles the automated script installation.

```php
public runSyncCommand(\Composer\Script\Event $event): void
```

This method MUST execute the `dev-tools:sync` command after relevant Composer operations to ensure
the development tools are correctly synchronized with the current project state.

**Parameters:**

| Parameter | Type                       | Description                       |
|-----------|----------------------------|-----------------------------------|
| `$event`  | **\Composer\Script\Event** | the Composer script event context |

***

### isRegisteredCommand

Detects whether a command name or alias is already registered in Composer's command surface.

```php
public isRegisteredCommand(string|null $name): bool
```

**Parameters:**

| Parameter | Type             | Description                               |
|-----------|------------------|-------------------------------------------|
| `$name`   | **string\|null** | the command name or alias being evaluated |

***

### activate

Handles activation lifecycle events for the Composer session.

```php
public activate(\Composer\Composer $composer, \Composer\IO\IOInterface $io): void
```

This method MUST adhere to the standard Composer plugin activation protocol, even if no specific logic is required.

**Parameters:**

| Parameter   | Type                         | Description                                              |
|-------------|------------------------------|----------------------------------------------------------|
| `$composer` | **\Composer\Composer**       | the primary package configuration instance over Composer |
| `$io`       | **\Composer\IO\IOInterface** | interactive communication channels                       |

***

### deactivate

Cleans up operations during Composer plugin deactivation events.

```php
public deactivate(\Composer\Composer $composer, \Composer\IO\IOInterface $io): void
```

This method MUST implement the standard Composer lifecycle correctly, even if vacant.

**Parameters:**

| Parameter   | Type                         | Description                            |
|-------------|------------------------------|----------------------------------------|
| `$composer` | **\Composer\Composer**       | the primary metadata controller object |
| `$io`       | **\Composer\IO\IOInterface** | defined interactions proxy             |

***

### uninstall

Handles final uninstallation processes logically.

```php
public uninstall(\Composer\Composer $composer, \Composer\IO\IOInterface $io): void
```

This method MUST manage cleanup duties per Composer constraints, even if empty.

**Parameters:**

| Parameter   | Type                         | Description                                          |
|-------------|------------------------------|------------------------------------------------------|
| `$composer` | **\Composer\Composer**       | system package registry utility                      |
| `$io`       | **\Composer\IO\IOInterface** | execution runtime outputs and inputs proxy interface |

***
