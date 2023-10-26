## Pagamentos

Documentação dos fluxos de pagamentos

<!---------------------------------------->

### Inscrição ao criar a conta

1. Criar a conta
    1. `POST /api/v1/graphql CreateUpdateAccount`
    1. A conta no stripe é criada após a conta no backend
    1. A conta no stripe não é criada após a conta no backend
        1. Enviar mensagem de erro para o responsável
        1. Criar uma conta via `POST /payment/account/<account_id>`
1. Listar produtos e preços
    1. `POST /api/v1/graphql allDjstripePrice`
1. Criar uma inscrição vinculada a um preço
    1. `POST /payment/subscription/<account_id>/<price_id>/`

<!---------------------------------------->

### Inscrição após criar a conta

1. Listar produtos e preços
    1. `POST /api/v1/graphql allDjstripePrice`
1. Criar uma inscrição vinculada a um preço
    1. `POST /payment/subscription/<account_id>/<price_id>/`

<!---------------------------------------->

### Adicionar colaboradores à inscrição

`POST /payment/subscription/account/<account_id>`

<!---------------------------------------->

### Remover colaboradores da inscrição

`DELETE /payment/subscription/account/<account_id>`

<!---------------------------------------->

---

<!---------------------------------------->

## Referências

[Stripe: Build a subscription integration](https://stripe.com/docs/billing/subscriptions/build-subscriptions?ui=elements%C2%B4)