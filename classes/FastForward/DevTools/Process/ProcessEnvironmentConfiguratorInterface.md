
Configures subprocess environment variables before queued execution.

***

* Full name: `\FastForward\DevTools\Process\ProcessEnvironmentConfiguratorInterface`

## Methods

### configure

Configures environment variables for a queued process.

```php
public configure(\Symfony\Component\Process\Process $process, \Symfony\Component\Console\Output\OutputInterface $output): void
```

Implementations MUST preserve process-specific environment values that
callers already configured before enqueueing the process.

**Parameters:**

| Parameter  | Type                                                  | Description                                          |
|------------|-------------------------------------------------------|------------------------------------------------------|
| `$process` | **\Symfony\Component\Process\Process**                | the queued process that will be started              |
| `$output`  | **\Symfony\Component\Console\Output\OutputInterface** | the parent output used to infer console capabilities |

***
