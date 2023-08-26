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


## Caso Colombia:

Baseado em:
* versão 2 do pacote https://github.com/digital-guard/preserv-CO/tree/main/data/_pk0004.01#2022-07-12
* https://es.wikipedia.org/wiki/%C3%81reas_no_municipalizadas_de_Colombia
* https://es.wikipedia.org/wiki/Municipios_de_Colombia
* https://es.wikipedia.org/wiki/Anexo:Municipios_de_Amazonas_(Colombia)

Criação de tabela com os dados dos _admin_level_ apropriados, após determinar quais eram os polígonos de interesse. Notar que admin_level=7 se referem a areas não municipalizadas e que estão sendo tratadas como municipios:

```
DROP TABLE co_geom;
CREATE TABLE co_geom AS
SELECT osm_id*-1 AS osm_id, tags, way AS geom
FROM jplanet_osm_polygon
WHERE (tags->>'admin_level'='6'
    AND (tags->>'is_in:state' IS NOT NULL OR tags->>'divipola' IS NOT NULL)
    OR osm_id*-1 IN (4840466,13436740,11888630,10688131,3947350,2460349,2721167,11891528,4047593,11323562,10688524,10688523,10688130,9175595,11889093,11889894,10687625,7296967,1387968,10688528,10688525,10688529,10688531,10688527,10688530,11378726)
    OR ( tags->>'admin_level'='4' AND tags->>'ISO3166-2' IS NOT NULL)
    )
    OR
    (
    tags->>'admin_level'='7' AND ( tags->>'divipola' is not null AND (tags->>'entidad_te' is not null OR tags->>'is_in:state' ='Guainía' ))
    )
;
```

Criação de tabela sobre jurisdições (admin_level=6 e admin_level=7):
```
DROP TABLE jco;
CREATE TABLE jco AS
    SELECT  a.osm_id,
            170 AS jurisd_base_id,
            (a.tags->>'divipola')::int AS jurisd_local_id,
            b.osm_id AS parent_id,
            (a.tags->>'admin_level')::int AS admin_level,
            a.tags->>'name' AS name,
            split_part(b.tags->>'ISO3166-2','-',2) AS parent_abbrev,
            (replace(a.tags->>'wikidata','Q',''))::bigint AS wikidata_id,
            lib.name2lex(lower(a.tags->>'name'),true,true,true) AS lexlabel,
            b.tags->>'ISO3166-2' || '-' || lexname_to_unix(lib.name2lex(lower(a.tags->>'name'),true,true,true)) AS isolabel_ext,
            3 AS isolevel
    FROM
    (
        SELECT *
        FROM co_geom
        WHERE tags->>'admin_level'='6' OR tags->>'admin_level'='7'
    ) a
    LEFT JOIN
    (
        SELECT *
        FROM co_geom eg
        WHERE tags->>'admin_level'='4'
    ) b
    ON ST_Contains(b.geom,a.geom)
;
```

Atualizações realizadas em registros com problemas:

