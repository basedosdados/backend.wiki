## Fluxos

Documentação dos fluxos de pagamentos

<!---------------------------------------->

### Listar produtos e preços

`POST /api/v1/graphql allDjstripePrice`

<!---------------------------------------->

### Criar uma conta

1. Criar a conta
    1. `POST /api/v1/graphql CreateUpdateAccount`
    1. O cliente no stripe é criado após a conta no backend
    1. O cliente no stripe não é criado após a conta no backend
        1. Enviar mensagem de erro para o responsável
        1. Criar um cliente no stripe via endpoint
            1. `POST /payment/customer/<account_id>`
1. Atualizar os dados do cliente
    1. `PUT /payment/customer/<account_id>`

<!---------------------------------------->

### Criar  uma inscrição

1. Criar uma inscrição vinculada a um preço
    1. `POST /payment/subscription/`
    1. `POST /payment/customer/<account_id>/subscription/`

<!---------------------------------------->

### Cancelar a inscrição

`DELETE /payment/subscription/<subscription_id>`  
`DELETE /payment/customer/<account_id>/subscription/<subscription_id>`

<!---------------------------------------->

### Adicionar colaboradores à inscrição

`POST /payment/customer/<account_id>/subscription/<subscription_id>`

<!---------------------------------------->

### Remover colaboradores da inscrição

`DELETE /payment/customer/<account_id>/subscription/<subscription_id>`

<!---------------------------------------->

## Recursos

Documentação dos recursos de pagamento

`POST /payment/customer/<account_id>`

```json
{
    "account_id": "...",
    "email": "...",
    "address": {
        "line1": "Rua Augusta, 100",
        "city": "São Paulo",
        "state": "SP",
        "country": "BR",
        "postal_code": "01304-000",
    }
}
```
```json
  
```

<!---------------------------------------->

`PUT /payment/customer/<account_id>`

```json
{
    "account_id": "...",
    "email": "...",
    "address": {
        "line1": "Rua Augusta, 100",
        "city": "São Paulo",
        "state": "SP",
        "country": "BR",
        "postal_code": "01304-000",
    }
}
```
```json
  
```

<!---------------------------------------->

`POST /payment/subscription/`  
`POST /payment/customer/<account_id>/subscription/`

```json
{
    "account_id": "...",
    "price_id": "..."
}
```
```json
{
    "subscription_id": "...",
    "client_secret": "..."
}
```

<!---------------------------------------->

`DELETE /payment/subscription/<subscription_id>`  
`DELETE /payment/customer/<account_id>/subscription/<subscription_id>`

```json
  
```

<!---------------------------------------->

`POST /payment/customer/<account_id>/subscription/<subscription_id>`

```json
{
    "account_id": "...",
    "subscription_id": "..."
}
```
```json
  
```

<!---------------------------------------->

`DELETE /payment/customer/<account_id>/subscription/<subscription_id>`

```json
  
```
```json
  
```

<!---------------------------------------->

## Requisitos

- [ ] Autenticar
  - [ ] Inscrever/cancelar inscrição
  - [ ] Adicionar/remover colaborador

<!---------------------------------------->

## Referências

[Stripe: Build a subscription integration](https://stripe.com/docs/billing/subscriptions/build-subscriptions?ui=elements%C2%B4)