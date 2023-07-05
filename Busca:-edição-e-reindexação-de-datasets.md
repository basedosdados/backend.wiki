Para a busca, usamos um plugin, o [django-haystack](https://django-haystack.readthedocs.io/en/master/) (usando o Elasticsearch como backend). Este plugin é responsável por atualizar os índices de modelos, de acordo com as configuraçòes em `search_indexes.py`, para atualização da busca e suas informações relacionadas. Como nossa busca se limita aos datasets e seus modelos relacionados, quando um modelo indexado (dataset) é criado ou atualizado, ele faz sua indexação corretamamente. Porém, ao editar modelos relacionados, a indexação não altera os índices relativos a estes modelos, uma vez que eles não fazem parte do índice de datasets (eles estão presentes de "forma reversa"). Sendo assim, mudanças nestes modelos são refletidas nos índices do Elasticsearh apenas quando é feito um `rebuild_index`(management command que é parte do plugin).

Isso está trazendo alguns problemas, com números de tabelas abertas, fechadas etc. que precisam ter uma forma mais "inteligente" de atualizar a indexação do Elasticsearch. Além disso, o GCS usa um bucket com uma chave de permissionamento que está limitada a sete dias. Dessa forma é necessário rodar o `rebuild_index` pelo menos a cada 7 dias.

Nenhum dos fatos acima citados são "eficientes" e é necessário estudar formas de automatizar mais o processo. Por ora, o que fazemos é o seguinte:

1. Usar o Lens (configurado para acesso aos pods)
2. Abrir um shell no pod do ambiente (`dev`, `prod` ou `staging`[<sup>[1]</sup>](#1)).
3. No shell, rodar o comanto `python manage.py rebuild_index --batch-size 100 --workers 4 --verbosity 3 --noinput`
4. Com isso, os índices de modelos relacionados serão atualizados, assim como as imagens, com um novo token com 7 dias de validade.

<a name=1></a><sup>[1]</sup> Para permitir que o ambiente de staging do CKAN continue acessível, o atual ambiente de `staging` usa a url  https://homologation.basedosdados.org/admin

**Esta página será atualizada com as mudanças futuras na busca**