# Checkout Padrão

## Exemplo

```php

/** @var \PagSeguro\Domains\Requests\Payment $payment */
$response = $payment->register(
    /** @var \PagSeguro\Domains\AccountCredentials | \PagSeguro\Domains\ApplicationCredentials $credential */
    $credential
);

```