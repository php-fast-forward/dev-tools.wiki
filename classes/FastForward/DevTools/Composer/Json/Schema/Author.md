
Concrete implementation of the ComposerJsonAuthorInterface.

This class represents an author entry within a composer.json file and provides
structured access to author metadata such as name, email, homepage, and role.

Implementations of this class MUST ensure that all provided data is consistent
and valid according to Composer expectations. Consumers of this class MAY rely
on its immutability if used in a readonly context.

The string representation of this class SHALL return a human-readable
representation of the author.

***

* Full name: `\FastForward\DevTools\Composer\Json\Schema\Author`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Composer\Json\Schema\AuthorInterface`](./AuthorInterface)
* This class is a **Final class**

## Methods

### __construct

Constructs a new ComposerJsonAuthor instance.

```php
public __construct(string $name = '', string $email = '', string $homepage = '', string $role = ''): mixed
```

All parameters MUST be provided as strings. Implementations SHOULD validate
the correctness of email and URL formats before assignment if strict validation is required.

**Parameters:**

| Parameter   | Type       | Description                     |
|-------------|------------|---------------------------------|
| `$name`     | **string** | the name of the author          |
| `$email`    | **string** | the email address of the author |
| `$homepage` | **string** | the homepage URL of the author  |
| `$role`     | **string** | the role of the author          |

***

### getName

Retrieves the name of the author.

```php
public getName(): string
```

**Return Value:**

the full name of the author

***

### getEmail

Retrieves the email address of the author.

```php
public getEmail(): string
```

**Return Value:**

the email address of the author

***

### getHomepage

Retrieves the homepage URL of the author.

```php
public getHomepage(): string
```

**Return Value:**

the homepage URL of the author

***

### getRole

Retrieves the role of the author.

```php
public getRole(): string
```

**Return Value:**

the role of the author

***

### __toString

Returns a string representation of the author.

```php
public __toString(): string
```

This method SHALL return a formatted string combining the author's name and email.
Implementations MAY extend this format but SHOULD maintain readability.

**Return Value:**

the string representation of the author

***
