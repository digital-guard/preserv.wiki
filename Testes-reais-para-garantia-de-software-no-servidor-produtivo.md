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

## Publicação

Ver pacotes principais em [preserv/issues/48](https://github.com/digital-guard/preserv/issues/48).

Executar `make publicating_geojsons_<nome_do_layer>`

Por exemplo: `make publicating_geojsons_via` gera os arquivos publicáveis no diretório `/var/gits/_dg/preservCutGeo-BR2021/data/AC/RioBranco/_pk0042.01/via/` a partir de view criada com os dados obtidos do processo de ingestão do `layer via` na base `ingest1`. A opção `pretty_opt=3` gera um mosaico sem espaços e quebra de linha, ver função [jsonb_pretty_lines](https://github.com/AddressForAll/pg_pubLib-v1/blob/main/src/pubLib03-json.sql#L166).


Bytes passaram a ser utilizados para balanceamento.
Isso tornou os 3 valores atuais em [hcode_parameters.csv](https://github.com/digital-guard/preserv/blob/main/data/hcode_parameters.csv)
```
id_profile_params,hcode_distribution_parameters,hcode_signature_parameters,comments
1,p_heuristic:3;p_threshold:750;p_threshold_sum:8000,p_percentile:0.75;p_heuristic:1,'default'
2,p_heuristic:3;p_threshold:650;p_threshold_sum:10000,p_percentile:0.75;p_heuristic:1,'BR/_pk0004.01'
3,p_heuristic:3;p_threshold:650;p_threshold_sum:13500,p_percentile:0.75;p_heuristic:1,'BR/_pk0022.01'
```
obsoletos (id_profile_params=1 é considerado o valor default, caso id_profile_params não seja informado no layer), assim é necessário encontrar novo valor default. Para buscar parâmetros para distribuição, após a ingestão do _layer_ utilizar algo como:
```
UPDATE ingest.donated_packcomponent
SET lineage = jsonb_set(lineage, '{hcode_distribution_parameters}', '{"p_heuristic": 3, "p_threshold": 650, "p_threshold_sum": 13500}', TRUE)
WHERE packvers_id = 7600000701101;
```

`packvers_id` pode ser obtido de `SELECT * FROM ingest.donated_packcomponent;`

Após o `update` executar novamente o target de publicação. Se os novos parâmetros não produziram uma distribuição sem '*', tentar outros parâmetros e executar o target novamente.

Depois de encontrar os parâmetros, registrá-los em [hcode_parameters.csv](https://github.com/digital-guard/preserv/blob/main/data/hcode_parameters.csv) e informar no layer, como no exemplo:

```
  parcel:
        subtype: full
        method: shp2sql
        file: 1
        sql_select: ['gid', 'nomelog AS via_name', 'endereco_n AS house_number']
        orig_filename: rb_20201116/lotes
        id_profile_params: 3
```
Após registrar os novos parâmetros em [hcode_parameters.csv](https://github.com/digital-guard/preserv/blob/main/data/hcode_parameters.csv) deve-se atualizar o banco de dados com:

```
pushd /var/gits/_dg/preserv/src
make load_hcode_parameters
popd
```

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


## Atualizar tabelas de optim (atualmente em `dl03t_main`):
Se donatedPack.csv ou donor.csv (em qualquer jurisdição) forem alterados, é necessário atualizar as tabelas do schema optim. Para isso, utilizar:
```
pushd /var/gits/_dg/preserv/src
make load_optim_csv pg_datalake=dl03t_main
```
Notar que se as restrições das tabelas não forem respeitadas o carregamento ou atualização dos dados não acontece. Retornando erro.
