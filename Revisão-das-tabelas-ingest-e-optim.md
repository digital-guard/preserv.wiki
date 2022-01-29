
## Situação atual

* Definições das tabelas do *schema optim* em  https://github.com/digital-guard/preserv/blob/main/src/optim-step1-ini.sql
* Definições das tabelas do *schema ingest* em  https://github.com/digital-guard/preserv/blob/main/src/ingest-step1-ini.sql
```
dl03t_main=# \dt optim.

                  List of relations
 Schema |          Name           | Type  |  Owner   
--------+-------------------------+-------+----------
 optim  | auth_user               | table | postgres
 optim  | donated_packcomponent   | table | postgres
 optim  | donated_packfilevers    | table | postgres
 optim  | donated_packtpl         | table | postgres
 optim  | donor                   | table | postgres
 optim  | feature_type            | table | postgres
 optim  | housenumber_system_type | table | postgres
 optim  | jurisdiction            | table | postgres
 optim  | jurisdiction_geom       | table | postgres
(9 rows)

ingest1=# \dt ingest.
                      List of relations
 Schema |              Name               | Type  |  Owner   
--------+---------------------------------+-------+----------
 ingest | cadastral_asis                  | table | postgres
 ingest | codec_type                      | table | postgres
 ingest | donated_packcomponent           | table | postgres
 ingest | feature_asis                    | table | postgres
 ingest | lix_conf_yaml                   | table | postgres
 ingest | lix_jurisd_tpl                  | table | postgres
 ingest | lix_mkme_srctpl                 | table | postgres
 ingest | publicating_geojsons_p2distrib  | table | postgres
 ingest | publicating_geojsons_p3exprefix | table | postgres
 ingest | tmp_geojson_feature             | table | postgres
 ingest | via_line                        | table | postgres
(11 rows)
```

## Correções

## Modelo e situação final
