
Registers the Joli notification tracer within the PHPUnit extension lifecycle.

This extension MUST register a tracer capable of observing PHPUnit events so
that desktop notifications can be dispatched when the test execution
finishes.

The tracer dependency MAY be overridden to allow alternative notification
strategies or custom tracing behavior, but any provided implementation MUST
satisfy PHPUnit's tracer contract.

***

* Full name: `\FastForward\DevTools\PhpUnit\Runner\Extension\DevToolsExtension`
* This class is marked as **final** and can't be subclassed
* This class implements:
  `Extension`
* This class is a **Final class**

## Methods

### __construct

Creates a new extension instance.

```php
public __construct(\PHPUnit\Event\Tracer\Tracer $tracer = new \FastForward\DevTools\PhpUnit\Event\EventTracer(), \PHPUnit\Event\TestSuite\StartedSubscriber $startedSubscriber = new \FastForward\DevTools\PhpUnit\Event\TestSuite\ByPassfinalsStartedSubscriber(), \PHPUnit\Event\TestRunner\ExecutionFinishedSubscriber|null $executionFinishedSubscriber = null): mixed
```

When no tracer is explicitly provided, the default Joli notification
tracer SHALL be used.

**Parameters:**

| Parameter                      | Type                                                            | Description                                                                               |
|--------------------------------|-----------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| `$tracer`                      | **\PHPUnit\Event\Tracer\Tracer**                                | the tracer instance responsible for collecting
PHPUnit events and producing notifications |
| `$startedSubscriber`           | **\PHPUnit\Event\TestSuite\StartedSubscriber**                  |                                                                                           |
| `$executionFinishedSubscriber` | **\PHPUnit\Event\TestRunner\ExecutionFinishedSubscriber\|null** |                                                                                           |

***

### bootstrap

Bootstraps the extension and registers its tracer with PHPUnit.

```php
public bootstrap(\PHPUnit\TextUI\Configuration\Configuration $configuration, \PHPUnit\Runner\Extension\Facade $facade, \PHPUnit\Runner\Extension\ParameterCollection $parameters): void
```

This method MUST register the configured tracer with the provided facade
so that the tracer can receive PHPUnit execution events during the test
run.
The configuration and parameter collection are part of the extension
contract and MAY be used by future implementations, even though they are
not currently required by this implementation.

**Parameters:**

| Parameter        | Type                                              | Description                                                        |
|------------------|---------------------------------------------------|--------------------------------------------------------------------|
| `$configuration` | **\PHPUnit\TextUI\Configuration\Configuration**   | the resolved PHPUnit runtime
configuration                         |
| `$facade`        | **\PHPUnit\Runner\Extension\Facade**              | the PHPUnit extension facade used to register
runtime integrations |
| `$parameters`    | **\PHPUnit\Runner\Extension\ParameterCollection** | the user-defined extension
parameters passed by PHPUnit            |

***