```
UPDATE jco 
SET parent_id=1322825 , parent_abbrev='VAC' , isolabel_ext= 'CO-VAC-Buenaventura'
WHERE osm_id = 1311768;

UPDATE jco 
SET name='Bogotá Distrito Capital', lexlabel='bogota.distrito.capital', parent_id=120027 , parent_abbrev='CO' , isolabel_ext= 'CO-DC-Bogota'
WHERE osm_id = 1387968;

UPDATE jco 
SET parent_id=1305533 , parent_abbrev='CUN', isolabel_ext='CO-CUN-Narino'
WHERE osm_id = 1353177;

UPDATE jco 
SET name='Bahía Solano', lexlabel='bahia.solano', parent_id=1322131 , parent_abbrev='CHO' , isolabel_ext= 'CO-CHO-BahiaSolano'
WHERE osm_id = 1343136;

UPDATE jco 
SET name='La Estrella', lexlabel='estrella', isolabel_ext= 'CO-ANT-Estrella'
WHERE osm_id = 1307284;

UPDATE jco 
SET name='Santa Bárbara', lexlabel='santa.barbara', isolabel_ext= 'CO-NAR-SantaBarbara'
WHERE osm_id = 1311765;

UPDATE jco 
SET name='Armero', lexlabel='armero', isolabel_ext= 'CO-TOL-Armero'
WHERE osm_id = 1342109;

UPDATE jco 
SET name='Subachoque'
WHERE osm_id = 11889093;

UPDATE jco set wikidata_id=677687 WHERE osm_id=5794061 ;
UPDATE jco SET jurisd_local_id='52435' WHERE osm_id = 11322770;
UPDATE jco SET jurisd_local_id='85230' WHERE osm_id = 11313104;

UPDATE jco SET name='Nueva Granada', lexlabel='nueva.granada', isolabel_ext='CO-MAG-NuevaGranada' WHERE osm_id= 1423472;
UPDATE jco SET name='Ariguaní', lexlabel='ariguani', isolabel_ext='CO-MAG-Ariguani' WHERE osm_id= 1423456;
UPDATE jco SET name='Colón', lexlabel='colon', isolabel_ext='CO-NAR-Colon' WHERE osm_id= 1309989;
UPDATE jco SET name='Albán', lexlabel='alban', isolabel_ext='CO-NAR-Alban' WHERE osm_id= 1309983;
UPDATE jco SET name='Arboleda', lexlabel='arboleda', isolabel_ext='CO-NAR-Arboleda' WHERE osm_id= 1309987;
UPDATE jco SET name='Bajo Baudó', lexlabel='bajo.baudo', isolabel_ext='CO-CHO-BajoBaudo' WHERE osm_id= 1343028;
UPDATE jco SET name='San Miguel', lexlabel='san.miguel', isolabel_ext='CO-PUT-SanMiguel' WHERE osm_id= 1311675;
UPDATE jco SET name='Valle del Guamuez', lexlabel='valle.guamuez', isolabel_ext='CO-PUT-ValleGuamuez' WHERE osm_id= 1311673;
UPDATE jco SET name='Roberto Payán', lexlabel='roberto.payan', isolabel_ext='CO-NAR-RobertoPayan' WHERE osm_id= 1311746;
UPDATE jco SET name='Olaya Herrera', lexlabel='olaya.herrera', isolabel_ext='CO-NAR-OlayaHerrera' WHERE osm_id= 1311681;
UPDATE jco SET name='Francisco Pizarro', lexlabel='francisco.pizarro', isolabel_ext='CO-NAR-FranciscoPizarro' WHERE osm_id= 8209432;
UPDATE jco SET name='Alto Baudó', lexlabel='alto.baudo', isolabel_ext='CO-CHO-AltoBaudo' WHERE osm_id= 1343040;
UPDATE jco SET name='Carmen del Darién', lexlabel='carmen.darien', isolabel_ext='CO-CHO-CarmenDarien' WHERE osm_id= 1343139;
UPDATE jco SET name='Medio Atrato', lexlabel='medio.atrato', isolabel_ext='CO-CHO-MedioAtrato' WHERE osm_id= 1348640;
UPDATE jco SET name='Bojayá', lexlabel='bojaya', isolabel_ext='CO-CHO-Bojaya' WHERE osm_id= 1343266;
UPDATE jco SET name='Zona Bananera', lexlabel='zona.bananera', isolabel_ext='CO-MAG-ZonaBananera' WHERE osm_id= 1351875;
UPDATE jco SET name='Zapayán', lexlabel='zapayan', isolabel_ext='CO-MAG-Zapayan' WHERE osm_id= 1423494;

```

Criação de tabela para geometrias (para admin_level=6, admin_level=4 e admin_level=7):
```
DROP TABLE jco_geom;
CREATE TABLE jco_geom AS
    SELECT  a.osm_id, isolabel_ext, b.geom
    FROM
    (
        SELECT *
        FROM jco
        WHERE admin_level=6 OR admin_level=7
    ) a
    LEFT JOIN
    (
        SELECT *
        FROM co_geom eg
    ) b
    ON a.osm_id = b.osm_id

    UNION ALL

    SELECT osm_id, tags->>'ISO3166-2' AS isolabel_ext, geom
    FROM co_geom eg
    WHERE tags->>'admin_level'='4'
;

```

Adição de divipola em registros que não tinham, baseado em https://www.datos.gov.co/Mapas-Nacionales/DIVIPOLA-C-digos-municipios/gdxc-w37w:

