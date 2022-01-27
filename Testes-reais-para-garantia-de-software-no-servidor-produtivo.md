A seguir [testes de regressão](https://pt.stackoverflow.com/a/13795/4186).

- Devido à hardcoding, qualquer base `ingest` [depende](https://github.com/digital-guard/preserv/blob/main/src/ingest-step1-ini.sql#L21) da `dl03t_main`.
- Vamos usar apenas a base **ingest1**, e não adulterar mais nada no servidor.
- é possível trocar *ingest1* por outra com os devidos cuidados e parametrizações.

## Preparo do ambiente e da base

```sh
pushd /var/gits/_a4a/pg_pubLib-v1
git pull

pushd /var/gits/_dg/preserv
git pull

cd src
make fix_permissions # vai solicitar sudor

make # vai listar as opções

make ini_datalake pg_datalake=ingest1?????
```

## Preparo de base ingest
```sh
pushd /var/gits/_a4a/pg_pubLib-v1
git pull

pushd /var/gits/_dg/preserv
git pull

make fix_permissions # vai solicitar sudor

make # vai listar as opções

make ini_ingest pg_db=ingest42
```


## Preparo do processo de ingestão
```sh

pushd /var/gits/_dg/preserv-BR/src
git pull

make # vai listar as opções
make all

pushd /var/gits/_dg/preserv-BR/src/data/

ls  # vamos seguir a ordem alfabética

```

## Exemplo do pk42.01
Verificando a situação no filesystem:
```sh

pushd /var/gits/_dg/preserv-BR/data/
ls AC/RioBranco/_pk0042.01/
grep "^42" donor.csv
grep ",42,1" donatedPack.csv
pushd  AC/RioBranco/_pk0042.01/
more sha256sum.txt
grep file  make_conf.yaml
# ... até aqui foi só conferir se batem IDs, hashes e títulos

more make_conf
# detectamos problemas por ser antigo: falta licença, faltam file sizes, etc.

make me # para a ingest indicada em commomFirst.yaml ou make me pg_db=ingestXX para uma ingest diferente. Idem para qualquer target em preserv-BR
# .. responder senhas ENTERs etc.
make all_layers
make all_joins # se existir a necessidade.
```

## Publicação

Ver pacotes principais em [preserv/issues/48](https://github.com/digital-guard/preserv/issues/48).

Executar o target [publicating_geojsons](https://github.com/digital-guard/preserv/blob/main/src/makefile#L145):

Por exemplo,
```
make publicating_geojsons pg_db=ingestXX id=2 isolabel='BR-MG-BeloHorizonte' nmfolder=BH nmview=teste2022gBH pretty_opt=3
```
gera os arquivos publicáveis no diretório `/tmp/pg_io/BH` a partir da view `teste2022gBH` criada com os dados obtidos do `id=2` de `ingest.donated_PackComponent` na base `pg_db=ingestXX`. A opção `pretty_opt=3` gera um mosaico sem espaços e quebra de linha, ver função [jsonb_pretty_lines](https://github.com/AddressForAll/pg_pubLib-v1/blob/main/src/pubLib03-json.sql#L166).

Após, mover para os arquivos para local apropriado. No exemplo, foram gerados arquivos do layer geoaddress de Belo Horizonte. Depois de movidos a estrutura de diretórios resultante foi:

```
├── preservCutGeo-BR2021
│   ├── data
│   │   ├── MG
│   │   │   └── BeloHorizonte
│   │   │       ├── _pk0008.01
│   │   │       │   ├── geoaddress
│   │   │       │   │   ├── geohahes.geojson
│   │   │       │   │   ├── pts_7h2.geojson
│   │   │       │   │   ├── pts_7h2w.geojson
│   │   │       │   │   ├── pts_7h2z27.geojson
│   │   │       │   │   ├── pts_7h2z2.geojson
│   │   │       │   │   └── pts_7h2z30.geojson
│   │   │       │   └── README.md
│   │   │       └── README.md
│   │   └── README.md
```

Para visualizar informações de dados ingeridos: `SELECT * FROM ingest.vw07info_packcomponent;`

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