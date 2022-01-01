
## Montando as estruturas FDW de clonagem 

build_fdwtable:
   
echo "DROP FOREIGN TABLE IF EXISTS ingest.fdw_foreign_jurisdiction_geom;
CREATE FOREIGN TABLE ingest.fdw_foreign_jurisdiction_geom (

psql postgres://postgres@localhost -c "\d jurabbrev" | awk '!/^(\-| +Col| +Table|$)/ {print $1,$3 ",";}'


Transferindo as cópias das jurisdições (para nao sobrepor)
```sh

pg_dump -t lixo_jur -t lixo_jurgeom  postgres://postgres@localhost/dl03t_main  | psql postgres://postgres@localhost/dl99t_main
```

O certo é usar FDW em comando de simples clone. O script de clonagem precisa dar na base origem e então ser instalado na base destino.

```mk
build_fdwtable: # fdwOrigBase=name fdwOrigSchema=name fdwOrigName=name fdwnName=name
        @echo "DROP FOREIGN TABLE IF EXISTS $(fdwName);"
        @echo "CREATE FOREIGN TABLE $(fdwName) ("
        @psql postgres://postgres@localhost/$(fdwOrigBase) -c "\d $(fdwOrigname)" | awk '!/^(\\\-| +Col| +Table|\\$)/ {print \\$1,\\$3 ",";}'
        @echo ") SERVER foreign_server"
        @echo "  OPTIONS (schema_name '$(fdwOrigSchema)', table_name '$(fdwOrigName)')
        @echo
```