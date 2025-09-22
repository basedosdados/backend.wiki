## Fluxos

Documentação dos fluxos de pagamentos  

Nesse contexto vamos aderir as nomenclaturas:
- Conta para a conta criada na API
- Cliente para a conta criada no Stripe

<!---------------------------------------->

### Listar produtos e preços

`GRAPHQL allStripePrice`

<!---------------------------------------->

### Criar uma conta

1. Criar a conta
    1. `GRAPHQL createUpdateAccount`
1. Criar o cliente
    1. `GRAPHQL createStripeCustomer`

<!---------------------------------------->

### Criar  uma inscrição

1. Criar uma inscrição vinculada a um preço
    1. `GRAPHQL createStripeSubscription`
1. Confirmar a inscrição pela API do Stripe

<!---------------------------------------->

### Cancelar a inscrição

`GRAPHQL deleteStripeSubscription`

<!---------------------------------------->

### Adicionar colaboradores à inscrição

`GRAPHQL createStripeSubscriptionCustomer`

<!---------------------------------------->

### Remover colaboradores da inscrição

`GRAPHQL deleteStripeSubscriptionCustomer`

<!---------------------------------------->

## Referências

[Stripe: Build a subscription integration](https://stripe.com/docs/billing/subscriptions/build-subscriptions?ui=elements%C2%B4)

<!---------------------------------------->

## Apêndice

### Criar uma conta

```mermaid
sequenceDiagram
    participant Frontend
    participant Backend
    participant Stripe
    
    Frontend->>Backend: Criar conta
    Note right of Frontend: GRAPHQL createUpdateAccount
    Backend->>Backend: Criar conta
    Backend-->>Frontend: Retornar conta
    loop Cliente não criado
        Frontend->>Backend: Criar cliente
        Note right of Frontend: GRAPHQL createStripeCustomer
        Backend->>Stripe: Criar cliente
        Stripe-->>Backend: Retornar cliente se existir
        Backend-->>Backend: Salvar cliente se existir
        Backend-->>Frontend: Retornar cliente se existir
    end
```

### Criar uma inscrição

```mermaid
sequenceDiagram
    participant Frontend
    participant Backend
    participant Stripe

    loop Inscrição não criada
        Frontend->>Backend: Criar inscrição
        Note right of Frontend: GRAPHQL createStripeSubscription
        Backend->>Stripe: Criar inscrição
        Stripe-->>Backend: Retornar inscrição se existir
        Backend->>Backend: Salvar inscrição se existir
        Backend-->>Frontend: Retornar inscrição se existir
    end
    Frontend->>Stripe: Confirmar o pagamento
    Note right of Frontend: stripe.confirmPayment
    Stripe-->>Frontend: Retornar a confirmação se existir
```


**Fluxo de Nova Assinatura (com Período de Teste)**

```mermaid
sequenceDiagram
    participant Usuário
    participant Frontend
    participant Backend
    participant Stripe API
    participant Google Workspace

    Usuário->>Frontend: 1. Escolhe o plano "Pro"
    Frontend->>Backend: 2. Chama a mutação `createStripeSubscription`
    Backend->>Stripe API: 3. Cria um `SetupIntent` (pois é a 1ª assinatura)
    Stripe API-->>Backend: 4. Retorna o `client_secret` do SetupIntent
    Backend-->>Frontend: 5. Retorna o `client_secret`
    Frontend->>Usuário: 6. Exibe o formulário de cartão (Stripe Elements)
    Usuário->>Frontend: 7. Preenche os dados do cartão
    Frontend->>Stripe API: 8. Envia os dados do cartão para o Stripe
    
    Note over Stripe API: Stripe processa e armazena o método de pagamento.

    Stripe API-->>Backend: 9. Envia webhook: `setup_intent.succeeded`
    Backend->>Stripe API: 10. (No handler do webhook) Cria a assinatura com 7 dias de trial
    Stripe API-->>Backend: 11. Envia webhook: `customer.subscription.created` (status: `trialing`)
    
    Note over Backend: Handler `handle_subscription` é acionado.
    
    Backend->>Google Workspace: 12. Adiciona usuário ao grupo "Pro" (`add_user`)
    Google Workspace-->>Backend: Confirmação
    Backend-->>Usuário: Acesso "Pro" liberado
```

**Fluxo de Assinatura (Sem Período de Teste)**

```mermaid
sequenceDiagram
    participant Usuário
    participant Frontend
    participant Backend
    participant Stripe API
    participant Google Workspace

    Usuário->>Frontend: 1. Escolhe o plano "Pro"
    Frontend->>Backend: 2. Chama a mutação `createStripeSubscription`
    
    Note over Backend: Backend verifica que o usuário não tem direito a trial.

    Backend->>Stripe API: 3. Cria uma assinatura com `payment_behavior="default_incomplete"`
    Stripe API-->>Backend: 4. Retorna o objeto da assinatura, incluindo o `client_secret` do `PaymentIntent` da primeira fatura
    Backend-->>Frontend: 5. Retorna o `client_secret`
    
    Frontend->>Usuário: 6. Exibe o formulário de cartão (Stripe Elements) para pagamento
    Usuário->>Frontend: 7. Preenche os dados e confirma o pagamento
    Frontend->>Stripe API: 8. Envia os dados para o Stripe confirmar o pagamento
    
    Note over Stripe API: Stripe processa o pagamento.

    Stripe API-->>Backend: 9. Envia webhook: `customer.subscription.created` (status: `active`)
    
    Note over Backend: Handler `handle_subscription` é acionado.
    
    Backend->>Google Workspace: 10. Adiciona usuário ao grupo "Pro" (`add_user`)
    Google Workspace-->>Backend: Confirmação
    Backend-->>Usuário: Acesso "Pro" liberado
```


**Fluxo de Cancelamento de Assinatura**

```mermaid
sequenceDiagram
    participant Usuário
    participant Frontend
    participant Backend
    participant Stripe API
    participant Google Workspace

    Usuário->>Frontend: 1. Solicita o cancelamento da assinatura
    Frontend->>Backend: 2. Chama a mutação `deleteStripeSubscription`
    Backend->>Stripe API: 3. Agenda o cancelamento no final do período (`cancel_at_period_end=true`)
    Stripe API-->>Backend: Confirmação
    Backend-->>Frontend: 4. Confirma que o cancelamento foi agendado
    
    Note over Stripe API: O tempo passa...
    Note over Stripe API: Fim do período de faturamento chega.

    Stripe API-->>Backend: 5. Envia webhook: `customer.subscription.deleted`
    
    Note over Backend: Handler `unsubscribe` é acionado.

    Backend->>Google Workspace: 6. Remove usuário do grupo "Pro" (`remove_user`)
    Google Workspace-->>Backend: Confirmação
    Backend-->>Usuário: Acesso "Pro" revogado
```


**Fluxo de Adição de Membro à Assinatura**

```mermaid
sequenceDiagram
    participant Admin
    participant Frontend
    participant Backend
    participant Google Workspace

    Admin->>Frontend: 1. Adiciona e-mail do novo membro
    Frontend->>Backend: 2. Chama a mutação `addStripeSubscriptionMember`
    
    Note over Backend: Valida se o Admin é dono da assinatura.

    Backend->>Google Workspace: 3. Adiciona novo membro ao grupo "Pro" (`add_user`)
    Google Workspace-->>Backend: Confirmação
    Backend-->>Frontend: 4. Retorna sucesso (ok: true)
    Frontend-->>Admin: 5. Confirma que o membro foi adicionado
```

