Passos, sucintos, para adicionar geometrias jurisdicionais quando um novo preserv for criado:

1. Dump de dl03t_main, antes de qualquer alteração;
2. Download dos dados do OpenStreetMap e criação do make_conf;
3. Criar uma base ingest especifica;
4. Processo de ingestão (make openstreetmap);
5. Avaliar os dados já disponíveis em optim.jurisdiction e optim.jurisdiction_geom;
6. Preparar os dados na ingest;
7. Dump da ingest para a dl03t_main;
8. Insert em optim.jurisdiction e optim.jurisdiction_geom;
9. Drop do dump vindo da ingest;
10. Guardar dump de optim.jurisdiction e optim.jurisdiction_geom;

## Caso Ecuador:

Dump de dl03t_main:

```
pg_dump postgres://postgres@localhost/dl03t_main > dl03t_main-$(date +%d-%m-%y).sql
```

Criação de tabela com os dados dos _admin_level_ apropriados:

```
CREATE TABLE ecuador_geom AS
    SELECT osm_id*-1 AS osm_id, tags, way AS geom
    FROM jplanet_osm_polygon
    WHERE tags->>'admin_level'='6'
        or tags->>'admin_level'='4'
    ;
```

Criação de tabela sobre jurisdições (apenas admin_level=6):
```
CREATE TABLE jecuador AS
    SELECT  a.osm_id,
            218 AS jurisd_base_id,
            row_number() OVER () AS jurisd_local_id, -- a.tags->>'county_code' AS jurisd_local_id,
            b.osm_id AS parent_id,
            a.tags->>'admin_level' AS admin_level,
            a.tags->>'name' AS name,
            b.tags->>'ISO3166-2' AS parent_abbrev,
            replace(a.tags->>'wikidata','Q','') AS wikidata_id,
            lib.name2lex(lower(a.tags->>'name'),true,true,true) AS lexlabel,
            b.tags->>'ISO3166-2' || '-' || lexname_to_unix(lib.name2lex(lower(a.tags->>'name'),true,true,true)) AS isolabel_ext
    FROM
    (
        SELECT *
        FROM ecuador_geom
        WHERE tags->>'admin_level'='6'
    ) a
    LEFT JOIN
    (
        SELECT *
        FROM ecuador_geom eg
        WHERE tags->>'admin_level'='4'
    ) b
    ON ST_Contains(b.geom,a.geom)
;
```

Criação de tabela para geometrias (para admin_level=6 e admin_level=4):
```
CREATE TABLE jecuador_geom AS
    SELECT  a.osm_id,
            b.tags->>'ISO3166-2' || '-' || lexname_to_unix(lib.name2lex(lower(a.tags->>'name'),true,true,true)) AS isolabel_ext,
            a.geom
    FROM
    (
        SELECT *
        FROM ecuador_geom
        WHERE tags->>'admin_level'='6'
    ) a
    LEFT JOIN
    (
        SELECT *
        FROM ecuador_geom eg
        WHERE tags->>'admin_level'='4'
    ) b
    ON ST_Contains(b.geom,a.geom)

    UNION ALL

    SELECT osm_id, tags->>'ISO3166-2' AS isolabel_ext, geom
    FROM ecuador_geom eg
    WHERE tags->>'admin_level'='4'
;
```
Dump para dl03t_main:
```
pg_dump -t jecuador      postgres://postgres@localhost/ingest77 | psql postgres://postgres@localhost/dl03t_main
pg_dump -t jecuador_geom postgres://postgres@localhost/ingest77 | psql postgres://postgres@localhost/dl03t_main
```
Insert em optim.jurisdiction e optim.jurisdiction_geom:
```
INSERT INTO optim.jurisdiction(osm_id,jurisd_base_id,jurisd_local_id,parent_id,admin_level,name,parent_abbrev,wikidata_id,lexlabel,isolabel_ext)
SELECT osm_id,jurisd_base_id,jurisd_local_id,parent_id,admin_level::smallint AS admin_level,name,parent_abbrev,wikidata_id::bigint AS wikidata_id,lexlabel,isolabel_ext FROM jecuador;

INSERT INTO optim.jurisdiction_geom(osm_id,isolabel_ext,geom)
SELECT osm_id, isolabel_ext, geom FROM jecuador_geom;
```

Drop em tabelas:

```
DROP TABLE jecuador;
DROP TABLE jecuador_geom;
```

Dump das tabelas em optim:

```
pg_dump -t optim.jurisdiction_geom postgres://postgres@localhost/dl03t_main > dump_jurisdiction_geom-$(date +%d-%m-%y).sql
pg_dump -t optim.jurisdiction      postgres://postgres@localhost/dl03t_main > dump_jurisdiction-$(date +%d-%m-%y).sql
```