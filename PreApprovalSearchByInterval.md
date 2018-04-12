# Recorrências: Busca por intervalo de dias

> Esta consulta deve ser utilizada para consultar uma notificação recebida a fim de obter os dados da assinatura.
   */

## Exemplo
```php
try {
    $response = \PagSeguro\Services\PreApproval\Search\Interval::search(
        /** @var \PagSeguro\Domains\AccountCredentials | \PagSeguro\Domains\ApplicationCredentials $credential */
        $credential,
        /** @var integer $days */
        $days
    );
} catch (Exception $e) {
    die($e->getMessage());
}
```