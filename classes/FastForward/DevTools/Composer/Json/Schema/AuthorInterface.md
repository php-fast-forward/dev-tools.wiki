
Defines the contract for representing an author entry within a composer.json file.

Implementations of this interface MUST provide consistent and valid author metadata,
including name, email, homepage, and role. These values SHALL be used for serialization
and interoperability with Composer specifications.

Implementing classes MUST also implement the Stringable interface, meaning they SHALL
provide a __toString() method that returns a string representation of the author.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this
interface are to be interpreted as described in RFC 2119.  [oai_citation:0‡rfc2119.txt](file-service://file-6PyYAHaGB569Cn3X4DVdVh)

***

* Full name: `\FastForward\DevTools\Composer\Json\Schema\AuthorInterface`
* Parent interfaces:
  `Stringable`

## Methods

### getName

Retrieves the name of the author.

```php
public getName(): string
```

This method MUST return a non-empty string representing the author's name.
Implementations SHOULD ensure that the name is human-readable and properly formatted.

**Return Value:**

the full name of the author

***

### getEmail

Retrieves the email address of the author.

```php
public getEmail(): string
```

This method MUST return a valid email address string.
Implementations SHOULD validate the format according to RFC standards where applicable.

**Return Value:**

the email address of the author

***

### getHomepage

Retrieves the homepage URL of the author.

```php
public getHomepage(): string
```

This method MUST return a valid URL string.
Implementations MAY return an empty string if no homepage is defined,
but SHOULD prefer a fully qualified URL when available.

**Return Value:**

the homepage URL of the author

***

### getRole

Retrieves the role of the author.

```php
public getRole(): string
```

This method MUST describe the role of the author in the project (e.g., "Developer", "Maintainer").
Implementations SHOULD use consistent and meaningful role definitions.

**Return Value:**

the role of the author

***
