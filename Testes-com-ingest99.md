Os testes podem ser realizados no servidor ou na sua maquina local.

Alguns detalhes:

- Devido à hardcoding, qualquer base `ingest` [depende](https://github.com/digital-guard/preserv/blob/main/src/ingest-step1-ini.sql#L21) da `dl03t_main`.

## Preparo de base dl
```sh
pushd /var/gits/_a4a/pg_pubLib-v1
git pull

pushd /var/gits/_dg/preserv
git pull

make fix_permissions # vai solicitar sudor

make # vai listar as opções

make ini_datalake pg_datalake=dl42t_main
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

Executar o target [publicating_geojsons](https://github.com/digital-guard/preserv/blob/main/src/makefile#L109):

```
publicating_geojsons: #id=id isolabel=isolabel_ext nmfolder=folder nmview=name`
	`mkdir -m777 -p $(pg_io)/$(nmfolder)`
	`psql $(pg_uringest) -c "DROP VIEW IF EXISTS $(nmview); SELECT ingest.publicating_geojsons($(id),'$(isolabel)','$(pg_io)/$(nmfolder)');"`
	`psql $(pg_uringest) -c "CREATE VIEW $(nmview) AS SELECT * FROM  geohash_GeomsMosaic_jinfo( (SELECT feature_distrib from ingest.donated_packcomponent WHERE id=$(id)), '{\"density_km2\":\"val\"}'::jsonb, (SELECT geom FROM ingest.fdw_foreign_jurisdiction_geom where isolabel_ext='$(isolabel)'));"`
	`psql $(pg_uringest) -c "SELECT write_geojsonb_features('$(nmview)','$(pg_io)/$(nmfolder)/geohahes.geojson', 't1.geom', 'ghs,info->>''val'' AS val, info->>''lghs'' AS lghs, info->>''val_density_km2'' AS val_density_km2', NULL, NULL, 2, 5);"
```

Por exemplo,
```
make publicating_geojsons pg_dbingest=ingestXX id=2 isolabel='BR-MG-BeloHorizonte' nmfolder=BH nmview=teste2022gBH
```
gera os arquivos publicaveis no diretório `/tmp/pg_io/BH` a partir da view `teste2022gBH` criada com os dados obtidos do `id=2` de `ingest.donated_PackComponent` na base `pg_dbingest=ingestXX`.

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
