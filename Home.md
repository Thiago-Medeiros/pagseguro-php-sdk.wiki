# Biblioteca de integração PagSeguro para PHP

## Descrição

A biblioteca PagSeguro em PHP é um conjunto de classes de domínio que facilitam, para o desenvolvedor PHP, a utilização
das funcionalidades que o PagSeguro oferece na forma de APIs. Com a biblioteca instalada e configurada, você pode
facilmente integrar funcionalidades como:


## Requisitos

 - [PHP] 5.4.27+ || 5.5+ || 5.6+
 - [SPL]
 - [cURL]
 - [SimpleXml]
 - [Composer]
 
## Instalação

```
composer require pagseguro/pagseguro-php-sdk
```

### Funcionalidades

- Configuração
- Checkout
    - [Padrão](CheckoutPadrao)
    - [Lightbox](CheckoutLightbox)
    - [Recorrência](CheckoutPreApproval)
    - Transparante
        - Cartão de crédito
        - Débito On-Line
        - Boleto
        - Recorrência
- Modelo de Aplicação
    - [Criar autorização](ModeloAplicaoCriarAutorizacao)
    - Criar autorização com sugestão:
        - [Empresarial](ModeloAplicaoCriarAutorizacaoEmpresarial)
        - [Vendedor](ModeloAplicaoCriarAutorizacaoVendedor)
    - Buscar authorizações:
        - [Por código](ModeloAplicacaoBuscaPorCodigo)
        - [Por data](ModeloAplicacaoBuscaPorData)
        - [Por notificação](ModeloAplicacaoBuscaPorCodigoDeNotificacao.md)
        - [Por referência](ModeloAplicacaoBuscaPorReferencia.md)
- Notificações
- Recorrência
    - Padrão
        - Criar
        - Carregar
        - Cancelar
        - Buscar
            - Por código
            - Por data
            - Por intervalo de dias
            - Por código de notificação
    - Transparente
        - Plano
            - Aderir
            - Criar
            - Cancelar
        - Adesão
            - Alterar meio de pagamento
            - Alterar status
            - Cancelar
            - Criar desconto
        - Buscar
            - Ordens de pagamento
            - Por data
            - Por código
            - Por código de notificação
            - Por status
- Transações
    - Buscar por código
    - Buscar por data
    - Buscar por referência
    - Buscar por referência
    - Buscar por abandonadas
    - Cancelar
    - Estornar