```
update jco set jurisd_local_id=05154 where osm_id=3947350 ;
update jco set jurisd_local_id=13490 where osm_id=2463270 ;
update jco set jurisd_local_id=13673 where osm_id=4062807 ;
update jco set jurisd_local_id=13838 where osm_id=2460383 ;
update jco set jurisd_local_id=15759 where osm_id=4840466 ;
update jco set jurisd_local_id=18001 where osm_id=4079004 ;
update jco set jurisd_local_id=19809 where osm_id=4046719 ;
update jco set jurisd_local_id=20013 where osm_id=11890103 ;
update jco set jurisd_local_id=20045 where osm_id=2721167 ;
update jco set jurisd_local_id=20238 where osm_id=4060664 ;
update jco set jurisd_local_id=20310 where osm_id=4060699 ;
update jco set jurisd_local_id=20400 where osm_id=11891528 ;
update jco set jurisd_local_id=27495 where osm_id=4061117 ;
update jco set jurisd_local_id=25126 where osm_id=11889894 ;
update jco set jurisd_local_id=25377 where osm_id=8347238 ;
update jco set jurisd_local_id=25175 where osm_id=10687625 ;
update jco set jurisd_local_id=25214 where osm_id=7296967 ;
update jco set jurisd_local_id=25269 where osm_id=10688524 ;
update jco set jurisd_local_id=25297 where osm_id=10688525 ;
update jco set jurisd_local_id=25322 where osm_id=10688528 ;
update jco set jurisd_local_id=25407 where osm_id=10688530 ;
update jco set jurisd_local_id=25426 where osm_id=10688531 ;
update jco set jurisd_local_id=25486 where osm_id=11909823 ;
update jco set jurisd_local_id=25513 where osm_id=11888630 ;
update jco set jurisd_local_id=25518 where osm_id=1305052 ;
update jco set jurisd_local_id=25260 where osm_id=9175595 ;
update jco set jurisd_local_id=25718 where osm_id=10688523 ;
update jco set jurisd_local_id=25758 where osm_id=10688529 ;
update jco set jurisd_local_id=25769 where osm_id=11889093 ;
update jco set jurisd_local_id=25772 where osm_id=11909704 ;
update jco set jurisd_local_id=25777 where osm_id=10688131 ;
update jco set jurisd_local_id=25843 where osm_id=10688527 ;
update jco set jurisd_local_id=25402 where osm_id=10688130 ;
update jco set jurisd_local_id=25871 where osm_id=13436740 ;
update jco set jurisd_local_id=94886 where osm_id=11378726 ;
update jco set jurisd_local_id=41206 where osm_id=4047593 ;
update jco set jurisd_local_id=50370 where osm_id=7229667 ;
update jco set jurisd_local_id=52001 where osm_id=11323562 ;
update jco set jurisd_local_id=54128 where osm_id=11893921 ;
update jco set jurisd_local_id=54385 where osm_id=11893926 ;
update jco set jurisd_local_id=86571 where osm_id=4060568 ;
update jco set jurisd_local_id=86885 where osm_id=4060575 ;
update jco set jurisd_local_id=63594 where osm_id=4047009 ;
update jco set jurisd_local_id=66088 where osm_id=4079108 ;
update jco set jurisd_local_id=66383 where osm_id=4079109 ;
update jco set jurisd_local_id=66001 where osm_id=1343043 ;
update jco set jurisd_local_id=70221 where osm_id=2460349 ;
update jco set jurisd_local_id=73067 where osm_id=4047308 ;
update jco set jurisd_local_id=73148 where osm_id=4047171 ;
update jco set jurisd_local_id=73622 where osm_id=4047301 ;
update jco set jurisd_local_id=73770 where osm_id=4047422 ;
update jco set jurisd_local_id=76377 where osm_id=5794061 ;
update jco set jurisd_local_id=76233 where osm_id=4046886 ;
update jco set jurisd_local_id=76364 where osm_id=4046923 ;
update jco set jurisd_local_id=76736 where osm_id=4046960 ;
```


Dump para dl03t_main:
```
pg_dump -t jco      postgres://postgres@localhost/ingest99 | psql postgres://postgres@localhost/dl03t_main
pg_dump -t jco_geom postgres://postgres@localhost/ingest99 | psql postgres://postgres@localhost/dl03t_main
```

Correção de divipolas:

