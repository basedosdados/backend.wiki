## Boas Práticas

### [Branches Workflow](https://www.hostgator.com.br/blog/git-flows-versoes-de-um-codigo/)

Seguindo o modelo de três branches principais usadas aqui na BD - Main (Produção), Staging e Development (Dev) - o modelo de utilização de branches será baseado no Git Flow, mantendo essas três como fixas do repositório do backend.
Considera-se uma boa prática pois usa-se a branch de Dev para testar novas funcionalidades e correções que forem necessárias. A branch de Staging permanece como a réplica de produção, onde também servirá para debbug de forma mais assertiva de possíveis erros que ocorrerem em produção. E temos a branch Main que é Produção, onde para alguma alteração subir para Prod, deve-se passar pelo fluxo: **Dev -> Staging -> Prod**. 

#### Segue o fluxo:
1. Dentro do seu repositório local entre na branch main: `git checkout main`
2. Atualize a branch main local com a origem: `git pull origin main`
3. Após estar atualizado, crie uma nova branch: `git checkout -b [tipo da branch]/nome-da-branch`  
> _O **tipo** da branch pode ser: **Feat**, **Fix**, **Chore**, **Doc** ou **Test**_  
> _O **nome da sua branch** deve seguir lower_case e com - para separação de palavras._  
4. Faça as alterações de código necessárias, adicione as alterações na sua branch com `git add` e depois utilize [padrões de commit](https://medium.com/linkapi-solutions/conventional-commits-pattern-3778d1a1e657#:~:text=Subject%3A%20Imperativo%20ao%20inv%C3%A9s%20de%20pret%C3%A9rito%20(modo%20passado)) na mensagem do `git commit -m "mensagem-de-commit"`
5. Realize o _Push_ para sua branch no github: `git push -u origin [tipo da branch]/nome-da-branch`  

#### Seguindo com sua branch no GitHub:
1. Abra o PR da sua branch apontando para o ambiente de Dev e então realize as validações e testes necessários.
2. Abra um novo PR  da sua branch apontando para Staging e então realize as validações e testes novamente (Agora estará sendo testado já simulando o ambiente de Produção, visto que Staging é uma réplica da Main)
3. Abra um novo PR da sua branch apontando para Main. Aqui será necessário Code Review e também passar na pipeline de validações do PR (Python Lint, Pull Request Lint e etc.) e então poderá ser mergado para Main (Prod).

> **NÃO UTILIZE O UPDATE BRANCH dentro do seu PR nos ambientes de _staging_ e _dev_!!** Isso irá puxar todas as alterações do ambiente para seu PR e sujar sua branch, o que não é o correto. Caso você esteja comparando sua branch com a **main** pode utilizar o UPDATE BRANCH, assim teremos a certeza de que se houver conflito de código, será resolvido antes do merge com a main. Lembrando sempre de testar novamente caso o conflito de código ocorra (testar em staging novamente)!

### [Integração Continua](https://martinfowler.com/articles/continuousIntegration.html)

No nosso contexto se refere ao uso das ferramentas de pre-commit e github actions para garantir que o código mergeado tenha sempre o mesmo padrão, seja funcional ou estético. Para esse fim se recomenda instalar o projeto via [poetry](https://python-poetry.org/) incluindo as dependências de desenvolvimento, e em seguida instalar os pre-commit hooks via código abaixo:

```bash
poetry install --with=dev && pre-commit install
```

Uma vez instalados esses hooks irão executar sempre que um commit for realizado. Atualmente alguns repositórios contam com fluxos que executam testes e checam a formatação de arquivos python, sql e yaml. É recomendado que um pull request seja mergeado apenas após todas as validações tenham finalizado com sucesso.
