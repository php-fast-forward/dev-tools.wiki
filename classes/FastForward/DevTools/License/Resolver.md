
Resolves license identifiers to their corresponding template filenames.

This class maintains a mapping of supported open-source licenses to their
template files and provides methods to check support and resolve licenses.

***

* Full name: `\FastForward\DevTools\License\Resolver`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\License\ResolverInterface`](./ResolverInterface)
* This class is a **Final class**

## Methods

### resolve

Resolves a license identifier to its template filename.

```php
public resolve(string|null $license): string|null
```

**Parameters:**

| Parameter  | Type             | Description                       |
|------------|------------------|-----------------------------------|
| `$license` | **string\|null** | The license identifier to resolve |

**Return Value:**

The template filename if supported, or null if not

***
