## Base de dados e domínios:

- <strike>`dl03t_main`:    https://old.osm.codes</strike>

- `dl06t_main` (teste):    https://test.afa.codes

- `dl05s_main` (produção): https://afa.codes

## Passos recriação datalake

```sh

# 01. Configurar variáveis
DATALAKE_DBNAME='dl06t_main'
DATALAKE_DB_PG_VERSION=14
DATALAKE_DOCKER='pgrestDL06'

DATALAKE_PROD='dl05s_main'

DB_URL="postgres://postgres@localhost/${DATALAKE_DBNAME}"
DB_PROD_URL="postgres://postgres@localhost/${DATALAKE_PROD}"
DUMP_FOLDER="${HOME}/dump_production"

TB_JURISD='optim.jurisdiction'
TB_GEOM='optim.jurisdiction_geom'
TB_GEOM_PRESERVED='optim.jurisdiction_geom_preservd'
TB_EEZ='optim.jurisdiction_eez'
TB_BUFFER='optim.jurisdiction_geom_buffer'
TB_PACK='optim.donated_packcomponent '
TB_PACK_NOT='optim.donated_packcomponent_not_approved'
TB_PACK_CLOUD='optim.donated_packcomponent_cloudcontrol'
TB_CDATA_PRE='optim.consolidated_data_pre'
TB_CDATA='optim.consolidated_data'
TB_ABBREV='optim.jurisdiction_abbrev_option'
TB_ABBREV_REF='optim.jurisdiction_abbrev_ref'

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
    osmc/AFAcodes-softwareGen
    osmc/swagger
)

# Base directory for repositories
base_dir="/var/gits"

# 02. Atualizar repositórios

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

# 03. Parar docker
cd /var/gits/_a4a/WS/src/
sudo docker-compose stop ${DATALAKE_DOCKER}

# 04. DUMP da produção
mkdir ${DUMP_FOLDER}
pg_dump --disable-triggers \
        --column-inserts --data-only -t ${TB_JURISD}     ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_JURISD}
pg_dump --column-inserts --data-only -t ${TB_GEOM}       ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_GEOM}
pg_dump --column-inserts --data-only -t ${TB_GEOM_PRESERVED}       ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_GEOM_PRESERVED}
pg_dump --column-inserts --data-only -t ${TB_EEZ}        ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_EEZ}
pg_dump --column-inserts --data-only -t ${TB_BUFFER}     ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_BUFFER}
pg_dump --column-inserts --data-only -t ${TB_PACK}       ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_PACK}
pg_dump --column-inserts --data-only -t ${TB_PACK_NOT}   ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_PACK_NOT}
pg_dump --column-inserts --data-only -t ${TB_PACK_CLOUD} ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_PACK_CLOUD}
pg_dump --column-inserts --data-only -t ${TB_CDATA_PRE}  ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_CDATA_PRE}
pg_dump --column-inserts --data-only -t ${TB_CDATA}      ${DB_PROD_URL} > ${DUMP_FOLDER}/${TB_CDATA}

# 03. DROP/CREATE
cd /var/gits/_dg/preserv/src
make ini_datalake pg_datalake=${DATALAKE_DBNAME} # Ignorar o erro: null value in column "id" of relation "donor" violates not-null constraint

# 04. Carregar DUMP
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_JURISD} # (FUTURO: carregar de stable)
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_GEOM}   # (FUTURO: carregar de stable)
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_GEOM_PRESERVED}   # (FUTURO: carregar de stable)
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_EEZ}    # (FUTURO: carregar de stable)
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_BUFFER}

psql ${DB_URL} < /var/gits/_dg/preserv/src/optim-download-ini.sql # donor e donatePack, corrigindo erro reportado no item 03.

psql ${DB_URL} < ${DUMP_FOLDER}/${TB_PACK}       # donated_packcomponent
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_PACK_NOT}   # donated_packcomponent
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_PACK_CLOUD} # arquivos filtrados
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_CDATA_PRE}  # consolidated_data
psql ${DB_URL} < ${DUMP_FOLDER}/${TB_CDATA}      # consolidated_data

# 05. Carregar abreviações
concatenar_csvs_sem_cabecalho() {
  local -n arquivos=$1  # Referência ao array passado como argumento
  local destino=$2      # Caminho do arquivo temporário de saída

  for i in "${!arquivos[@]}"; do
    if [[ -f "${arquivos[$i]}" ]]; then
      if [[ $i -eq 0 ]]; then
        cat "${arquivos[$i]}" > "$destino"
      else
        tail -n +2 "${arquivos[$i]}" >> "$destino"
      fi
    else
      echo "Aviso: Arquivo não encontrado: ${arquivos[$i]}" >&2
    fi
  done
}

CSV_FILES=(
  /var/gits/_osmc/BR/data/synonym.csv
  /var/gits/_osmc/CM/data-CC0/synonym.csv
  /var/gits/_osmc/CO_new/data/synonym.csv
  /var/gits/_osmc/SV/data/synonym.csv
  /var/gits/_osmc/EC_new/data/synonym.csv
  /var/gits/_osmc/UY_new/data/synonym.csv
)
TMP_CSV="/tmp/all_synonyms.csv"
concatenar_csvs_sem_cabecalho CSV_FILES "$TMP_CSV"
psql ${DB_URL} -c "TRUNCATE TABLE ${TB_ABBREV_REF} CASCADE;"
psql ${DB_URL} -c "COPY ${TB_ABBREV_REF} FROM '/var/gits/_osmc/BR/data/synonym_ref.csv' WITH DELIMITER ',' CSV HEADER;"
psql ${DB_URL} -c "COPY ${TB_ABBREV}     FROM '$TMP_CSV'                                WITH DELIMITER ',' CSV HEADER;"
rm -f "$TMP_CSV"

# 06. Web service

## 06.1 GERAR software dos países no PK21, conforme https://git.osm.codes/AFAcodes-softwareGen/blob/main/tpl-c/README.md
pushd /var/gits/_osmc/AFAcodes-softwareGen/
git pull

sudo rm -rf /tmp/gridConf* ~/BR
sudo make br-c outPath='/tmp/gridConfC'
sudo mv /tmp/gridConfC/BR ~/

sudo rm -rf /tmp/gridConf* ~/CM
sudo make cm-c outPath='/tmp/gridConfC'
sudo mv /tmp/gridConfC/CM ~/

sudo rm -rf /tmp/gridConf* ~/CO
sudo make co-c outPath='/tmp/gridConfC'
sudo mv /tmp/gridConfC/CO ~/

sudo rm -rf /tmp/gridConf* ~/SV
sudo make sv-c outPath='/tmp/gridConfC'
sudo mv /tmp/gridConfC/SV ~/

## 06.2 INSTALAR software dos países:

run_make() {
  local dir=$1
  pushd "$dir" || exit

  if [[ "$dir" == "BR" ]]; then
    make clean_sql PG_DB="$PG_DB" PG_VERSION="$PG_VERSION"
  fi

  make build     PG_DB="$DATALAKE_DBNAME" PG_VERSION="$DATALAKE_DB_PG_VERSION"
  make install   PG_DB="$DATALAKE_DBNAME" PG_VERSION="$DATALAKE_DB_PG_VERSION"
  make clean     PG_DB="$DATALAKE_DBNAME" PG_VERSION="$DATALAKE_DB_PG_VERSION"
  make load_sql  PG_DB="$DATALAKE_DBNAME" PG_VERSION="$DATALAKE_DB_PG_VERSION"
  make test      PG_DB="$DATALAKE_DBNAME" PG_VERSION="$DATALAKE_DB_PG_VERSION"

  popd || exit
}

for country in BR CM CO SV; do
  run_make "$country"
done

## 06.3 Dependências
psql ${DB_URL} < /var/gits/_osmc/NaturalCodes/src-sql/step01def-lib_NatCod.sql
psql ${DB_URL} < /var/gits/_osmc/WS/src/lib-geoUriExt.sql
psql ${DB_URL} < /var/gits/_osmc/WS/src/step01ggeohash-lib.sql

## 06.4 Carregar apis:
psql ${DB_URL} < /var/gits/_osmc/WS/src/step01geoUriExt-api.sql
psql ${DB_URL} < /var/gits/_osmc/WS/src/step01ggeohash-api.sql

# 07 Coberturas:
## 07.1 Coberturas:
CSV_FILES=(
  /var/gits/_osmc/BR/data/citycover.csv
  /var/gits/_osmc/CM/data-restricted/citycover.csv
  /var/gits/_osmc/CO_new/data/citycover.csv
  /var/gits/_osmc/SV/data/citycover.csv
)
TMP_CSV="/tmp/all_cover.csv"
concatenar_csvs_sem_cabecalho CSV_FILES "$TMP_CSV"
cat <<EOF >> "$TMP_CSV"
BR,1,,14a 14b 14e 14f 148 149 14c 14d 142 143 146 147 141 144 145 140T 140P 140N,,,
CM,1,,1fb 1fc 1fd 1fe 1f8 1f9 1fa 1f4 1f5 1f6 1f7 1f1 1f2 1f3 1f0,,,
CO,1,,2C8 2Ca 2C1 2C3 2C9 2Cb 2C4 2C6 2Cc 2Ce 2C5 2C7 2Cd 2C0 2C2 2Cf,,,
SV,1,,390 392 398 39a 397 391 393 399 39b 395 394 396 39c,,,
EOF
psql ${DB_URL} -c"TRUNCATE TABLE osmc.citycover_raw; COPY osmc.citycover_raw FROM '$TMP_CSV' WITH DELIMITER ',' CSV HEADER;"
rm -f "$TMP_CSV"

## 07.2 Poeiras:
CSV_FILES=(
  /var/gits/_osmc/BR_new/data/citycover_dust.csv
  /var/gits/_osmc/CM/data-restricted/citycover_dust.csv
)
TMP_CSV="/tmp/all_dust.csv"
concatenar_csvs_sem_cabecalho CSV_FILES "$TMP_CSV"
psql ${DB_URL} -c"TRUNCATE TABLE osmc.citycover_dust_raw; COPY osmc.citycover_dust_raw FROM '$TMP_CSV' WITH DELIMITER ',' CSV HEADER;"
rm -f "$TMP_CSV"

# 08 Refresh em materialized views:
psql ${DB_URL} -c"REFRESH MATERIALIZED VIEW optim.mvwjurisdiction_geomeez;"
psql ${DB_URL} -c"REFRESH MATERIALIZED VIEW mvwjurisdiction_synonym;"
psql ${DB_URL} -c"REFRESH MATERIALIZED VIEW osmc.mvjurisdiction_bbox_border;"
psql ${DB_URL} -c"REFRESH MATERIALIZED VIEW osmc.mvwcoverage;"
psql ${DB_URL} -c"REFRESH MATERIALIZED VIEW osmc.mvwjurisdiction_geom_buffer_clipped;"
psql ${DB_URL} -c"REFRESH MATERIALIZED VIEW osmc.mvwjurisdiction_coverage;"
psql ${DB_URL} -c"REFRESH MATERIALIZED VIEW osmc.mvwjurisdiction_geojson_from_isolabel;"

# 08. Rodar testes
# VERIFICAR psql ${DB_URL} < /var/gits/_osmc/GGeohash/src/step90assert-p1.sql
psql ${DB_URL} < /var/gits/_osmc/WS/src/assert.sql

# 09. Subir docker
cd /var/gits/_a4a/WS/src/
sudo docker-compose  up -d  ${DATALAKE_DOCKER}

# 10. QUANDO NECESSÁRIO:
# 10.1 Atualizar site afa.codes
rm -rf /var/www/osm.codes
cp -rf /var/gits/_osmc/gridMap-draftPages /var/www/osm.codes

cd /var/gits/_dg/preserv/src/
sudo bash fixaPermissoes.sh /var/www/osm.codes

# 10.2 Atualizar nginx
sudo mv /var/gits/_osmc/WS/src/config.nginx /etc/nginx/sites-available/osm.codes
sudo chown root:root /etc/nginx/sites-available/osm.codes
sudo nginx -t
sudo nginx -s reload

# 10.3 Atualizar PostgREST
pushd /var/gits/_a4a/WS/src
sudo docker-compose pull
sudo docker-compose up -d --force-recreate

DATALAKE_DOCKER='pgrestDL06'
sudo docker-compose stop ${DATALAKE_DOCKER}
sudo docker-compose  up -d  ${DATALAKE_DOCKER}

DATALAKE_DOCKER='pgrestDL05'
sudo docker-compose stop ${DATALAKE_DOCKER}
sudo docker-compose  up -d  ${DATALAKE_DOCKER}

# 10.4 Atualizar Swagger
rm -rf /var/www/swagger
cp -rf /var/gits/_osmc/swagger /var/www/swagger
cd /var/gits/_dg/preserv/src/
sudo bash fixaPermissoes.sh /var/www/swagger
```