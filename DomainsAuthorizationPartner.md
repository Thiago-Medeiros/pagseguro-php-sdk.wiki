---

## Partner

Class Partner



* Full name: \PagSeguro\Domains\Authorization\Partner


### __construct

Partner constructor.

```php
Partner::__construct( string $name = null, \DateTime $birthDate = null, \PagSeguro\Domains\Document $document = null, \PagSeguro\Domains\Phone $phone = null )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |
| `$birthDate` | **\DateTime** |  |
| `$document` | **\PagSeguro\Domains\Document** |  |
| `$phone` | **\PagSeguro\Domains\Phone** |  |




---

### addDocuments



```php
Partner::addDocuments( \PagSeguro\Domains\Document $document ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$document` | **\PagSeguro\Domains\Document** |  |




---

### addPhones



```php
Partner::addPhones( \PagSeguro\Domains\Phone $phone ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$phone` | **\PagSeguro\Domains\Phone** |  |




---

### getName



```php
Partner::getName(  ): string
```







---

### getDocuments



```php
Partner::getDocuments(  ): array
```







---

### getBirthDate



```php
Partner::getBirthDate(  ): null|string
```







---

### getPhones



```php
Partner::getPhones(  ): array
```







---

## Payment





* Full name: \PagSeguro\Services\PreApproval\Payment


### create



```php
Payment::create( \PagSeguro\Domains\Account\Credentials $credentials, \PagSeguro\Domains\Requests\PreApproval $preApproval )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$credentials` | **\PagSeguro\Domains\Account\Credentials** |  |
| `$preApproval` | **\PagSeguro\Domains\Requests\PreApproval** |  |




---