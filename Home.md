Boas vindas!

Nesta documentação voce encontrará informações sobre os requisitos funcionais e não funcionais da plataforma Base dos Dados. Também está presente a documentação do banco de dados.

Conteúdo:

- [Modelo Entidade Relacionamento](https://github.com/basedosdados/api/wiki/MER)

Para a criação dos diagramas é utilizado [plantuml](http://plantuml.com/). Abaixo um breve passo a passo para a instalação dos pré-requisitos e aplicação.

Mac OS X:

1. Instalar o java

    ```bash
    brew install java
    ```

    Crie um link simbólico para o java

    ```bash
    sudo ln -sfn $(brew --prefix)/opt/openjdk/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk.jdk
    ```

    Adicione o java ao PATH

    ```bash
    echo 'export PATH="/usr/local/opt/openjdk/bin:$PATH"' >> ~/.zshrc
    ```

    Exporte a variável _CPPFLAGS_ para que o java seja encontrato por outros compiladores

    ```bash
    export CPPFLAGS="-I/usr/local/opt/openjdk/include"
    ```

2. Instalar o graphviz

    ```bash
    brew install graphviz
    ```

3. Instalar o plantuml

    ```bash
    brew install plantuml
    ```

    > **Note**
    > Instale a extensão [PlantUML](https://marketplace.visualstudio.com/items?itemName=jebbs.plantuml) no VSCode para visualizar os diagramas no editor.

