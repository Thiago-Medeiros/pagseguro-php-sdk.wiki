---

## Company

Class Company



* Full name: \PagSeguro\Domains\Authorization\Company


### __construct

Person constructor.

```php
Company::__construct( string $displayName = null, string $websiteURL = null, \PagSeguro\Domains\Document $document = null, \PagSeguro\Domains\Phone $phone = null, \PagSeguro\Domains\Address $address = null, \PagSeguro\Domains\Authorization\Partner $partner = null )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$displayName` | **string** |  |
| `$websiteURL` | **string** |  |
| `$document` | **\PagSeguro\Domains\Document** |  |
| `$phone` | **\PagSeguro\Domains\Phone** |  |
| `$address` | **\PagSeguro\Domains\Address** |  |
| `$partner` | **\PagSeguro\Domains\Authorization\Partner** |  |




---

### addDocuments



```php
Company::addDocuments( \PagSeguro\Domains\Document $document ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$document` | **\PagSeguro\Domains\Document** |  |




---

### addPhones



```php
Company::addPhones( \PagSeguro\Domains\Phone $phone ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$phone` | **\PagSeguro\Domains\Phone** |  |




---

### getName



```php
Company::getName(  ): string
```







---

### getAddress



```php
Company::getAddress(  ): \PagSeguro\Domains\Address
```







---

### getDocuments



```php
Company::getDocuments(  ): array
```







---

### getPhones



```php
Company::getPhones(  ): array
```







---

### getWebsiteURL



```php
Company::getWebsiteURL(  ): null
```







---

### getPartner



```php
Company::getPartner(  ): \PagSeguro\Domains\Authorization\Partner
```







---