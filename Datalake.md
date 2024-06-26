A `dl05s_main` é base de dados em produção para todos os projetos.

## Correspondência entre base de dados e domínios:

- <strike>`dl03t_main`: https://old.osm.codes</strike>

- `dl06t_main` (testes/homologação): https://test.osm.codes

- `dl05s_main` (produção): https://osm.codes


## Passos para criar um DL

A seguir, como recriar `dl06t_main` (ou, se necessário, `dl05s_main`)


```sh

PROD_DB='dl05s_main'
TEST_DB='dl06t_main'
TEST_DOCKER='pgrestDL06'

# 00. fazer dump dos dados em produção (${PROD_DB})
mkdir ~/dl05s_dump
cd ~/dl05s_dump
pg_dump --disable-triggers --column-inserts --data-only -t optim.jurisdiction    postgres://postgres@localhost/${PROD_DB} > pg_dump_jurisdiction.sql
pg_dump --column-inserts --data-only -t optim.jurisdiction_geom                  postgres://postgres@localhost/${PROD_DB} > pg_dump_jurisdiction_geom.sql
pg_dump --column-inserts --data-only -t optim.jurisdiction_eez                   postgres://postgres@localhost/${PROD_DB} > pg_dump_jurisdiction_eez.sql
pg_dump --column-inserts --data-only -t optim.jurisdiction_abbrev_ref            postgres://postgres@localhost/${PROD_DB} > pg_dump_jurisdiction_abbrev_ref.sql
pg_dump --column-inserts --data-only -t optim.jurisdiction_abbrev_option         postgres://postgres@localhost/${PROD_DB} > pg_dump_jurisdiction_abbrev_option.sql
pg_dump --column-inserts --data-only -t optim.donated_packcomponent              postgres://postgres@localhost/${PROD_DB} > pg_dump_donated_packcomponent.sql
pg_dump --column-inserts --data-only -t optim.donated_packcomponent_not_approved postgres://postgres@localhost/${PROD_DB} > pg_dump_donated_packcomponent_not_approved.sql
pg_dump --column-inserts --data-only -t optim.donated_packcomponent_cloudcontrol postgres://postgres@localhost/${PROD_DB} > pg_dump_donated_packcomponent_cloudcontrol.sql
pg_dump --column-inserts --data-only -t osmc.coverage                            postgres://postgres@localhost/${PROD_DB} > pg_dump_coverage.sql
pg_dump --column-inserts --data-only -t optim.consolidated_data_pre              postgres://postgres@localhost/${PROD_DB} > pg_dump_consolidated_data_pre.sql
pg_dump --column-inserts --data-only -t optim.consolidated_data                  postgres://postgres@localhost/${PROD_DB} > pg_dump_consolidated_data.sql

# 01. git pull em todos os repositórios

# 02. parar o serviço
cd /var/gits/_a4a/WS/src/
sudo docker-compose stop ${TEST_DOCKER}

# 03. drop/create do datalake
cd /var/gits/_dg/preserv/src
make ini_datalake pg_datalake=${TEST_DB}

# 04. carregar ggeohash
cd /var/gits/_osmc/GGeohash/src
make all pg_datalake=${TEST_DB}

# 05. carregar dump de jurisdiction (futuro: carregar de stable)
# psql postgres://postgres@localhost/${TEST_DB} -c"ALTER TABLE optim.jurisdiction DISABLE TRIGGER ALL;"
psql postgres://postgres@localhost/${TEST_DB} < pg_dump_jurisdiction.sql
# psql postgres://postgres@localhost/${TEST_DB} -c"ALTER TABLE optim.jurisdiction ENABLE TRIGGER ALL;"

# 06. carregar tabelas de geometrias (futuro: carregar de stable)
psql postgres://postgres@localhost/${TEST_DB} < pg_dump_jurisdiction_geom.sql
psql postgres://postgres@localhost/${TEST_DB} < pg_dump_jurisdiction_eez.sql

# 07. carregar tabelas de abreviações (futuro: carregar de stable)
psql postgres://postgres@localhost/${TEST_DB} < pg_dump_jurisdiction_abbrev_ref.sql
psql postgres://postgres@localhost/${TEST_DB} < pg_dump_jurisdiction_abbrev_option.sql

# 08. carregar dados de donor e donatePack
psql postgres://postgres@localhost/${TEST_DB} -c"SELECT optim.insert_donor_pack(t) FROM unnest(ARRAY['BO','BR','CL','CO','EC','PE','PY','SR','UY','VE']) t;"
psql postgres://postgres@localhost/${TEST_DB} -c"SELECT optim.insert_codec_type();"

# 09. Carregar dados de componentes de pacotes (que já foram publicados e disponiveis para publicar)
psql postgres://postgres@localhost/${TEST_DB} < pg_dump_donated_packcomponent.sql
psql postgres://postgres@localhost/${TEST_DB} < pg_dump_donated_packcomponent_not_approved.sql

# 10. Carregar links dos arquivos filtrados
psql postgres://postgres@localhost/${TEST_DB} < pg_dump_donated_packcomponent_cloudcontrol.sql

## 11. carregar dump de dados consolidados
psql postgres://postgres@localhost/${TEST_DB} < pg_dump_consolidated_data.sql


# 12. carregar coberturas
## OPÇÂO 1: carregar dump:
### 12.1 carregar dump
psql postgres://postgres@localhost/${TEST_DB} < pg_dump_coverage.sql

## OPÇÂO 2: gerar coberturas a partir de csv:

### 12.1 Coberturas nacionais
psql postgres://postgres@localhost/${TEST_DB} -c"SELECT osmc.L0cover_upsert('BR'); SELECT osmc.L0cover_upsert('CM'); SELECT osmc.L0cover_upsert('CO'); SELECT osmc.L0cover_upsert('EC'); SELECT osmc.L0cover_upsert('UY');"

### 12.2 fdw para arquivos coverage.csv
psql postgres://postgres@localhost/${TEST_DB} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/BR_new/data/coverage.csv','tmp_orig.coveragebr',',');"
psql postgres://postgres@localhost/${TEST_DB} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/CM/data/coverage.csv','tmp_orig.coveragecm',',');"
psql postgres://postgres@localhost/${TEST_DB} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/CO_new/data/coverage.csv','tmp_orig.coverageco',',');"
psql postgres://postgres@localhost/${TEST_DB} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/UY_new/data/coverage.csv','tmp_orig.coverageuy',',');"
#psql postgres://postgres@localhost/${TEST_DB} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/EC_new/data/coverage.csv','tmp_orig.coverageec',',');"

### 12.3 gerar coberturas
psql postgres://postgres@localhost/${TEST_DB} -c"SELECT osmc.update_coverage_isolevel3_161c(isolabel_ext,status::smallint,string_to_array(cover,' ',',')::text[],string_to_array(overlay,' ',',')::text[]) FROM tmp_orig.coveragebr;"
psql postgres://postgres@localhost/${TEST_DB} -c"SELECT osmc.update_coverage_isolevel3_161c(isolabel_ext,status::smallint,string_to_array(cover,' ',',')::text[],string_to_array(overlay,' ',',')::text[]) FROM tmp_orig.coverageuy;"
psql postgres://postgres@localhost/${TEST_DB} -c"SELECT osmc.update_coverage_isolevel3(isolabel_ext,status::smallint,string_to_array(cover,' ',',')::text[],string_to_array(overlay,' ',',')::text[]) FROM tmp_orig.coverageco;"
psql postgres://postgres@localhost/${TEST_DB} -c"SELECT osmc.update_coverage_isolevel3(isolabel_ext,status::smallint,string_to_array(cover,' ',',')::text[],string_to_array(overlay,' ',',')::text[]) FROM tmp_orig.coveragecm;"

# 13. Carregar api 
## osm-codes/WS
psql postgres://postgres@localhost/${TEST_DB} < /var/gits/_osmc/WS/src/lib-geoUriExt.sql
psql postgres://postgres@localhost/${TEST_DB} < /var/gits/_osmc/WS/src/step01geoUriExt-api.sql

## Recriar view materializada, após carregar tabelas de jurisdições e abreviações
psql postgres://postgres@localhost/${TEST_DB} < /var/gits/_dg/preserv/src/optim-step4-api.sql

## osm-codes/WS
psql postgres://postgres@localhost/${TEST_DB} < /var/gits/_osmc/WS/src/step01ggeohash-api.sql

# 14. subir o serviço
cd /var/gits/_a4a/WS/src/
sudo docker-compose  up -d  ${TEST_DOCKER}

```