```
UPDATE optim.jurisdiction SET jurisd_local_id='18753' WHERE osm_id = 1342095;
UPDATE optim.jurisdiction SET jurisd_local_id='18150' WHERE osm_id = 1342117;
UPDATE optim.jurisdiction SET jurisd_local_id='18756', parent_abbrev='CAQ' WHERE osm_id = 1342101;
UPDATE optim.jurisdiction SET jurisd_local_id='18029' WHERE osm_id = 1342121;
UPDATE optim.jurisdiction SET jurisd_local_id='18860' WHERE osm_id = 1342102;
UPDATE optim.jurisdiction SET jurisd_local_id='18785' WHERE osm_id = 1342124;
UPDATE optim.jurisdiction SET jurisd_local_id='18094' WHERE osm_id = 1342131;
UPDATE optim.jurisdiction SET jurisd_local_id='66687' WHERE osm_id = 1343030;
```


Certificando que isolabel_ext, name e lexlabel correspondem:
```
UPDATE optim.jurisdiction_geom j
SET geom = p.geom, isolabel_ext=p.isolabel_ext
FROM jco_geom p
WHERE j.osm_id = p.osm_id
;

UPDATE optim.jurisdiction j
SET isolabel_ext=p.isolabel_ext, name=p.name, lexlabel=p.lexlabel
FROM jco p
WHERE j.osm_id = p.osm_id and j.jurisd_base_id=170
;

```




Insert em optim.jurisdiction e optim.jurisdiction_geom:
```
INSERT INTO optim.jurisdiction(osm_id,jurisd_base_id,jurisd_local_id,parent_id,admin_level,name,parent_abbrev,wikidata_id,lexlabel,isolabel_ext,isolevel)
SELECT osm_id,jurisd_base_id,jurisd_local_id,parent_id,admin_level::smallint AS admin_level,name,parent_abbrev,wikidata_id::bigint AS wikidata_id,lexlabel,isolabel_ext,isolevel
FROM jco
WHERE osm_id not in (SELECT osm_id from optim.jurisdiction)
AND osm_id <> 1554330 -- area em litigio
AND jurisd_local_id is not null
AND osm_id <> 11374887 --verificar relação duplicada
;


INSERT INTO optim.jurisdiction_geom(osm_id,isolabel_ext,geom)
SELECT osm_id, isolabel_ext, geom
FROM jco_geom
WHERE osm_id not in (SELECT osm_id from optim.jurisdiction_geom)
AND osm_id <> 1554330
;

```




Drop em tabelas:

```
DROP TABLE jco;
DROP TABLE jco_geom;
```
### Problemas no OpenStreetMap

### Nas relações

Areas em litigio:
* https://www.openstreetmap.org/relation/1554330

Cidades que aparentemente não possuem relação no OpenStreetMap:
* San Pablo de Borbur: https://www.wikidata.org/wiki/Q1575910
* Muzo: https://www.wikidata.org/wiki/Q1431785
* Maripí: https://www.wikidata.org/wiki/Q1574705

Cidades com o tipo de relação errado e que foi corrigido no changeset https://www.openstreetmap.org/changeset/123585270. Estarão na próxima versão da geofabrik.
* Abrego: https://www.openstreetmap.org/relation/1423499
* Popayán: https://www.openstreetmap.org/relation/1706524

Cidade com duas relações no OpenStreetMap:
* Cumaral:
  * https://www.openstreetmap.org/relation/11371698
  * https://www.openstreetmap.org/relation/11374887

### Sem divipola

