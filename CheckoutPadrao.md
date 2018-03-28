# Checkout Padrão

Para iniciar uma requisição de pagamento, você precisa fazer uma chamada à API de Pagamentos do PagSeguro informando os
dados do pagamento. Esta requisição cria um código identificador e, com este código, você pode direcionar o comprador
para o site do PagSeguro, onde ele realizará o pagamento.

## Abstração da chamada à API  

Class Payment

* Full name: [\PagSeguro\Domains\Requests\Payment](DomainsRequestPayment)

### Exemplo
```php

payment = new \PagSeguro\Domains\Requests\Payment();

/**
 * Lista de itens contidos na transação. O número de itens sob este elemento corresponde ao valor de itemCount.
 *
 * @var array $items
 */
$items = [$items];

$payment->setItems($items);

/**
 * Moeda utilizada. Indica a moeda na qual o pagamento será feito. No momento, a única opção disponível é BRL (Real).
 *
 * @var string $currency
 */
$payment->setCurrency($currency);

/**
 * Valores extras a serem cobrados. Formato: Decimal, com duas casas decimais separadas por ponto (p.e., 1234.56),
 * maior que 0.00 e menor ou igual a 9999999.00.
 *
 * @var string $extraAmount
 */
$payment->setExtraAmount($extraAmount);

/**
 * Código de referência da transação. Informa o código que foi usado para fazer referência ao pagamento.
 * Este código foi fornecido no momento do pagamento e é útil para vincular as transações do PagSeguro às vendas
 * registradas no seu sistema. Formato: Livre, com o limite de 200 caracteres.
 *
 * Opcional
 *
 * @var string $reference
 */
$payment->setReference($reference);

/** @var TYPE_NAME $redirectUrl */
$payment->setRedirectUrl($redirectUrl);

/**
 * URL para envio de notificações. Formato: Uma URL válida, com limite de 255 caracteres.
 *
 * @var string $notificationUrl
 */
$payment->setNotificationUrl($notificationUrl);

// Dados do comprador
/**
 * Nome completo do comprador. Especifica o nome completo do comprador que está realizando o pagamento. Este campo é
 * opcional e você pode enviá-lo caso já tenha capturado os dados do comprador em seu sistema e queira evitar que ele
 * preencha esses dados novamente no PagSeguro. Formato: No mínimo duas sequências de caracteres, com o limite total de
 * 50 caracteres.
 *
 * Opcional
 *
 * @var string $senderName
 */
$payment->setSender()->setName($senderName);

/**
 * E-mail do comprador. Especifica o e-mail do comprador que está realizando o pagamento. Este campo é opcional e você
 * pode enviá-lo caso já tenha capturado os dados do comprador em seu sistema e queira evitar que ele preencha esses
 * dados novamente no PagSeguro. Formato: Um e-mail válido (p.e., usuario@site.com.br), com no máximo 60 caracteres.
 *
 * Opcional
 *
 * @var string $senderEmail
 */
$payment->setSender()->setEmail($senderEmail);

/** @var \PagSeguro\Domains\Phone $phone */
$payment->setSender()->setPhone()->instance($phone);
/** @var \PagSeguro\Domains\Document $document */
$payment->setSender()->setDocument()->instance($document);

// Endereço
/**
 * Endereço Obrigatorio. Informa se ira ter endereço de entrega. Formato: null, true or false
 *
 * @var \PagSeguro\Domains\Address $address
 */
$payment->setShipping()->setAddress()->instance($address);

/**
 * Valor do frete. Formato: Decimal, com duas casas decimais separadas por ponto (p.e., 1234.56), maior que 0.00 e
 * menor ou igual a 9999999.00.
 *
 * Opcional
 *
 * @var \PagSeguro\Domains\ShippingCost $shippingCost
 */
$payment->setShipping()->setCost()->instance($shippingCost);

/**
 * Tipo de frete. Informa o tipo de frete a ser usado para o envio do produto. Esta informação é usada pelo PagSeguro
 * para calcular, junto aos Correios, o valor do frete a partir do peso dos itens. Os valores aceitos e seus
 * significados são: 1 - Encomenda normal (PAC), 2 - SEDEX, 3 - Tipo de frete não especificado. Formato: Um número
 * inteiro entre 1 e 3.
 *
 * Opcional
 *
 * @var \PagSeguro\Domains\ShippingType $shippingType
 */
$payment->setShipping()->setType()->instance($shippingTyp);

/*
 * Custom info
 */
$payment->addParameter()->withParameters('itemId', '0003')->index(3);
$payment->addParameter()->withParameters('itemDescription', 'Notebook Amarelo')->index(3);
$payment->addParameter()->withParameters('itemQuantity', '1')->index(3);
$payment->addParameter()->withParameters('itemAmount', '200.00')->index(3);

/*
 * Set discount by payment method
 */
$payment->addPaymentMethod()->withParameters(
    PagSeguro\Enum\PaymentMethod\Group::CREDIT_CARD,
    PagSeguro\Enum\PaymentMethod\Config\Keys::DISCOUNT_PERCENT,
    10.00
);

/*
 * Set max installments without fee
 */
$payment->addPaymentMethod()->withParameters(
    PagSeguro\Enum\PaymentMethod\Group::CREDIT_CARD,
    PagSeguro\Enum\PaymentMethod\Config\Keys::MAX_INSTALLMENTS_NO_INTEREST,
    2
);

/*
 * Set max installments
 */
$payment->addPaymentMethod()->withParameters(
    PagSeguro\Enum\PaymentMethod\Group::CREDIT_CARD,
    PagSeguro\Enum\PaymentMethod\Config\Keys::MAX_INSTALLMENTS_LIMIT,
    6
);

/*
 * Set accepted payments methods group
 */
$payment->acceptPaymentMethod()->groups(
    \PagSeguro\Enum\PaymentMethod\Group::CREDIT_CARD,
    \PagSeguro\Enum\PaymentMethod\Group::BALANCE
);

/*
 * Set accepted payments methods
 */
$payment->acceptPaymentMethod()->name(\PagSeguro\Enum\PaymentMethod\Name::DEBITO_ITAU);

/*
 * Exclude accepted payments methods group
 */
$payment->excludePaymentMethod()->group(\PagSeguro\Enum\PaymentMethod\Group::BOLETO);

try {
    /** @var \PagSeguro\Domains\Requests\Payment $payment */
    $response = $payment->register(
    /** @var \PagSeguro\Domains\AccountCredentials | \PagSeguro\Domains\ApplicationCredentials $credential */
        $credential
    );
} catch (Exception $e) {
    die($e->getMessage());
}

```