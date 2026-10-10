
Resolves the logger expected by command result helper traits.

The trait caches the shared logger lazily so consuming commands do not need
to carry constructor wiring for internal logging helpers.

***

* Full name: `\FastForward\DevTools\Console\Command\Traits\HasCommandLogger`

## Methods

### getLogger

Returns the logger configured for the consuming command.

```php
public getLogger(): \Psr\Log\LoggerInterface
```

***