```
          name           |  osm_id  
-------------------------+----------
 González                |  4060699
 Ataco                   |  4047308
 Pasto                   | 11323562
 Villagarzón             |  4060575
 Cacahual                | 11378726
 Colombia                |  4047593
 Uribe                   |  7229667
 Puerto Guzmán           |  4060568
 Florencia               |  4079004
 Sevilla                 |  4046960
 Roncesvalles            |  4047301
 Timbiquí                |  4046719
 Jamundí                 |  4046923
 Dagua                   |  4046886
 La Cumbre               |  5794061
 Nuquí                   |  4061117
 La Celia                |  4079109
 Cajicá                  | 11889894
 Cota                    |  7296967
 Quimbaya                |  4047009
 Pereira                 |  1343043
 Facatativá              | 10688524
 Sasaima                 | 10688523
 La Vega                 | 10688130
 El Rosal                |  9175595
 Subachoque.             | 11889093
 Chía                    | 10687625
 Carmen de Apicala       |  4047171
 Suarez                  |  4047422
 La Calera               |  8347238
 Sopó                    | 10688529
 Suesca                  | 11909704
 Ubaté                   | 10688527
 Guasca                  | 10688528
 Gachetá                 | 10688525
 Nemocón                 | 11909823
 Machetá                 | 10688531
 Lenguazaque             | 10688530
 Sogamoso                |  4840466
 Paime                   |  1305052
 Villagómez              | 13436740
 Pacho                   | 11888630
 Supatá                  | 10688131
 Belén de Umbría         |  4079108
 Cáchira                 | 11893921
 La Esperanza            | 11893926
 Caucasia                |  3947350
 El Copey                |  4060664
 Turbaná                 |  2460383
 Santa Catalina          |  4062807
 Norosí                  |  2463270
 Coveñas                 |  2460349
 La Jagua de Ibirico     | 11891528
 Becerril                |  2721167
 Agustín Codazzi         | 11890103
 Bogotá Distrito Capital |  1387968
(56 rows)
```

## Caso México:

Rascunho do necessário para incluir geometrias mexicanas a partir de https://github.com/digital-guard/preserv-MX/tree/main/data/_pk0001.01

