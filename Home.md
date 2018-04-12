# Biblioteca de integração PagSeguro para PHP

## Descrição

A biblioteca PagSeguro em PHP é um conjunto de classes de domínio que facilitam, para o desenvolvedor PHP, a utilização
das funcionalidades que o PagSeguro oferece na forma de APIs. Com a biblioteca instalada e configurada, você pode
facilmente integrar funcionalidades como:

- Configuração
- Checkout
    - [Padrão](CheckoutDefault)
    - [Lightbox](CheckoutLightbox)
    - [Recorrência](CheckoutDefaultPreApproval)
    - Transparante
        - [Cartão de crédito](DirectCheckoutCreditCard)
        - [Débito On-Line](DirectCheckoutOnlineDebit)
        - [Boleto](DirectCheckoutBoleto)
        - [Recorrência](DirectPreApprovalAccession)
- Modelo de Aplicação
    - [Criar autorização](AuthorizationCreate)
    - Criar autorização com sugestão de cadastro:
        - [Empresarial](AuthorizationCreateCompany)
        - [Vendedor](AuthorizationCreateSeller)
    - Buscar authorizações:
        - [Por código](AuthorizationSearchByCode)
        - [Por data](AuthorizationSearchByDate)
        - [Por notificação](AuthorizationSearchByNotification)
        - [Por referência](AuthorizationSearchByReference)
- Notificações
    - [Autorização](NotificationsAuthorization)
    - [Recorrência](NotificationsPreApproval)
    - [Transação](NotificationsTransaction)
- Recorrência
    - Padrão
        - [Criar](PreApprovalCreate)
        - [Pagamento](PreApprovalCharge)
        - [Cancelar](PreApprovalCancel)
        - Buscar
            - [Por código](PreApprovalSearchByCode)
            - [Por data](PreApprovalSearchByDate)
            - [Por intervalo de dias](PreApprovalSearchByInterval)
            - [Por código de notificação](PreApprovalSearchByNotification)
    - Transparente
        - Plano
            - [Aderir](DirectPreApprovalAccession)
            - [Criar](DirectPreApprovalCreatePlan)
        - Adesão
            - [Alterar meio de pagamento](DirectPreApprovalChangePayment)
            - [Alterar status](DirectPreApprovalStatus)
            - [Cancelar](DirectPreApprovalCancel)
            - [Criar desconto](DirectPreApprovalDiscount)
        - Buscar
            - [Ordens de pagamento](DirectPreApprovalQueryPaymentOrders)
            - [Por data](DirectPreApprovalQuery)
            - [Por código de notificação](DirectPreApprovalQueryNotifications)
- Transações
    - [Buscar por código](TransactionsSearchByCode)
    - [Buscar por data](TransactionsSearchByDate)
    - [Buscar por referência](TransactionsSearchByReference)
    - [Buscar por abandonadas](TransactionsSearchAbandoned)
    - [Cancelar](TransactionsCancel)
    - [Estornar](TransactionsRefund)
