# Recorrências: Busca por código de notificação

> Esta consulta deve ser utilizada para consultar uma notificação recebida a fim de obter os dados da assinatura.
   */

## Exemplo
```php
try {
    $response = \PagSeguro\Services\PreApproval\Search\Notification::search(
        /** @var \PagSeguro\Domains\AccountCredentials | \PagSeguro\Domains\ApplicationCredentials $credential */
        $credential,
        /** @var string $notificationPreApprovalCode */
        $notificationPreApprovalCode
    );
} catch (Exception $e) {
    die($e->getMessage());
}
```