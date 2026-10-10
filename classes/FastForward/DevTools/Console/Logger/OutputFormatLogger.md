
Formats PSR-3 log messages for the DevTools console runtime.

The logger routes error-related levels to stderr, expands command context
through the configured processor, and can switch between tagged text output
and structured JSON output depending on CLI flags or detected agent
execution.

***

* Full name: `\FastForward\DevTools\Console\Logger\OutputFormatLogger`
* This class is marked as **final** and can't be subclassed
* This class implements:
  `LoggerInterface`
* This class is a **Final class**

## Methods

### __construct

Creates a new console logger instance.

```php
public __construct(\Symfony\Component\Console\Input\ArgvInput $input, \Symfony\Component\Console\Output\ConsoleOutputInterface $output, \Psr\Clock\ClockInterface $clock, \FastForward\DevTools\Environment\RuntimeEnvironmentInterface $runtimeEnvironment, \FastForward\DevTools\Console\Logger\Processor\ContextProcessorInterface $contextProcessor, \FastForward\DevTools\Console\Output\GithubActionOutput $githubActionOutput): mixed
```

**Parameters:**

| Parameter             | Type                                                                         | Description                                               |
|-----------------------|------------------------------------------------------------------------------|-----------------------------------------------------------|
| `$input`              | **\Symfony\Component\Console\Input\ArgvInput**                               | the CLI input instance used to inspect runtime options    |
| `$output`             | **\Symfony\Component\Console\Output\ConsoleOutputInterface**                 | the console output instance used for writing log messages |
| `$clock`              | **\Psr\Clock\ClockInterface**                                                | provides timestamps for rendered log entries              |
| `$runtimeEnvironment` | **\FastForward\DevTools\Environment\RuntimeEnvironmentInterface**            | resolves runtime-specific output behavior                 |
| `$contextProcessor`   | **\FastForward\DevTools\Console\Logger\Processor\ContextProcessorInterface** | expands command input and output metadata                 |
| `$githubActionOutput` | **\FastForward\DevTools\Console\Output\GithubActionOutput**                  | emits GitHub Actions annotations when supported           |

***

### log

Logs a message at the specified level.

```php
public log(mixed $level, string|\Stringable $message, array<string,mixed> $context = []): void
```

This method MUST format the message before writing it to the console.
Error-related levels SHALL be directed to the error output stream.
All other levels SHALL be directed to the standard output stream.

**Parameters:**

| Parameter  | Type                    | Description                                                     |
|------------|-------------------------|-----------------------------------------------------------------|
| `$level`   | **mixed**               | the log level identifier                                        |
| `$message` | **string\|\Stringable** | the log message, optionally containing PSR-3 placeholders       |
| `$context` | **array<string,mixed>** | context data used for placeholder interpolation and JSON output |

***
