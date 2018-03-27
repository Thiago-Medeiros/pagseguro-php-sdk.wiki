# Checkout Padrão

## Exemplo
```php

$payment = new \PagSeguro\Domains\Requests\Payment();

$payment->addItems()->withParameters(
    '0001',
    'Notebook prata',
    2,
    130.00
);

$payment->setCurrency('BRL');

$payment->setExtraAmount(11.5);

$payment->setReference($reference);

$payment->setRedirectUrl($redirectUrl);

$payment->setNotificationUrl($noficationUrl);

$payment->setSender()->setName('John Doe');
$payment->setSender()->setEmail('john@doe.com');

/** @var \PagSeguro\Domains\Phone $phone */
$payment->setSender()->setPhone()->instance($phone);
/** @var \PagSeguro\Domains\Document $document */
$payment->setSender()->setDocument()->instance($document);

/** @var \PagSeguro\Domains\Address $address */
$payment->setShipping()->setAddress()->instance($address);
$payment->setShipping()->setCost()->withParameters(20.00);
$payment->setShipping()->setType()->withParameters(\PagSeguro\Enum\Shipping\Type::SEDEX);

$payment->addParameter()->withParameters('itemId', '0003')->index(3);
$payment->addParameter()->withParameters('itemDescription', 'Notebook Amarelo')->index(3);
$payment->addParameter()->withParameters('itemQuantity', '1')->index(3);
$payment->addParameter()->withParameters('itemAmount', '200.00')->index(3);

$payment->addPaymentMethod()->withParameters(
    PagSeguro\Enum\PaymentMethod\Group::CREDIT_CARD,
    PagSeguro\Enum\PaymentMethod\Config\Keys::DISCOUNT_PERCENT,
    10.00
);

$payment->addPaymentMethod()->withParameters(
    PagSeguro\Enum\PaymentMethod\Group::CREDIT_CARD,
    PagSeguro\Enum\PaymentMethod\Config\Keys::MAX_INSTALLMENTS_NO_INTEREST,
    2
);

$payment->addPaymentMethod()->withParameters(
    PagSeguro\Enum\PaymentMethod\Group::CREDIT_CARD,
    PagSeguro\Enum\PaymentMethod\Config\Keys::MAX_INSTALLMENTS_LIMIT,
    6
);


$payment->acceptPaymentMethod()->groups(
    \PagSeguro\Enum\PaymentMethod\Group::CREDIT_CARD,
    \PagSeguro\Enum\PaymentMethod\Group::BALANCE
);

$payment->acceptPaymentMethod()->name(\PagSeguro\Enum\PaymentMethod\Name::DEBITO_ITAU);

$payment->excludePaymentMethod()->group(\PagSeguro\Enum\PaymentMethod\Group::BOLETO);

try {
    /** @var \PagSeguro\Domains\Requests\Payment $payment */
    $response = $payment->register(
        /** @var \PagSeguro\Domains\AccountCredentials | \PagSeguro\Domains\ApplicationCredentials $credential */
        $credential,
        true
    );
} catch (Exception $e) {
    die($e->getMessage());
}

```
Para exibir o lightbox é necessário utilizar funções em javascript como descrito abaixo:

A integração com o Checkout Lightbox ocorre através de uma API JavaScript, portanto o passo seguinte é importar na página de pagamento o seguinte JavaScript:


```jsx

    <script type="text/javascript"
        src="https://stc.pagseguro.uol.com.br/pagseguro/api/v2/checkout/pagseguro.lightbox.js">
    </script>

```

Esse JavaScript possui o método PagSeguroLightbox que inicia o processo de pagamento.

Neste passo você encaminhará os dados do seu checkout como os dados dos produtos, dados do cliente e informações sobre a entrega. Para isso você utilizará o código de checkout obtido na chamada à API de Pagamentos. Esse código pode ser passado por parâmetro String ou em formato JSON. Veja os exemplos abaixo:

```jsx

    PagSeguroLightbox(CODIGO_GERADO_PELO_PHP);

```

[mais detalhes sobre as funções javascript](https://devpagseguro.readme.io/docs/checkout-web-usando-a-tela-do-pagseguro#section-lightbox)