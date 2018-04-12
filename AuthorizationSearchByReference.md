# Consultando uma autorização por Código de Referência

> Com o Serviço de Consulta de Autorizações por Código de Referência é possível consultar as autorizações recebidas por suas aplicações através do código de referência. Para consultar autorizações por código de referência, você deve fazer uma requisição ao Serviço de Consulta de Autorizações, informando o código desejado. O PagSeguro irá retornar todas as autorizações direcionadas para sua conta que foram criadas com esse código.

## Exemplo
```php
/**
 * Formato: Y-m-dTH:i
 *
 * @var string $initialDate
 */
$initialDate = INITIAL_DATE;
/**
 * Formato: Y-m-dTH:i
 *
 * @var string $finalDate
 */
$finalDate = FINAL_DATE;

/** @var integer $page */
$page = PAGE;

/** @var integer $maxPerPage */
$maxPerPage = MAX_PER_PAGE;

$options = [
    'initial_date' => $initialDate,
    'final_date'   => $finalDate,
    'page'         => $page,
    'max_per_page' => $maxPerPage,
];

try {
    $response = \PagSeguro\Services\Application\Search\Reference::search(
        /** @var \PagSeguro\Domains\ApplicationCredentials $credential */
        $credential,
        /**
         * Código identificador da transação.
         * Código informado na criação da transação para fazer referência ao pagamento.
         *
         * Presença: Obrigatória.
         * Tipo: Texto. Formato: Livre, com no máximo 200 caracteres.
         *
         * @var string $reference
         */
        $reference,
        $options
    );
} catch (Exception $e) {
    die($e->getMessage());
}
```