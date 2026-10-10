
Loads line coverage metrics from the serialized PHPUnit `coverage-php` output.

***

* Full name: `\FastForward\DevTools\PhpUnit\Coverage\CoverageSummaryLoader`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\PhpUnit\Coverage\CoverageSummaryLoaderInterface`](./CoverageSummaryLoaderInterface)
* This class is a **Final class**

## Methods

### load

Loads the coverage summary from a PHPUnit `coverage-php` report file.

```php
public load(string $coverageReportPath): \FastForward\DevTools\PhpUnit\Coverage\CoverageSummary
```

**Parameters:**

| Parameter             | Type       | Description                                    |
|-----------------------|------------|------------------------------------------------|
| `$coverageReportPath` | **string** | Path to the PHPUnit `coverage-php` report file |

**Return Value:**

Extracted line coverage summary

**Throws:**

When the report file does not exist or contains invalid data
- [`RuntimeException`](../../../../RuntimeException)

***
