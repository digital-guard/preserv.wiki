A `dl05s_main` é atualmente a base de dados em produção para todos os projetos.

## Correspondência entre domínios e base de dados:

- `dl03t_main`: https://old.osm.codes

- `dl06t_main` (cópia de `dl05s_main`, para testes): https://test.osm.codes

- `dl05s_main` (produção): https://osm.codes


## Criando um DL nova, carregando dump de dados da DL05s_main

A seguir, passos para recriar a `dl05s_main` ou recriar `dl06t_main`. A `dl06t_main` e uma base para fins de teste, pode ser destruída e recriada livremente.


```sh
# git pull nos repositórios

# parar o serviço
pushd /var/gits/_a4a/WS/src/
sudo docker-compose stop pgrestDL06
popd

# drop/create do db
pushd /var/gits/_dg/preserv/src
make ini_datalake pg_datalake=dl06t_main

# carregar ggeohash
pushd /var/gits/_osmc/GGeohash/src
make all pg_datalake=dl06t_main
popd

# carregar dump de jurisdiction (futuro: carregar de stable)
psql postgres://postgres@localhost/dl06t_main -c"ALTER TABLE optim.jurisdiction DISABLE TRIGGER ALL;"
psql postgres://postgres@localhost/dl06t_main < /home/claiton/dump_dl05s_main/pg_dump_jurisdiction-06-04-23.sql
psql postgres://postgres@localhost/dl06t_main -c"ALTER TABLE optim.jurisdiction ENABLE TRIGGER ALL;"

# carregar tabelas de geometrias (futuro: carregar de stable)
psql postgres://postgres@localhost/dl06t_main < /home/claiton/dump_dl05s_main/pg_dump_jurisdiction_geom-06-04-23.sql
psql postgres://postgres@localhost/dl06t_main < /home/claiton/dump_dl05s_main/pg_dump_jurisdiction_eez-06-04-23.sql

# carregar tabelas de abreviações (futuro: carregar de stable)
psql postgres://postgres@localhost/dl06t_main < /home/claiton/dump_dl05s_main/pg_dump_jurisdiction_abbrev_ref-06-04-23.sql
psql postgres://postgres@localhost/dl06t_main < /home/claiton/dump_dl05s_main/pg_dump_jurisdiction_abbrev_option-06-04-23.sql

# carregar tabela de coberturas
psql postgres://postgres@localhost/dl06t_main < /home/claiton/dump_dl05s_main/pg_dump_coverage-06-04-23.sql

# carregar dados de donor e donatePack
psql postgres://postgres@localhost/dl06t_main -c"SELECT optim.insert_donor_pack(t) FROM unnest(ARRAY['BO','BR','CL','CO','EC','PE','PY','SR','UY','VE']) t;"
psql postgres://postgres@localhost/dl06t_main -c"SELECT optim.insert_codec_type();"

# Carregar dados de componentes de pacotes (que já foram publicados e disponiveis para publicar)
psql postgres://postgres@localhost/dl06t_main < /home/claiton/dump_dl05s_main/pg_dump_donated_packcomponent-06-04-23.sql
psql postgres://postgres@localhost/dl06t_main < /home/claiton/dump_dl05s_main/pg_dump_donated_packcomponent_not_approved-06-04-23.sql

# Carregar links dos arquivos filtrados
psql postgres://postgres@localhost/dl06t_main < /home/claiton/dump_dl05s_main/pg_dump_donated_packcomponent_cloudcontrol-06-04-23.sql

# Drop/create. Para recriar view materializada, após carregar tabelas de jurisdições e abreviações
psql postgres://postgres@localhost/dl06t_main < /var/gits/_dg/preserv/src/optim-step4-api.sql

# subir o serviço
pushd /var/gits/_a4a/WS/src/
sudo docker-compose  up -d  pgrestDL06
popd
```


## Como gerar dump de tabelas relevantes de dl05s_main
```sh
pg_dump --column-inserts --data-only -t optim.jurisdiction                       postgres://postgres@localhost/dl05s_main > pg_dump_jurisdiction-$(date +%d-%m-%y).sql
pg_dump --column-inserts --data-only -t optim.jurisdiction_geom                  postgres://postgres@localhost/dl05s_main > pg_dump_jurisdiction_geom-$(date +%d-%m-%y).sql
pg_dump --column-inserts --data-only -t optim.jurisdiction_eez                   postgres://postgres@localhost/dl05s_main > pg_dump_jurisdiction_eez-$(date +%d-%m-%y).sql
pg_dump --column-inserts --data-only -t optim.jurisdiction_abbrev_ref            postgres://postgres@localhost/dl05s_main > pg_dump_jurisdiction_abbrev_ref-$(date +%d-%m-%y).sql
pg_dump --column-inserts --data-only -t optim.jurisdiction_abbrev_option         postgres://postgres@localhost/dl05s_main > pg_dump_jurisdiction_abbrev_option-$(date +%d-%m-%y).sql
pg_dump --column-inserts --data-only -t optim.donated_packcomponent              postgres://postgres@localhost/dl05s_main > pg_dump_donated_packcomponent-$(date +%d-%m-%y).sql
pg_dump --column-inserts --data-only -t optim.donated_packcomponent_not_approved postgres://postgres@localhost/dl05s_main > pg_dump_optim.donated_packcomponent_not_approved-$(date +%d-%m-%y).sql
pg_dump --column-inserts --data-only -t optim.donated_packcomponent_cloudcontrol postgres://postgres@localhost/dl05s_main > pg_dump_donated_packcomponent_cloudcontrol-$(date +%d-%m-%y).sql
pg_dump --column-inserts --data-only -t osmc.coverage                            postgres://postgres@localhost/dl05s_main > pg_dump_coverage-$(date +%d-%m-%y).sql
```