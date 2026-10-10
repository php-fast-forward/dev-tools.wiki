
Provides the default Rector configuration.

Consumers can use this as a starting point and extend it:

return \FastForward\DevTools\Config\RectorConfig::configure(
    static function (\Rector\Config\RectorConfig $rectorConfig): void {
        $rectorConfig->rules([
            // custom rules
        ]);
    }
);

***

* Full name: `\FastForward\DevTools\Config\RectorConfig`
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

**See Also:**

* https://github.com/rectorphp/rector

## Constants

| Constant                | Visibility | Type  | Value                                                                                                                                                                                                                                                                                                                                     |
|-------------------------|------------|-------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `DEFAULT_SETS`          | public     | array | [\Rector\Set\ValueObject\SetList::DEAD_CODE, \Rector\Set\ValueObject\SetList::CODE_QUALITY, \Rector\Set\ValueObject\SetList::CODING_STYLE, \Rector\Set\ValueObject\SetList::TYPE_DECLARATION, \Rector\Set\ValueObject\SetList::PRIVATIZATION, \Rector\Set\ValueObject\SetList::INSTANCEOF, \Rector\Set\ValueObject\SetList::EARLY_RETURN] |
| `DEFAULT_RULES`         | public     | array | [\Ergebnis\Rector\Rules\Faker\GeneratorPropertyFetchToMethodCallRector::class, \FastForward\DevTools\Rector\AddMissingMethodPhpDocRector::class, \FastForward\DevTools\Rector\RemoveEmptyDocBlockRector::class]                                                                                                                           |
| `DEFAULT_SKIPPED_RULES` | public     | array | [\Rector\DeadCode\Rector\ClassMethod\RemoveUselessReturnTagRector::class, \Rector\DeadCode\Rector\ClassMethod\RemoveUselessParamTagRector::class, \Rector\DeadCode\Rector\ClassMethod\RemoveMixedDocblockOverruledByNativeTypeRector::class]                                                                                              |

## Methods

### configure

Creates the default Rector configuration.

```php
public static configure(callable|null $customize = null): callable
```

* This method is **static**.
**Parameters:**

| Parameter    | Type               | Description                                      |
|--------------|--------------------|--------------------------------------------------|
| `$customize` | **callable\|null** | optional callback to customize the configuration |

**Return Value:**

the configuration callback

***

### applySafeMigrationSet

Applies the optional Safe migration callback when the package is installed.

```php
public static applySafeMigrationSet(\Rector\Config\RectorConfig $rectorConfig): void
```

* This method is **static**.
**Parameters:**

| Parameter       | Type                            | Description |
|-----------------|---------------------------------|-------------|
| `$rectorConfig` | **\Rector\Config\RectorConfig** |             |

***