```sql
DROP TABLE mx_geom CASCADE;
CREATE TABLE mx_geom AS
    SELECT osm_id*-1 AS osm_id, tags, way AS geom
    FROM jplanet_osm_polygon
    WHERE tags->>'admin_level' IN ('6','4','2') OR osm_id*-1 IN (1376330)
;

DROP TABLE mx_jurisd CASCADE;
CREATE TABLE mx_jurisd AS
SELECT osm_id, jurisd_base_id, 0::int AS jurisd_local_id,parent_id,admin_level,name,parent_abbrev,abbrev,wikidata_id,lexlabel,isolabel_ext,name_en,isolevel
FROM
(
    SELECT *
    FROM
    (
        SELECT  a.osm_id,
                484 AS jurisd_base_id,
                114686::bigint AS parent_id,
                (a.tags->>'admin_level')::smallint AS admin_level,
                a.tags->>'name' AS name,
                'MX' AS parent_abbrev,
                a.tags->>'ref' AS abbrev,
                (replace(a.tags->>'wikidata','Q',''))::bigint AS wikidata_id,
                lib.name2lex(lower(a.tags->>'name'),true,true,true) AS lexlabel,
                --a.tags->>'ref' ,, 'MX-' ,, lexname_to_unix(lib.name2lex(lower(a.tags->>'name'),true,true,true)) AS isolabel_ext,
                a.tags->>'ISO3166-2'  AS isolabel_ext,
                a.tags->>'name:en' AS name_en,
                2 AS isolevel
        FROM
        (
            SELECT *
            FROM mx_geom
            WHERE tags->>'admin_level'='4' AND tags->>'ISO3166-2' IS NOT NULL
        ) a
    ) b
    UNION (SELECT 1376330,484,114686,4,'Ciudad de México','MX','CMX',1489,'ciudad.mexico','MX-CMX','Mexico City',2)
) c
;

-- https://www.inegi.org.mx/rnm/index.php/catalog/654/variable/F6/V366?name=CVE_ENT
UPDATE mx_jurisd SET jurisd_local_id = 1 WHERE osm_id = 2610002;
UPDATE mx_jurisd SET jurisd_local_id = 2 WHERE osm_id = 2589601;
UPDATE mx_jurisd SET jurisd_local_id = 3 WHERE osm_id = 2589611;
UPDATE mx_jurisd SET jurisd_local_id = 4 WHERE osm_id = 2568834;
UPDATE mx_jurisd SET jurisd_local_id = 5 WHERE osm_id = 1661524;
UPDATE mx_jurisd SET jurisd_local_id = 6 WHERE osm_id = 2340912;
UPDATE mx_jurisd SET jurisd_local_id = 7 WHERE osm_id = 2556679;
UPDATE mx_jurisd SET jurisd_local_id = 8 WHERE osm_id = 1673425;
UPDATE mx_jurisd SET jurisd_local_id = 9 WHERE osm_id = 1376330;
UPDATE mx_jurisd SET jurisd_local_id = 10 WHERE osm_id = 2399740;
UPDATE mx_jurisd SET jurisd_local_id = 11 WHERE osm_id = 2340909;
UPDATE mx_jurisd SET jurisd_local_id = 12 WHERE osm_id = 2439316;
UPDATE mx_jurisd SET jurisd_local_id = 13 WHERE osm_id = 1376490;
UPDATE mx_jurisd SET jurisd_local_id = 14 WHERE osm_id = 2340910;
UPDATE mx_jurisd SET jurisd_local_id = 15 WHERE osm_id = 1376489;
UPDATE mx_jurisd SET jurisd_local_id = 16 WHERE osm_id = 2340636;
UPDATE mx_jurisd SET jurisd_local_id = 17 WHERE osm_id = 1376332;
UPDATE mx_jurisd SET jurisd_local_id = 18 WHERE osm_id = 7695827;
UPDATE mx_jurisd SET jurisd_local_id = 19 WHERE osm_id = 1661523;
UPDATE mx_jurisd SET jurisd_local_id = 20 WHERE osm_id = 2529822;
UPDATE mx_jurisd SET jurisd_local_id = 21 WHERE osm_id = 1376491;
UPDATE mx_jurisd SET jurisd_local_id = 22 WHERE osm_id = 2340903;
UPDATE mx_jurisd SET jurisd_local_id = 23 WHERE osm_id = 2614434;
UPDATE mx_jurisd SET jurisd_local_id = 24 WHERE osm_id = 4086617;
UPDATE mx_jurisd SET jurisd_local_id = 25 WHERE osm_id = 2455086;
UPDATE mx_jurisd SET jurisd_local_id = 26 WHERE osm_id = 1673426;
UPDATE mx_jurisd SET jurisd_local_id = 27 WHERE osm_id = 2556680;
UPDATE mx_jurisd SET jurisd_local_id = 28 WHERE osm_id = 2415518;
UPDATE mx_jurisd SET jurisd_local_id = 29 WHERE osm_id = 1375274;
UPDATE mx_jurisd SET jurisd_local_id = 30 WHERE osm_id = 2415761;
UPDATE mx_jurisd SET jurisd_local_id = 31 WHERE osm_id = 2614435;
UPDATE mx_jurisd SET jurisd_local_id = 32 WHERE osm_id = 2399704;

CREATE or replace VIEW jmx_geom AS
    SELECT  a.osm_id, a.tags->>'ISO3166-2'  AS isolabel_ext, a.geom
    FROM mx_geom a
    WHERE a.osm_id IN (SELECT osm_id FROM mx_jurisd)
;

DROP TABLE mx_jurisd6 cascade;
CREATE TABLE mx_jurisd6 AS
    SELECT  a.osm_id,
            484 AS jurisd_base_id,
            (a.tags->>'INEGI:MUNID')::int AS jurisd_local_id,
            b.osm_id AS parent_id,
            (a.tags->>'admin_level')::smallint AS admin_level,
            -- https://www.wikidata.org/wiki/Q3888633
            -- https://www.wikidata.org/wiki/Q10812443

            -- https://www.wikidata.org/wiki/Q4407305
            -- https://www.wikidata.org/wiki/Q3891704
            (
                CASE
                    WHEN a.osm_id IN (5999810) THEN 'San Juan Mixtepec -Distrito 26-'
                    WHEN a.osm_id IN (5999924) THEN 'San Pedro Mixtepec -Distrito 26-'
                    WHEN a.osm_id IN (5999576) THEN 'Tezoatlán de Segura y Luna'
                    ELSE a.tags->>'name'
                END) AS name,
            b.tags->>'ref' AS parent_abbrev,
            NULL AS abbrev,
            (replace(a.tags->>'wikidata','Q',''))::bigint AS wikidata_id,
            lib.name2lex(lower((

                CASE
                    WHEN a.osm_id IN (5999810) THEN 'San Juan Mixtepec -Distrito 26-'
                    WHEN a.osm_id IN (5999924) THEN 'San Pedro Mixtepec -Distrito 26-'
                    WHEN a.osm_id IN (5999576) THEN 'Tezoatlán de Segura y Luna'
                    ELSE a.tags->>'name'
                END

            )),true,true,true) AS lexlabel,
            b.tags->>'ISO3166-2' || '-' || lexname_to_unix(lib.name2lex(lower((

                CASE
                    WHEN a.osm_id IN (5999810) THEN 'San Juan Mixtepec -Distrito 26-'
                    WHEN a.osm_id IN (5999924) THEN 'San Pedro Mixtepec -Distrito 26-'
                    WHEN a.osm_id IN (5999576) THEN 'Tezoatlán de Segura y Luna'
                    ELSE a.tags->>'name'
                END

            )),true,true,true)) AS isolabel_ext,
            a.tags->>'name:en' AS name_en,
            3 AS isolevel
    FROM
    (
        SELECT *
        FROM mx_geom
        WHERE tags->>'admin_level'='6' AND (tags->>'INEGI:MUNID' IS NOT NULL OR osm_id IN(13565922,13836805))
              AND osm_id NOT IN (5605835,5605571,5606041,5605721,5606591,5605904,5605589,5606683,5605714,5605960,5606523,5605709,5605905,5606640,5606536,5606042)
    ) a
    LEFT JOIN
    (
        SELECT *
        FROM mx_geom eg
        WHERE osm_id IN (SELECT osm_id FROM mx_jurisd)
    ) b
    ON ST_Contains(b.geom,a.geom)
;

CREATE or replace VIEW jmx_geom6 AS
    SELECT  a.osm_id, a.tags->>'ISO3166-2'  AS isolabel_ext, a.geom
    FROM mx_geom a
    WHERE a.osm_id IN (SELECT osm_id FROM mx_jurisd6)
;

DROP TABLE wikidata;
CREATE TABLE wikidata (
  jurisd bigint,
  jurisd_id int,
  osm_id bigint,
  jurisdLabel text,
  parent_id bigint
);
COPY wikidata(jurisd,jurisd_id,osm_id,jurisdLabel,parent_id) FROM '/home/claiton/query.csv' DELIMITER ',' CSV HEADER;

-- PREFIX schema: <http://schema.org/>
--
-- SELECT ?jurisd ?jurisd_id ?osm_id ?jurisdLabel ?parent_id
-- WHERE
-- {
--     {?jurisd wdt:P31 wd:Q1952852.} # mexico
--     OPTIONAL { ?jurisd wdt:P402 ?osm_id. }
--     OPTIONAL { ?jurisd wdt:P3801 ?jurisd_id. } #ibgegeocodico
--     OPTIONAL { ?jurisd wdt:P131 ?parent_id. } #ibgegeocodico
--     SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],es". }
--
--     #FILTER NOT EXISTS {?jurisd p:P1082/pq:P585 ?date2 . FILTER(?date2 > ?date)}
-- }
-- ORDER BY ?jurisd_id

UPDATE mx_jurisd6 j
SET parent_id = g.posm_id, parent_abbrev = g.pabbrev, isolabel_ext = g.pisolabel_ext || '-' || lexname_to_unix(lib.name2lex(lower(j.name),true,true,true))
FROM
(
    SELECT w.*, j.osm_id AS posm_id, j.abbrev AS pabbrev, j.isolabel_ext AS pisolabel_ext
    FROM wikidata w
    LEFT JOIN mx_jurisd j
    ON w.parent_id = j.wikidata_id
) g
WHERE g.osm_id = j.osm_id AND j.parent_id is null
;

-- atualiza wikidata_id usando https://wiki.openstreetmap.org/wiki/Key:INEGI:MUNID
UPDATE mx_jurisd6 j
SET wikidata_id = w.jurisd
FROM wikidata w
WHERE w.osm_id = j.osm_id AND j.wikidata_id is null
;

UPDATE mx_jurisd6 j
SET wikidata_id = w.jurisd
FROM wikidata w
WHERE w.osm_id = j.osm_id AND j.wikidata_id is null
;

-- atualiza wikidata_id usando https://wiki.openstreetmap.org/wiki/Key:INEGI:MUNID
UPDATE mx_jurisd6 j
SET wikidata_id = w.jurisd
FROM wikidata w
WHERE j.jurisd_local_id = w.jurisd_id AND j.wikidata_id is null
;

UPDATE mx_jurisd6 j
SET parent_id = g.osm_id, parent_abbrev = g.abbrev, isolabel_ext = g.isolabel_ext || '-' || lexname_to_unix(lib.name2lex(lower(j.name),true,true,true))
FROM
(
    SELECT j.osm_id, g.abbrev, g.isolabel_ext
    FROM mx_jurisd6 j
    LEFT JOIN mx_jurisd g
    ON g.jurisd_local_id = (substring(to_char(j.jurisd_local_id, '00000'),1,3))::int
    WHERE j.parent_id is null
) g
WHERE g.osm_id = j.osm_id AND j.parent_id is null
;


DROP TABLE mx_jurisdall;
CREATE TABLE mx_jurisdall AS
SELECT * FROM mx_jurisd
UNION
SELECT * FROM mx_jurisd6
;
 -- 13836805 |            484 |                 |   1376332 |           6 | Hueyapan   | MOR           |        |    46436626 | hueyapan   | MX-MOR-Hueyapan   |         |        3
 -- 13565922 |            484 |                 |   2568834 |           6 | Seybaplaya | CAM           |        |    61959987 | seybaplaya | MX-CAM-Seybaplaya |         |        3
UPDATE mx_jurisdall SET jurisd_local_id = 17036 WHERE osm_id = 13836805;
UPDATE mx_jurisdall SET jurisd_local_id =  04012 WHERE osm_id = 13565922;

UPDATE mx_jurisdall SET wikidata_id = 2784782::bigint WHERE osm_id = 5606548;
UPDATE mx_jurisdall SET wikidata_id = 2597467::bigint WHERE osm_id = 5570056;
UPDATE mx_jurisdall SET wikidata_id = 3667765::bigint WHERE osm_id = 5999533;

--   osm_id  | jurisd_base_id | jurisd_local_id | parent_id | admin_level |      name      | parent_abbrev | abbrev | wikidata_id |    lexlabel    |     isolabel_ext     | name_en | isolevel
-- ----------+----------------+-----------------+-----------+-------------+----------------+---------------+--------+-------------+----------------+----------------------+---------+----------
--  13006906 |            484 |           23005 |   2614434 |           6 | Puerto Morelos | ROO           |        |    21451666 | puerto.morelos | MX-ROO-PuertoMorelos |         |        3
--   5961443 |            484 |           23005 |   2614434 |           6 | Benito Juárez  | ROO           |        |     2279198 | benito.juarez  | MX-ROO-BenitoJuarez  |         |        3

UPDATE mx_jurisdall SET jurisd_local_id = 23011 WHERE osm_id = 13006906;


DROP TABLE mx_jurisdgeom;
CREATE TABLE mx_jurisdgeom AS
SELECT j.osm_id, j.isolabel_ext, geom
FROM mx_jurisdall j
LEFT JOIN mx_geom g
ON j.osm_id = g.osm_id
WHERE j.osm_id NOT IN (1376330)

UNION

SELECT 114686::bigint, 'MX', geom
FROM mx_geom
WHERE osm_id = 114686

UNION

SELECT 1376330::bigint, 'MX-CMX',
ST_MakePolygon(ST_Boundary((
    SELECT ST_UNION(geom)
    FROM mx_geom
    WHERE osm_id IN (5605835,5605571,5606041,5605721,5606591,5605904,5605589,5606683,5605714,5605960,5606523,5605709,5605905,5606640,5606536,5606042)
))) AS geom
;

pg_dump -t mx_jurisdall  postgres://postgres@localhost/ingest42 | psql postgres://postgres@localhost/dl05s_main
pg_dump -t mx_jurisdgeom postgres://postgres@localhost/ingest42 | psql postgres://postgres@localhost/dl05s_main


INSERT INTO optim.jurisdiction(osm_id,jurisd_base_id,jurisd_local_id,parent_id,admin_level,name,parent_abbrev,abbrev,wikidata_id,lexlabel,isolabel_ext,name_en,isolevel)
SELECT osm_id,jurisd_base_id,jurisd_local_id,parent_id,admin_level,name,parent_abbrev,abbrev,wikidata_id,lexlabel,isolabel_ext,name_en,isolevel FROM mx_jurisdall;

INSERT INTO optim.jurisdiction_geom(osm_id,isolabel_ext,geom)
SELECT osm_id, isolabel_ext, geom FROM mx_jurisdgeom;

DROP TABLE mx_jurisdall;
DROP TABLE mx_jurisdgeom;
```

