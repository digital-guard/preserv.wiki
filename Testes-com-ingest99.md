Os testes podem ser realizados no servidor ou na sua maquina local.

Alguns detalhes:
- Por padrão, `make ini_all` é equivalente à `make ini_all pg_db=dl99t_main pg_dbingest=ingest99`

- Defido à hardcoding, [está definido](https://github.com/digital-guard/preserv/blob/main/src/ingest-step1-ini.sql#L21) que qualquer base `ingest[0-9]{1,}` depende da `dl03t_main`. Logo, essa base deve existir.

- Temporariamente, o `make ini_all` apenas cria `pg_db`. `pg_db` é inicializada de fato no target [idnew_test](https://github.com/digital-guard/preserv/blob/main/src/makefile#L269). Essa situação permanecerá até que a tabela jurisdiction seja obtida dos arquivos csv.

- `dl03t_main` precisa ser preparada apenas uma vez.

- Para criar outras _ingest_, basicamente, usar `make ini_all pg_dbingest=ingestXX`. Por padrão, isso acaba sendo equivalente à `make ini_all pg_db=dl99t_main pg_dbingest=ingestXX`. Necessário dar drop em `dl99t_main` antes de executar o target. `dl99t_main` é criada por padrão mas acaba não sendo utilizada. Notar que `dl99t_main` não é inicializada, se não for executado o target [idnew_test](https://github.com/digital-guard/preserv/blob/main/src/makefile#L269).

## Preparo de pg_db=dl03t_main e pg_dbingest=ingest99
```sh
pushd /var/gits/_a4a/
rm -rf pg_pubLib-v1
git clone https://github.com/AddressForAll/pg_pubLib-v1.git
popd

pushd /var/gits/_dg/
rm -rf preserv{,-BR}
git clone https://github.com/digital-guard/preserv.git
git clone https://github.com/digital-guard/preserv-BR.git

pushd preserv/src
make fix_permissions # vai solicitar sudor

psql postgres://postgres@localhost -c "\l" | grep 99
psql postgres://postgres@localhost -c "DROP DATABASE IF EXISTS dl99t_main"
psql postgres://postgres@localhost -c "DROP DATABASE IF EXISTS ingest99"

psql postgres://postgres@localhost -c "drop database dl03t_main" 


make # vai listar as opções
make ini_all pg_db=dl03t_main
# vai usar dl02s_main para FDW
make idnew_test pg_db=dl03t_main
make codec_type_prepare # (equivalente à make codec_type_prepare pg_dbingest=ingest99. Não depende de pg_db.)
make load_license_tables # (equivalente à make load_license_tables pg_dbingest=ingest99. Não depende de pg_db.)

pushd /var/gits/_dg/preserv-BR/src
git pull # importante!

###############
# NÃO EQUECER #
sed -i 's/ingest1/ingest99/g' /var/gits/_dg/preserv-BR/src/maketemplates/commomFirst.yaml
###############

make # vai listar as opções
make all 
cd ../data/
ls  # vamos seguir a ordem alfabética
```
?? só vai funcionar na ingest99 ou roda com outras??

## Preparo conforme pg_dbingest
Procedimento válido para todos  os ingests, ou seja, regex `pg_dbingest=ingest[0-9]{1,2}`. A seguir exemplo  com `ingest1`: 
```sh
psql postgres://postgres@localhost -c "DROP DATABASE IF EXISTS dl99t_main"
make ini_all pg_dbingest=ingest1
make codec_type_prepare pg_dbingest=ingest1
make load_license_tables pg_dbingest=ingest1

pushd /var/gits/_dg/preserv-BR/src
git pull # importante!

###############
# NÃO EQUECER #
sed -i 's/ingest1/ingest<NUMERO_DA_INGEST_DEFAULT>/g' /var/gits/_dg/preserv-BR/src/maketemplates/commomFirst.yaml
###############

make # vai listar as opções
make all 
pushd /var/gits/_dg/preserv-BR/src/data/
ls  # vamos seguir a ordem alfabética
```

?? só vai funcionar na INGEST_DEFAULT ou roda com outras??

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

## Publicação

??
