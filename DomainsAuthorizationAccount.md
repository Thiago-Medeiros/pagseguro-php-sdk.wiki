---

## Account

Class Account



* Full name: \PagSeguro\Domains\Authorization\Account


### __construct

Account constructor.

```php
Account::__construct( string $email,  $type )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$email` | **string** |  |
| `$type` | **** |  |




---

### getSeller



```php
Account::getSeller(  ): \PagSeguro\Domains\Authorization\Seller
```







---

### getCompany



```php
Account::getCompany(  ): \PagSeguro\Domains\Authorization\Company
```







---

### getPersonal



```php
Account::getPersonal(  ): \PagSeguro\Domains\Authorization\Company
```







---

### getEmail



```php
Account::getEmail(  ): string
```







---

### getType



```php
Account::getType(  ): string
```







---