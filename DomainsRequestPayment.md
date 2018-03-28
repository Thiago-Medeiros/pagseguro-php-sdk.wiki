---

## Payment

Class Payment



* Full name: \PagSeguro\Domains\Requests\Payment
* Parent class: \PagSeguro\Domains\Requests\Checkout\Payment\Request


### accept



```php
Payment::accept(  ): \PagSeguro\Resources\Factory\Request\Accepted
```







---

### exclude



```php
Payment::exclude(  ): \PagSeguro\Resources\Factory\Request\Accepted
```







---

### getAttributeMap



```php
Payment::getAttributeMap(  )
```







---

### setCurrency



```php
Payment::setCurrency(  $currency )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$currency` | **** |  |




---

### getCurrency



```php
Payment::getCurrency(  ): mixed
```







---

### setExtraAmount



```php
Payment::setExtraAmount(  $extraAmount )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$extraAmount` | **** |  |




---

### getExtraAmount



```php
Payment::getExtraAmount(  ): mixed
```







---

### addItems



```php
Payment::addItems(  )
```







---

### setItems



```php
Payment::setItems(  $items )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$items` | **** |  |




---

### getItems



```php
Payment::getItems(  )
```







---

### itemLenght



```php
Payment::itemLenght(  )
```







---

### addMetadata



```php
Payment::addMetadata(  )
```







---

### setMetadata



```php
Payment::setMetadata(  $metadata )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$metadata` | **** |  |




---

### getMetadata



```php
Payment::getMetadata(  )
```







---

### metadataLenght



```php
Payment::metadataLenght(  )
```







---

### getUrl



```php
Payment::getUrl(  )
```







---

### setUrl



```php
Payment::setUrl(  $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **** |  |




---

### addParameter



```php
Payment::addParameter(  )
```







---

### setParameter



```php
Payment::setParameter(  $parameter )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parameter` | **** |  |




---

### getParameter



```php
Payment::getParameter(  )
```







---

### parameterLenght



```php
Payment::parameterLenght(  )
```







---

### addPaymentMethod



```php
Payment::addPaymentMethod(  )
```







---

### setPaymentMethod



```php
Payment::setPaymentMethod(  $paymentMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$paymentMethod` | **** |  |




---

### getPaymentMethod



```php
Payment::getPaymentMethod(  )
```







---

### paymentMethodLenght



```php
Payment::paymentMethodLenght(  )
```







---

### getPreApproval



```php
Payment::getPreApproval(  ): \PagSeguro\Domains\PreApproval
```







---

### setPreApproval



```php
Payment::setPreApproval(  ): \PagSeguro\Domains\PreApproval
```







---

### setSender



```php
Payment::setSender(  ): \PagSeguro\Domains\Requests\Adapter\Sender
```







---

### getSender



```php
Payment::getSender(  ): \PagSeguro\Domains\Sender
```







---

### __construct



```php
Payment::__construct(  )
```







---

### setShipping



```php
Payment::setShipping(  )
```







---

### getShipping



```php
Payment::getShipping(  )
```







---

### setReference



```php
Payment::setReference(  $reference )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$reference` | **** |  |




---

### getReference



```php
Payment::getReference(  )
```







---

### getReceiverEmail



```php
Payment::getReceiverEmail(  )
```







---

### setReceiverEmail



```php
Payment::setReceiverEmail(  $receiverEmail )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$receiverEmail` | **** |  |




---

### register



```php
Payment::register(  $credentials, boolean $onlyCode = false ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$credentials` | **** |  |
| `$onlyCode` | **boolean** |  |




---