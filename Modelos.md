## Modelo Entidade Relacionamento (MER)

Lista de entidades, atributos e relacionamentos, que traz informações sobre tipos de dados, restrições, descrições e cardinalidades.

### Diagrama Entidade Relacionamento

![Diagrama Entidade Relacionamento](https://raw.githubusercontent.com/basedosdados/iac.wiki/main/out/Banco%20de%20Dados/diagrams/DER/DER.svg)

---

### Passo a passo do PlantUML

Para a criação dos diagramas é utilizado [PlantUML](http://plantuml.com/).  
Segue um breve passo a passo para a instalação dos pré-requisitos e aplicação.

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
