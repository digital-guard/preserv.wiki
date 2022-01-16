Os testes podem ser realizados no servidor ou na sua maquina local.

## Preparo
```sh
pushd /var/gits/_a4a/pg_pubLib-v1
git pull
popd

cd /var/gits/_dg/preserv/src
git pull # bug permissão?
make fix_permissions # vai solicitar sudor

psql postgres://postgres@localhost -c "\l" | grep 99
psql postgres://postgres@localhost -c "DROP DATABASE IF EXISTS dl99t_main"
psql postgres://postgres@localhost -c "DROP DATABASE IF EXISTS ingest99"
# PERIGO!
# psql postgres://postgres@localhost -c "drop database dl03t_main" 

make # vai listar as opções
make ini_all pg_db=dl03t_main
# vai usar dl02s_main para FDW
make idnew_test pg_db=dl03t_main
make codec_type_prepare
make load_license_tables

cd /var/gits/_dg/preserv-BR/src
git pull # importante!
sed -i 's/ingest1/ingest99/g' /var/gits/_dg/preserv-BR/src/maketemplates/commomFirst.yaml # Editar pg_db para ingest99 em [commomFirst.yaml](https://github.com/digital-guard/preserv-BR/blob/main/src/maketemplates/commomFirst.yaml)
make # vai listar as opções
make all 
cd ../data/
ls  # vamos seguir a ordem alfabética
```

## Exemplo do pk42.01
Verificando a situação no filesystem:
```sh
cd /var/gits/_dg/preserv-BR/data/
ls AC/RioBranco/_pk0042.01/
grep "^42" donor.csv
grep ",42,1" donatedPack.csv
cd  AC/RioBranco/_pk0042.01/
more sha256sum.txt
grep file  make_conf.yaml
# ... até aqui foi só conferir se batem IDs, hashes e títulos

more make_conf
# detectamos problemas por ser antigo: falta licença, faltam file sizes, etc.

make me
# .. responder senhas ENTERs etc.
make all_layers
make all_joins # se existir a necessidade.
```
```