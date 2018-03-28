---

## Seller

Class Seller



* Full name: \PagSeguro\Domains\Authorization\Seller


### __construct

Person constructor.

```php
Seller::__construct( string $name = null, \DateTime $birthDate = null, \PagSeguro\Domains\Document $document = null, \PagSeguro\Domains\Phone $phone = null, \PagSeguro\Domains\Address $address = null )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |
| `$birthDate` | **\DateTime** |  |
| `$document` | **\PagSeguro\Domains\Document** |  |
| `$phone` | **\PagSeguro\Domains\Phone** |  |
| `$address` | **\PagSeguro\Domains\Address** |  |




---

### addDocuments



```php
Seller::addDocuments( \PagSeguro\Domains\Document $document ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$document` | **\PagSeguro\Domains\Document** |  |




---

### addPhones



```php
Seller::addPhones( \PagSeguro\Domains\Phone $phone ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$phone` | **\PagSeguro\Domains\Phone** |  |




---

### getName



```php
Seller::getName(  ): string
```







---

### getAddress



```php
Seller::getAddress(  ): \PagSeguro\Domains\Address
```







---

### getDocuments



```php
Seller::getDocuments(  ): array
```







---

### getPhones



```php
Seller::getPhones(  ): array
```







---

### getBirthDate



```php
Seller::getBirthDate(  ): null
```







---