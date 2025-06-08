## Base de dados e domínios:

- <strike>`dl03t_main`: https://old.osm.codes</strike>

- `dl06t_main` (teste):    https://test.afa.codes

- `dl05s_main` (produção): https://afa.codes


## Passos recriação datalake

```sh
# 00. Atualizar repositórios

# Define project mappings
declare -A projects=(
    ["dg"]="digital-guard"
    ["a4a"]="AddressForAll"
    ["osmc"]="osm-codes"
)

# List of repositories to update
repositories=(
    a4a/WS
    a4a/pg_pubLib-v1
    dg/licenses
    dg/preserv
    dg/preserv-AR
    dg/preserv-BO
    dg/preserv-BR
    dg/preserv-CL
    dg/preserv-CM
    dg/preserv-CO
    dg/preserv-EC
    dg/preserv-PE
    dg/preserv-PY
    dg/preserv-SR
    dg/preserv-UY
    dg/preserv-VE
    dg/preserv-MX
    osmc/BR
    osmc/CO_new
    osmc/CM
    osmc/EC_new
    osmc/GGeohash
    osmc/SV
    osmc/UY_new
    osmc/WS
    osmc/gridMap-draftPages
    osmc/NaturalCodes
)

# Base directory for repositories
base_dir="/var/gits"

# Loop through each repository
for repo in "${repositories[@]}"; do
    prefix=${repo%%/*}
    project=${projects[$prefix]}
    
    if [ -z "$project" ]; then
        echo "Unknown project prefix: $prefix. Skipping $repo."
        continue
    fi

    repo_dir="${base_dir}/_${repo}"
    echo "Processing ${repo_dir} for project ${project}"

    if [ -d "$repo_dir" ]; then
        # Update existing repository
        pushd "$repo_dir" > /dev/null
        git remote set-url origin git@github.com:${project}/${repo##*/}.git
        git pull
        popd > /dev/null
    else
        # Clone new repository
        mkdir -p "$repo_dir"
        git clone git@github.com:${project}/${repo##*/}.git "$repo_dir"
    fi
done


# 01. Parar docker
DATALAKE_DBNAME='dl06t_main'
DATALAKE_DOCKER='pgrestDL06'
DB_URL="postgres://postgres@localhost/${DATALAKE_DBNAME}"

TB_JURISD='optim.jurisdiction'
TB_GEOM='optim.jurisdiction_geom'
TB_EEZ='optim.jurisdiction_eez'
TB_PACK='optim.donated_packcomponent '
TB_PACK_NOT='optim.donated_packcomponent_not_approved'
TB_PACK_CLOUD='optim.donated_packcomponent_cloudcontrol'
TB_CDATA='optim.consolidated_data_pre'
TB_CDATA='optim.consolidated_data'
TB_BUFFER='optim.jurisdiction_geom_buffer'
TB_ABBREV=''
TB_ABBREV_REF=''

DUMP_FOLDER="${HOME}/dump_production"
DB_PROD_URL="postgres://postgres@localhost/dl05s_main"

cd /var/gits/_a4a/WS/src/
sudo docker-compose stop ${DATALAKE_DOCKER}

# 02. DUMP de dados em produção
mkdir ${DUMP_FOLDER}
pg_dump --disable-triggers --column-inserts --data-only -t ${TB_JURISD}    ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_JURISD}
pg_dump --column-inserts --data-only -t ${TB_GEOM}                  ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_GEOM}
pg_dump --column-inserts --data-only -t ${TB_EEZ}                   ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_EEZ}
pg_dump --column-inserts --data-only -t           ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_BUFFER}
pg_dump --column-inserts --data-only -t optim.donated_packcomponent              ${DB_PROD_URL} > ${DUMP_FOLDER}/pg_dump_donated_packcomponent.sql
pg_dump --column-inserts --data-only -t optim.donated_packcomponent_not_approved ${DB_PROD_URL} > ${DUMP_FOLDER}/pg_dump_donated_packcomponent_not_approved.sql
pg_dump --column-inserts --data-only -t optim.donated_packcomponent_cloudcontrol ${DB_PROD_URL} > ${DUMP_FOLDER}/pg_dump_donated_packcomponent_cloudcontrol.sql
pg_dump --column-inserts --data-only -t optim.consolidated_data_pre              ${DB_PROD_URL} > ${DUMP_FOLDER}/pg_dump_consolidated_data_pre.sql
pg_dump --column-inserts --data-only -t optim.consolidated_data                  ${DB_PROD_URL} > ${DUMP_FOLDER}/pg_dump_consolidated_data.sql


# 03. DROP/CREATE do datalake
cd /var/gits/_dg/preserv/src
make ini_datalake pg_datalake=${DATALAKE_DBNAME}
# Ignorar o erro:
# psql postgres://postgres@localhost/dl06t_main < /var/gits/_dg/preserv/src/optim-download-ini.sql
# ERROR:  null value in column "id" of relation "donor" violates not-null constraint

# 04. Carregar DUMP
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_JURISD} # jurisdiction (FUTURO: carregar de stable)
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_GEOM}  # (FUTURO: carregar de stable)
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_EEZ}   # (FUTURO: carregar de stable)
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_BUFFER}

## 04.3. donor e donatePack, corrigindo erro reportado no item 03.
psql ${DB_URL} < /var/gits/_dg/preserv/src/optim-download-ini.sql

psql ${DB_URL} < ${DUMP_FOLDER}/pg_dump_donated_packcomponent.sql # donated_packcomponent
psql ${DB_URL} < ${DUMP_FOLDER}/pg_dump_donated_packcomponent_not_approved.sql # donated_packcomponent
psql ${DB_URL} < ${DUMP_FOLDER}/pg_dump_donated_packcomponent_cloudcontrol.sql # arquivos filtrados
psql ${DB_URL} < ${DUMP_FOLDER}/pg_dump_consolidated_data_pre.sql # consolidated_data
psql ${DB_URL} < ${DUMP_FOLDER}/pg_dump_consolidated_data.sql # consolidated_data

# 07. Carregar abreviações
CSV_FILES=(
  /var/gits/_osmc/BR/data/synonym.csv
  /var/gits/_osmc/CM/data-CC0/synonym.csv
  /var/gits/_osmc/CO_new/data/synonym.csv
  /var/gits/_osmc/EC_new/data/synonym.csv
  /var/gits/_osmc/UY_new/data/synonym.csv
  /var/gits/_osmc/SV/data/synonym.csv
)

TMP_CSV="/tmp/all_synonyms.csv"
rm -f "$TMP_CSV"

# Concatena todos os CSVs removendo o cabeçalho (mantém apenas o primeiro)
for i in "${!CSV_FILES[@]}"; do
  if [[ -f "${CSV_FILES[$i]}" ]]; then
    if [[ $i -eq 0 ]]; then
      cat "${CSV_FILES[$i]}" >> "$TMP_CSV"
    else
      tail -n +2 "${CSV_FILES[$i]}" >> "$TMP_CSV"
    fi
  else
    echo "Aviso: Arquivo não encontrado: ${CSV_FILES[$i]}" >&2
  fi
done

psql ${DB_URL} -c "COPY optim.jurisdiction_abbrev_option FROM '$TMP_CSV' WITH DELIMITER ',' CSV HEADER;"

# Arquivo especial (ref) continua separado
# psql ${DB_URL} -c "COPY optim.jurisdiction_abbrev_ref    FROM '/var/gits/_osmc/BR/data/synonym_ref.csv' WITH (FORMAT csv, HEADER, DELIMITER ',');"
psql ${DB_URL} -c "COPY optim.jurisdiction_abbrev_ref    FROM '/var/gits/_osmc/BR/data/synonym_ref.csv' WITH DELIMITER ',' CSV HEADER;"

# 04. Carregar ggeohash
cd /var/gits/_osmc/GGeohash/src
make all pg_datalake=${DATALAKE_DBNAME}

# 12. Coberturas nacionais (FUTURO: ler do conf.yaml):
psql ${DB_URL} -c"SELECT osmc.upsert_coverage('BR',1::smallint,'{00,01,02,03,04,05,06,07,08,09,0a,0b,0c,0d,0e,0f,10,11}'::text[],'{}'::text[]);"
psql ${DB_URL} -c"SELECT osmc.upsert_coverage('CM',1::smallint,'{b,c,d,e,8,9,a,4,5,6,7,1,2,3,0}'::text[],'{}'::text[]);"
# psql ${DB_URL} -c"SELECT osmc.upsert_coverage('UY',1::smallint,'{00,01,02,03,04,05,06,07,08,09,0a,0b,0c,0d,0e,0f,10,11,12}'::text[],'{}'::text[]);"
psql ${DB_URL} -c"SELECT osmc.upsert_coverage('CO',1::smallint,'{8,a,1,3,9,b,4,6,c,e,5,7,d,0,2,f}'::text[],'{}'::text[]);"
# psql ${DB_URL} -c"SELECT osmc.upsert_coverage('EC',1::smallint,'{00,01,02,03,04,05,06,07,08,09,0a,0b,0c,0d,0e,0f,10,11,12,13,14,15}'::text[],'{}'::text[]);"
psql ${DB_URL} -c"SELECT osmc.upsert_coverage('SV',1::smallint,'{0,2,8,a,f,1,3,9,b,e,4,6,c}'::text[],'{}'::text[]);"

# 13. Coberturas municipais:

## 13.1 FDW
## FDW BR
psql ${DB_URL} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/BR/data/citycover.csv',        'tmp_orig.br_citycover',',');"
psql ${DB_URL} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/BR/data/citycover_dust.csv',   'tmp_orig.br_citycover_dust',',');"
psql ${DB_URL} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/BR/data/citycover_dustDEL.csv','tmp_orig.br_citycover_dustdel',',');"

## FDW CM
psql ${DB_URL} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/CM/data-restricted/citycover.csv',        'tmp_orig.cm_citycover',',');"
psql ${DB_URL} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/CM/data-restricted/citycover_dust.csv',   'tmp_orig.cm_citycover_dust',',');"
psql ${DB_URL} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/CM/data-restricted/citycover_dustDEL.csv','tmp_orig.cm_citycover_dustdel',',');"

## FDW CO
psql ${DB_URL} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/CO_new/data/coverage.csv','tmp_orig.coverageco',',');"
psql ${DB_URL} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/UY_new/data/coverage.csv','tmp_orig.coverageuy',',');"
psql ${DB_URL} -c"SELECT optim.fdw_generate_direct_csv('/var/gits/_osmc/SV/data/coverage.csv','tmp_orig.coveragesv',',');"

## 13.2 Carregamento das coberturas
psql ${DB_URL} -c"SELECT osmc.upsert_coverage(isolabel_ext,status::smallint,string_to_array(cover,' ',',')::text[],string_to_array(overlay,' ',',')::text[]) FROM tmp_orig.br_citycover;"
psql ${DB_URL} -c"SELECT osmc.upsert_coverage(isolabel_ext,status::smallint,string_to_array(cover,' ',',')::text[],string_to_array(overlay,' ',',')::text[]) FROM tmp_orig.cm_citycover;"

psql ${DB_URL} -c"SELECT osmc.upsert_coverage(isolabel_ext,status::smallint,string_to_array(cover,' ',',')::text[],string_to_array(overlay,' ',',')::text[]) FROM tmp_orig.coverageco;"
psql ${DB_URL} -c"SELECT osmc.upsert_coverage(isolabel_ext,status::smallint,string_to_array(cover,' ',',')::text[],string_to_array(overlay,' ',',')::text[]) FROM tmp_orig.coverageuy;"
psql ${DB_URL} -c"SELECT osmc.upsert_coverage(isolabel_ext,status::smallint,string_to_array(cover,' ',',')::text[],string_to_array(overlay,' ',',')::text[]) FROM tmp_orig.coveragesv;"

## 13.3 Ajustes de poeiras

psql ${DB_URL} < /var/gits/_osmc/GGeohash/src/dustUpdate.sql

## 13.4 

psql ${DB_URL} -c"
--TRUNCATE osmc.jurisdiction_geom_buffer_clipped;
INSERT INTO osmc.jurisdiction_geom_buffer_clipped
SELECT r.isolabel_ext, ST_Intersection(s.geom,r.geom)
FROM optim.jurisdiction_geom_buffer r
LEFT JOIN
(
  SELECT isolabel_ext, ST_Union(ggeohash.draw_cell_bybox(bbox,true,ST_SRID(geom))) AS geom
  FROM osmc.coverage
  GROUP BY isolabel_ext
) s
ON r.isolabel_ext  = s.isolabel_ext
;"

# 14. Carregar api
## osm-codes/WS
#psql ${DB_URL} < /var/gits/_osmc/WS/src/lib-geoUriExt.sql
psql ${DB_URL} < /var/gits/_osmc/WS/src/step01geoUriExt-api.sql

## Recriar view materializada, após carregar tabelas de jurisdições e abreviações
psql ${DB_URL} < /var/gits/_dg/preserv/src/optim-step4-api.sql

## osm-codes/WS
psql ${DB_URL} < /var/gits/_osmc/WS/src/step01ggeohash-api.sql

# 15. Rodar testes
psql ${DB_URL} < /var/gits/_osmc/GGeohash/src/step90assert-p1.sql
psql ${DB_URL} < /var/gits/_osmc/WS/src/assert.sql
psql ${DB_URL} < /var/gits/_osmc/CO_new/src/assert/gridLib.sql

# 16. Subir docker
cd /var/gits/_a4a/WS/src/
sudo docker-compose  up -d  ${DATALAKE_DOCKER}

### Quando necessário:
# 17. Atualizar site afa.codes
rm -rf /var/www/osm.codes
cp -rf /var/gits/_osmc/gridMap-draftPages /var/www/osm.codes

cd /var/gits/_dg/preserv/src/
sudo bash fixaPermissoes.sh /var/www/osm.codes

#18. Atualizar nginx
```