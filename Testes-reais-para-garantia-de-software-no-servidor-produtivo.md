A seguir [testes de regressão](https://pt.stackoverflow.com/a/13795/4186).

- Devido à _hardcoding_, qualquer base `ingest` [depende](https://github.com/digital-guard/preserv/blob/main/src/ingest-step1-ini.sql#L21) da `dl03t_main`.
- Vamos usar apenas a base `ingest1`, e não adulterar mais nada no servidor.
- É possível trocar `ingest1` por outra com os devidos cuidados e parametrizações.

## Preparo do ambiente e da base

```sh
pushd /var/gits/_a4a/pg_pubLib-v1
git pull

pushd /var/gits/_dg/preserv/src
git pull

make fix_permissions # vai solicitar sudor

make # vai listar as opções

make ini_ingest pg_db=ingest1 # cria base ingest1
```


## Preparo do processo de ingestão
```sh

make fix_permissions # vai solicitar sudor

pushd /var/gits/_dg/preserv-BR/src
git pull

make # vai listar as opções
make all # copia makefile inicial em todas as pastas de dados

pushd /var/gits/_dg/preserv-BR/data/

ls  # vamos seguir a ordem alfabética

```

## Exemplo do pk42.01

Verificando a situação no filesystem:

```sh
make fix_permissions # vai solicitar sudor
pushd /var/gits/_dg/preserv-BR/data/
ls AC/RioBranco/_pk0042.01/
grep "^42" donor.csv
grep ",42,1" donatedPack.csv
pushd  AC/RioBranco/_pk0042.01/
more sha256sum.txt
grep file  make_conf.yaml
# ... até aqui foi só conferir se batem IDs, hashes e títulos

more make_conf.yaml
# detectamos problemas por ser antigo: falta licença, faltam file sizes, etc.

make me # para a ingest indicada em commomFirst.yaml ou make me pg_db=ingestXX para uma ingest diferente.
        # Idem para qualquer target em preserv-BR
# .. responder senhas ENTERs etc.
make all_layers
make all_joins # se existir a necessidade.
```
## Exemplo do pk0004.01 (OpenStreetMap)

```sh
make fix_permissions # vai solicitar sudor

pushd /var/gits/_dg/preserv-BR/data/_pk0004.01
ls _pk0004.01/
grep "^4," donor.csv
grep ",4,1" donatedPack.csv
pushd  _pk0004.01/
more sha256sum.txt
grep file  make_conf.yaml
# ... até aqui foi só conferir se batem IDs, hashes e títulos

more make_conf.yaml
# detectamos problemas por ser antigo: falta licença, faltam file sizes, etc.

make me # para a ingest indicada em commomFirst.yaml ou make me pg_db=ingestXX para uma ingest diferente.

make openstreetmap # executar antes da ingestão, apenas uma vez.
# .. responder senhas ENTERs etc.
make all_layers

```
## Publicação

Ver pacotes principais em [preserv/issues/48](https://github.com/digital-guard/preserv/issues/48).

### Geração dos arquivos publicavéis

Executar `make publicating_geojsons_<nome_do_layer>`

Por exemplo: `make publicating_geojsons_via` gera os arquivos publicáveis no diretório `/var/gits/_dg/preservCutGeo-BR2021/data/AC/RioBranco/_pk0042.01/via/` a partir de view criada com os dados obtidos do processo de ingestão do `layer via` na base `ingest1`.

O `target audit-geojsons_<nome do layer>` exibe informações sobre os arquivos gerados.

Atualmente, apenas em casos excepcionais é necessário recorrer a [busca de parametros de distribuição](https://github.com/digital-guard/preserv/blob/main/docs/pt/man-diversos.md#par%C3%A2metros-de-publica%C3%A7%C3%A3o).

### Subir arquivos para o repositório
O pull dos arquivos gerados deve serfeito em branch diferente da main e exclusiva para o pacote de dados, para aguardar aprovação.

### Copiar informações para DL03t_main
Após subir os arquivos para o repositório, o conteúdo da tabela `ingest.donated_packcomponent` deve ser copiado para a tabela `optim.donated_PackComponent_not_approved` em `DL03t_main`, utilizando:

```
pushd /var/gits/_dg/preserv/src
make to_donated_packcomponent pg_db=ingestXX pg_datalake=dl03t_main
```

### Aprovação
A aprovação se dá pela avaliação dos arquivos e merge com a branch main.
No banco de dados, em `DL03t_main`, para mover os dados de `optim.donated_PackComponent_not_approved` para `optim.donated_PackComponent` utilizar:

```
pushd /var/gits/_dg/preserv/src
make approved_donated_packcomponent id=ZZ pg_datalake=dl03t_main
```
A variável `id` pode ser obtida em `SELECT * FROM optim.donated_PackComponent_not_approved;`.

### Publicação de páginas

Já temos **documentação**, ver e organizar por exemplo [docs/pt/man-diversos seção de parâmetros](https://github.com/digital-guard/preserv/blob/main/docs/pt/man-diversos.md#par%C3%A2metros-de-publica%C3%A7%C3%A3o).

O target 

`generate_pages pg_datalake=dl03t_main folder= isolabel= pk=`

gera em _folder_ as páginas referentes ao _isolabel_ e ao _pk_ (exemplo: _pk0042.01), utilizando os dados presentes em `optim.donated_PackComponent` em _pg_datalake_. Também é gerada uma _index.html_ onde a lista não ordenada possui os hiperlinks para todos os _isolabel_ em `optim.donated_PackComponent`.

Se _folder_ não existir, é criado. _fix_permissions_ é utilizado para ajustar as permissões.
 
Após gerar as páginas, movê-las para o addressforall.org/teste2.

## Licenças

Executar o target `make insert_license` utiliza os dados de [digital-guard/licenses](http://git.digital-guard.org/licenses) para gerar no respectivo _make_conf.yaml_ o seguinte, por exemplo:
```
license_evidences:
    definition: [ODbL-1.0, odbl, http://www.opendefinition.org/licenses/odc-odbl]
```
onde `definition:` equivale a `[name, family, url]` conforme discutido em https://github.com/digital-guard/preserv/issues/32

Manualmente, inserir `file` e `uri_evidency`, conforme discutido em https://github.com/digital-guard/preserv/issues/19:

```
    file: f0cbf591bda09880dc27cdbfcf4ee45189eb1e2c3742800c066f0b5576d81744.zip
    uri_evidency: http://web.archive.org/web/20211012105347/https://www.openstreetmap.org/copyright
```

onde `file` indica o _sha256_ do arquivo compactado contendo as evidencias e `uri_evidency` indica o _sha256.eml_ ou _archive.org/url_ como discutido aqui https://github.com/digital-guard/preserv/issues/32#issuecomment-998347112.

Resultando em:
```
license_evidences:
    definition: [ODbL-1.0, odbl, http://www.opendefinition.org/licenses/odc-odbl]
    file: f0cbf591bda09880dc27cdbfcf4ee45189eb1e2c3742800c066f0b5576d81744.zip
    uri_evidency: http://web.archive.org/web/20211012105347/https://www.openstreetmap.org/copyright
```

Exemplo utilizado em https://github.com/digital-guard/preserv-CO/blob/main/data/_pk0004.01/make_conf.yaml
