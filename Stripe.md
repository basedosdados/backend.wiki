# Stripe

## Configuração do Stripe no Django

Documentação de referência: [dj-stripe API Keys](https://dj-stripe.dev/2.8/api_keys/)

### Configuração das chaves API:
1. Acesse a área de API Keys no Stripe
2. Insira o token de acesso privado da conta
3. Execute no container da aplicação:
``` python
python manage.py djstripe_sync_models
```
Este comando sincroniza os modelos do Stripe com a aplicação Django.

> ⚠️ A sincronização interage diretamente com os dados do Stripe. Tenha cuidado ao modificar ou excluir campos, pois as alterações podem ser irreversíveis.

### Configuração de Webhooks:
1. Após a sincronização, acesse `Webhook endpoints` no Stripe
2. Crie um novo webhook para integrar o ambiente Django com o Stripe