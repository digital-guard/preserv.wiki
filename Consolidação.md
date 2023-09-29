```sql
DROP TABLE abbrevconsolidado;
CREATE TABLE abbrevconsolidado AS
SELECT isolabel_ext, layer, field, abbrev, nabrrev
FROM
(Values
('BR-MG-Contagem','via',1,'ALA','Alameda'),
('BR-MG-Contagem','via',1,'Av.','Avenida'),
('BR-MG-Contagem','via',1,'Bec','Beco'),
('BR-MG-Contagem','via',1,'Est.','Estrada'),
('BR-MG-Contagem','via',1,'Pca','Praça'),
('BR-MG-Contagem','via',1,'Pca.','Praça'),
('BR-MG-Contagem','via',1,'Pça.','Praça'),
('BR-MG-Contagem','via',1,'R\ua','Rua'),
('BR-MG-Contagem','via',1,'Rod.','Rodovia'),
('BR-MG-Contagem','via',1,'Trv','Travessa'),
('BR-MG-Contagem','via',1,'Trv.','Travessa'),
('BR-MG-Contagem','via',1,'Tvr.','Travessa'),
('BR-MG-Contagem','via',6,'Sra.','Senhora'),
('BR-MG-Contagem','via',2,'BEM-TE-VI','Bem-te-vi'),
-- ('BR-MG-Contagem','via',1,'S.JOSE',''),
('BR-MG-Contagem','geoaddress',1,'Ala','Alameda'),
('BR-MG-Contagem','geoaddress',1,'Av.','Avenida'),
('BR-MG-Contagem','geoaddress',1,'Bec','Beco'),
('BR-MG-Contagem','geoaddress',1,'Est.','Estrada'),
('BR-MG-Contagem','geoaddress',1,'Pca','Praça'),
('BR-MG-Contagem','geoaddress',1,'Rod.','Rodovia'),
('BR-MG-Contagem','geoaddress',1,'Trv','Travessa'),
('BR-MG-Contagem','geoaddress',2,'1.DE','1 de'),
('BR-MG-Contagem','geoaddress',2,'1.De','1 de'),
('BR-MG-Contagem','geoaddress',2,'CAP.','Capitão'),
('BR-MG-Contagem','geoaddress',2,'CEL','Coronel'),
('BR-MG-Contagem','geoaddress',2,'CEL.','Coronel'),
('BR-MG-Contagem','geoaddress',2,'CEL.AMERICO','Coronel Americo'),
('BR-MG-Contagem','geoaddress',2,'CEL.ANTONIO','Coronel Antonio'),
('BR-MG-Contagem','geoaddress',2,'CEL.ATILA','Coronel Atila'),
('BR-MG-Contagem','geoaddress',2,'CEL.BELMIRO','Coronel Belmiro'),
('BR-MG-Contagem','geoaddress',2,'CEL.BENJAMIM','Coronel Benjamim'),
('BR-MG-Contagem','geoaddress',2,'CEL.DOUCHA','Coronel Doucha'),
('BR-MG-Contagem','geoaddress',2,'CEL.DURVAL','Coronel Durval'),
('BR-MG-Contagem','geoaddress',2,'CEL.ERASMO','Coronel Erasmo'),
('BR-MG-Contagem','geoaddress',2,'CEL.FELICIANO','Coronel Feliciano'),
('BR-MG-Contagem','geoaddress',2,'CEL.FRANCISCO','Coronel Francisco'),
('BR-MG-Contagem','geoaddress',2,'CEL.GABRIEL','Coronel Gabriel'),
('BR-MG-Contagem','geoaddress',2,'CEL.GALDINO','Coronel Galdino'),
('BR-MG-Contagem','geoaddress',2,'CEL.GODOFREDO','Coronel Godofredo'),
('BR-MG-Contagem','geoaddress',2,'CEL.JOAO','Coronel Joao'),
('BR-MG-Contagem','geoaddress',2,'CEL.JOAQUIM','Coronel Joaquim'),
('BR-MG-Contagem','geoaddress',2,'CEL.JOSE','Coronel Jose'),
('BR-MG-Contagem','geoaddress',2,'CEL.JOVE','Coronel Jove'),
('BR-MG-Contagem','geoaddress',2,'CEL.JOVIANO','Coronel Joviano'),
('BR-MG-Contagem','geoaddress',2,'CEL.LAURO','Coronel Lauro'),
('BR-MG-Contagem','geoaddress',2,'CEL.MANOEL','Coronel Manoel'),
('BR-MG-Contagem','geoaddress',2,'CEL.MARCONDES','Coronel Marcondes'),
('BR-MG-Contagem','geoaddress',2,'CEL.MARIO','Coronel Mario'),
('BR-MG-Contagem','geoaddress',2,'CEL.MURTA','Coronel Murta'),
('BR-MG-Contagem','geoaddress',2,'CEL.ODILON','Coronel Odilon'),
('BR-MG-Contagem','geoaddress',2,'CEL.OLEGARIO','Coronel Olegario'),
('BR-MG-Contagem','geoaddress',2,'CEL.SALVADOR','Coronel Salvador'),
('BR-MG-Contagem','geoaddress',2,'CEL.SILVESTRE','Coronel Silvestre'),
('BR-MG-Contagem','geoaddress',2,'CEL.VICENTE','Coronel Vicente'),
('BR-MG-Contagem','geoaddress',2,'CEL.WALDIVINO','Coronel Waldivino'),
('BR-MG-Contagem','geoaddress',2,'DR','Doutor'),
('BR-MG-Contagem','geoaddress',2,'DR.','Doutor'),
('BR-MG-Contagem','geoaddress',2,'Dr','Doutor'),
('BR-MG-Contagem','geoaddress',2,'ESP.','Expedicionário'),
('BR-MG-Contagem','geoaddress',2,'GAL.DAVID','General David'),
('BR-MG-Contagem','geoaddress',2,'GAL.ZENOBIO','General Zenobio'),
('BR-MG-Contagem','geoaddress',2,'PROF.','Professor'),
('BR-MG-Contagem','geoaddress',2,'PROF.ALFREDO','Professor Alfredo'),
('BR-MG-Contagem','geoaddress',2,'PROF.ALVES','Professor Alves'),
('BR-MG-Contagem','geoaddress',2,'PROF.AURELIANO','Professor Aureliano'),
('BR-MG-Contagem','geoaddress',2,'PROF.CICERO','Professor Cicero'),
('BR-MG-Contagem','geoaddress',2,'PROF.FILOMENA','Professor Filomena'),
('BR-MG-Contagem','geoaddress',2,'PROF.JOSE','Professor Jose'),
('BR-MG-Contagem','geoaddress',2,'PROF.JOSEFINA','Professor Josefina'),
('BR-MG-Contagem','geoaddress',2,'PROF.MELO','Professor Melo'),
('BR-MG-Contagem','geoaddress',2,'PROF.NEUZA','Professor Neuza'),
('BR-MG-Contagem','geoaddress',2,'PROF.PEDRO','Professor Pedro'),
('BR-MG-Contagem','geoaddress',2,'PROF.PINHEIRO','Professor Pinheiro'),
('BR-MG-Contagem','geoaddress',2,'PROF.PINTO','Professor Pinto'),
('BR-MG-Contagem','geoaddress',2,'PROF.RUBENS','Professor Rubens'),
('BR-MG-Contagem','geoaddress',2,'PROF.SANTIAGO','Professor Santigo'),
('BR-MG-Contagem','geoaddress',2,'PROF.SIGEFREDO','Professor Sigefredo'),
('BR-MG-Contagem','geoaddress',2,'SARG.ZACARIAS','Professor Zacarias'),
('BR-MG-Contagem','geoaddress',3,'(Cj','(Conjunto'),
('BR-MG-Contagem','parcel',1,'CONJ.','Conjunto'),
('BR-MG-Contagem','parcel',2,'HAB.','Habitacional'),
('BR-MG-Contagem','parcel',3,'VER.','Vereador'),
('BR-SP-Jundiai','geoaddress',1,'AL','Alameda'),
('BR-SP-Jundiai','geoaddress',1,'AV','Avenida'),
-- ('BR-SP-Jundiai','geoaddress',1,'CM',''),
('BR-SP-Jundiai','geoaddress',1,'ET','Estrada'),
('BR-SP-Jundiai','geoaddress',1,'PC','Praça'),
('BR-SP-Jundiai','geoaddress',1,'R','Rua'),
('BR-SP-Jundiai','geoaddress',1,'RD','Rodovia'),
('BR-SP-Jundiai','geoaddress',1,'TV','Travessa'),
('BR-SP-Jundiai','geoaddress',1,'V','Via'),
('BR-SP-Jundiai','geoaddress',1,'VD','Viaduto'),
('BR-SP-Jundiai','geoaddress',1,'VL','Vila'),
-- ('BR-SP-Jundiai','geoaddress',1,'VP',''),
('BR-SP-Jundiai','geoaddress',2,'DR','Doutor'),
('BR-SP-Jundiai','geoaddress',2,'PRFA','Professora'),
('BR-SP-Jundiai','geoaddress',2,'PROF','Professor'),
('BR-SP-Jundiai','geoaddress',2,'PREB','Presbítero'),
('BR-SP-Jundiai','geoaddress',2,'PROLONG','Prolongamento'),
('BR-SP-Jundiai','geoaddress',2,'STA','Santa'),
('BR-SP-Jundiai','geoaddress',2,'SOR','Soror'),
('BR-SP-Jundiai','geoaddress',2,'VER','Vereador'),
('BR-SP-Jundiai','geoaddress',2,'CAP','Capitão'),
('BR-SP-Jundiai','geoaddress',2,'CB','Cabo'),
('BR-SP-Jundiai','geoaddress',2,'CDE','Conde'),
('BR-SP-Jundiai','geoaddress',2,'CDOR','Comendador'),
('BR-SP-Jundiai','geoaddress',2,'CEL','Coronel'),
('BR-SP-Jundiai','geoaddress',2,'DIAC','Diácomo'),
('BR-SP-Jundiai','geoaddress',2,'DRA','Doutora'),
('BR-SP-Jundiai','geoaddress',2,'ENG','Engenheiro'),
('BR-SP-Jundiai','geoaddress',2,'EVA','Evangelista'),
('BR-SP-Jundiai','geoaddress',2,'FR','Frei'),
('BR-SP-Jundiai','geoaddress',2,'GEN','General'),
('BR-SP-Jundiai','geoaddress',2,'MAJ','Major'),
('BR-SP-Jundiai','geoaddress',2,'MI','Missionário'),
('BR-SP-Jundiai','geoaddress',2,'MIN','Ministro'),
('BR-SP-Jundiai','geoaddress',2,'MON','Monsenhor'),
('BR-SP-Jundiai','geoaddress',2,'MTRO','Maestro'),
('BR-SP-Jundiai','geoaddress',2,'PA','Pastor'),
('BR-SP-Jundiai','geoaddress',2,'PE','Padre'),
('BR-SP-Jundiai','geoaddress',2,'PRSA','Princesa'),
('BR-SP-Jundiai','geoaddress',2,'S/DENOMINAÇÃO','Sem denominação'),
('BR-SP-Jundiai','geoaddress',2,'SGT','Sargento'),
('BR-SP-Jundiai','geoaddress',2,'STA','Santa'),
('BR-SP-Jundiai','geoaddress',2,'STO','Santo'),
('BR-SP-Jundiai','geoaddress',2,'TEN','Tenente'),
('BR-SP-Jundiai','geoaddress',2,'VER','Vereador'),
('BR-SP-Jundiai','geoaddress',2,'VIG','Vigário'),
('BR-SP-Jundiai','geoaddress',2,'VISC','Visconde'),
('BR-SP-Jundiai','geoaddress',2,'PRES','Presidente'),
('BR-SP-Jundiai','geoaddress',2,'CMTE','Comandante'),

('BR-SP-Jundiai','geoaddress',2,'BRANCA/S.INDUS.','Branca/Setor Industrial'),
('BR-SP-Jundiai','geoaddress',1,'JD','Jardim'),
('BR-SP-Jundiai','geoaddress',1,'JD.SANTA','Jardim Santa'),

('BR-SP-Jundiai','via',1,'AC','Acesso'),
('BR-SP-Jundiai','via',1,'AL','Alameda'),
('BR-SP-Jundiai','via',1,'AV','Avenida'),
-- ('BR-SP-Jundiai','via',1,'CM',''),
('BR-SP-Jundiai','via',1,'ET','Estrada'),
('BR-SP-Jundiai','via',1,'PC','Praça'),
-- ('BR-SP-Jundiai','via',1,'PL',''),
('BR-SP-Jundiai','via',1,'PT','Ponte'),
('BR-SP-Jundiai','via',1,'R','Rua'),
('BR-SP-Jundiai','via',1,'RD','Rodovia'),
('BR-SP-Jundiai','via',1,'TU','Túnel'),
('BR-SP-Jundiai','via',1,'TV','Travessa'),
('BR-SP-Jundiai','via',1,'V','Via'),
('BR-SP-Jundiai','via',1,'VD','Viaduto'),
('BR-SP-Jundiai','via',1,'VL','Vila'),
-- ('BR-SP-Jundiai','via',1,'VP',''),

('BR-SP-Jundiai','via',2,'CAP','Capitão'),
('BR-SP-Jundiai','via',2,'CB','Cabo'),
('BR-SP-Jundiai','via',2,'CDE','Conde'),
('BR-SP-Jundiai','via',2,'CDOR','Comendador'),
('BR-SP-Jundiai','via',2,'CEL','Coronel'),
('BR-SP-Jundiai','via',2,'CMTE','Comandante'),
('BR-SP-Jundiai','via',2,'DIAC','Diácomo'),
('BR-SP-Jundiai','via',2,'DR','Doutor'),
('BR-SP-Jundiai','via',2,'DRA','Doutora'),
('BR-SP-Jundiai','via',2,'ENG','Engenheiro'),
('BR-SP-Jundiai','via',2,'EVA','Evangelista'),
('BR-SP-Jundiai','via',2,'FR','Frei'),
('BR-SP-Jundiai','via',2,'GEN','General'),
('BR-SP-Jundiai','via',2,'MAJ','Major'),
('BR-SP-Jundiai','via',2,'MAL','Marechal'),
('BR-SP-Jundiai','via',2,'MI','Missionário'),
('BR-SP-Jundiai','via',2,'MIN','Ministro'),
('BR-SP-Jundiai','via',2,'MON','Monsenhor'),
('BR-SP-Jundiai','via',2,'MONS','Monsenhor'),
('BR-SP-Jundiai','via',2,'MQ','Marquês'),
('BR-SP-Jundiai','via',2,'MTRO','Maestro'),
('BR-SP-Jundiai','via',2,'PA','Pastor'),
('BR-SP-Jundiai','via',2,'PE','Padre'),
('BR-SP-Jundiai','via',2,'PM','Policial Militar'),
('BR-SP-Jundiai','via',2,'PREB','Presbítero'),
('BR-SP-Jundiai','via',2,'PRES','Presidente'),
('BR-SP-Jundiai','via',2,'PRFA','Professora'),
('BR-SP-Jundiai','via',2,'PROF','Professor'),
('BR-SP-Jundiai','via',2,'PREF','Prefeito'),
('BR-SP-Jundiai','via',2,'PROLONG','Prolongamento'),
('BR-SP-Jundiai','via',2,'PRSA','Princesa'),
('BR-SP-Jundiai','via',2,'S/DENOMINAÇÃO','Sem denominação'),
('BR-SP-Jundiai','via',2,'SEN','Senador'),
('BR-SP-Jundiai','via',2,'SGT','Sargento'),
('BR-SP-Jundiai','via',2,'SOR','Soror'),
('BR-SP-Jundiai','via',2,'STA','Santa'),
('BR-SP-Jundiai','via',2,'STA','Santa'),
('BR-SP-Jundiai','via',2,'STO','Santo'),
('BR-SP-Jundiai','via',2,'TEN','Tenente'),
('BR-SP-Jundiai','via',2,'VER','Vereador'),
('BR-SP-Jundiai','via',2,'VER','Vereador'),
('BR-SP-Jundiai','via',2,'VIG','Vigário'),
('BR-SP-Jundiai','via',2,'VISC','Visconde'),
('BR-SP-Jundiai','via',2,'PART','Particular'),
('BR-SP-Jundiai','via',2,'PROJ','Projetada'),

('BR-SP-Jundiai','via',3,'JD','Jardim'),
('BR-SP-Jundiai','via',3,'(Jd','(Jardim'),
('BR-SP-Jundiai','via',3,'LT.','Loteamento'),
('BR-SP-Jundiai','via',3,'RES','Residencial'),
('BR-SP-Jundiai','via',3,'R','Rua')



) AS t (isolabel_ext,layer,field,abbrev,nabrrev)
;
```


```sql
CREATE or replace FUNCTION formatcep(
    p_string text
) RETURNS text AS $$
  SELECT
        CASE
        WHEN length(s) = 8 THEN        substring(s FROM 1 FOR 5) || '-' || substring(s FROM 6 FOR 3)
        WHEN length(s) = 7 THEN '0' || substring(s FROM 1 FOR 5) || '-' || substring(s FROM 5 FOR 3)
        ELSE s
        END
  FROM (SELECT regexp_replace(trim(p_string), '[^0-9]', '','g')) t(s)
$$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION formatcep(text)
  IS ''
;

CREATE or replace FUNCTION initcap2(
    p_string text
) RETURNS text AS $$
  SELECT string_agg((
        CASE
        WHEN lower(p) IN ('da','de','do','das','dos','e','o','as','os','com','ou') AND n <> 1 AND n <> t THEN lower(p)
        ELSE initcap(p)
        END)
    ,' ')
  FROM
  (
    SELECT p, row_number() over () as n, count(*) over () as t
    FROM regexp_split_to_table($1,' ') t(p)
  ) r
$$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION initcap2(text)
  IS ''
;

CREATE or replace FUNCTION rm_abbrev(
    p_string text,
    p_layer text,
    p_isolabel text
) RETURNS text AS $$
  SELECT string_agg((
        CASE
        WHEN nabrrev IS NOT NULL THEN nabrrev
        ELSE p
        END)
    ,' ')
  FROM
  (
    SELECT p, row_number() over () as n, count(*) over () as t
    FROM regexp_split_to_table($1,' ') t(p)
  ) r
  LEFT JOIN abbrevconsolidado s
  ON s.layer=p_layer AND s.field=r.n AND s.abbrev=r.p AND s.isolabel_ext=p_isolabel
$$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION rm_abbrev(text,text,text)
  IS ''
;

CREATE or replace FUNCTION clean_string(
    p_string text,
    p_layer text,
    p_isolabel text
) RETURNS text AS $$
    -- remove new lines
    SELECT initcap2(rm_abbrev(trim(regexp_replace(x, E'[\\n\\r]+', ' ', 'g' )),p_layer,p_isolabel))
    FROM
    (
        -- remove spaces
        SELECT regexp_replace(trim(p_string), '( ){2,}', ' ', 'g')
    ) a (x)

$$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION clean_string(text,text,text)
  IS 'Clean string'
;
```

```sql
-- Statistics from file_id=1 (via_full of 7600000901101 of BR-MG-Contagem) in ingest.feature_asis.+
UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_via',properties->>'via')
WHERE file_id = 1;

UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('via',clean_string(properties->>'old_via','via','BR-MG-Contagem'))
WHERE file_id = 1;


-- Statistics from file_id=2 (geoaddress_full of 7600000901101 of BR-MG-Contagem) in ingest.feature_asis.+
UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_via',properties->>'via')
WHERE file_id = 2;

UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('via',clean_string(properties->>'old_via','via','BR-MG-Contagem'))
WHERE file_id = 2;


-- Statistics from file_id=3 (parcel_ext of 7600000901101 of BR-MG-Contagem) in ingest.feature_asis.+
UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_nsvia',properties->>'nsvia')
WHERE file_id = 3;

UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('nsvia',clean_string(properties->>'old_nsvia','parcel','BR-MG-Contagem'))
WHERE file_id = 3;


-- Statistics from file_id=4 (geoaddress_full of 7600002501501 of BR-SP-Jundiai) in ingest.feature_asis.+
UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_via',properties->>'via','old_postcode',properties->>'postcode', 'old_nsvia',properties->>'nsvia' , 'sup',properties->>'complement')
WHERE file_id = 4;

UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('postcode',formatcep(properties->>'old_postcode'))
WHERE file_id = 4;

UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('via',clean_string(properties->>'old_via','geoaddress','BR-SP-Jundiai'))
WHERE file_id = 4;

UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('nsvia',clean_string(properties->>'old_nsvia','geoaddress','BR-SP-Jundiai'))
WHERE file_id = 4;


-- Statistics from file_id=6 (nsvia_full of 7600002501401 of BR-SP-Jundiai) in ingest.feature_asis.+

UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_nsvia',properties->>'nsvia')
WHERE file_id = 6;

UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('nsvia',clean_string(properties->>'old_nsvia','nsvia','BR-SP-Jundiai'))
WHERE file_id = 6;

-- Statistics from file_id=7 (via_full of 7600002501201 of BR-SP-Jundiai) in ingest.feature_asis.+

UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_via',properties->>'via')
WHERE file_id = 7;

UPDATE  ingest.feature_asis
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('via',clean_string(properties->>'old_via','via','BR-SP-Jundiai'))
WHERE file_id = 7;

```

##  ingest.feature_asis_discarded

```sql
-- Statistics from file_id=1 (via_full of 7600000901101 of BR-MG-Contagem) in ingest.feature_asis.+
UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_via',properties->>'via')
WHERE file_id = 1;

UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('via',clean_string(properties->>'old_via','via','BR-MG-Contagem'))
WHERE file_id = 1;


-- Statistics from file_id=2 (geoaddress_full of 7600000901101 of BR-MG-Contagem) in ingest.feature_asis.+
UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_via',properties->>'via')
WHERE file_id = 2;

UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('via',clean_string(properties->>'old_via','via','BR-MG-Contagem'))
WHERE file_id = 2;


-- Statistics from file_id=3 (parcel_ext of 7600000901101 of BR-MG-Contagem) in ingest.feature_asis.+
UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_nsvia',properties->>'nsvia')
WHERE file_id = 3;

UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('nsvia',clean_string(properties->>'old_nsvia','parcel','BR-MG-Contagem'))
WHERE file_id = 3;


-- Statistics from file_id=4 (geoaddress_full of 7600002501501 of BR-SP-Jundiai) in ingest.feature_asis.+
UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_via',properties->>'via','old_postcode',properties->>'postcode', 'old_nsvia',properties->>'nsvia' , 'sup',properties->>'complement')
WHERE file_id = 4;

UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('postcode',formatcep(properties->>'old_postcode'))
WHERE file_id = 4;

UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('via',clean_string(properties->>'old_via','geoaddress','BR-SP-Jundiai'))
WHERE file_id = 4;

UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('nsvia',clean_string(properties->>'old_nsvia','geoaddress','BR-SP-Jundiai'))
WHERE file_id = 4;


-- Statistics from file_id=6 (nsvia_full of 7600002501401 of BR-SP-Jundiai) in ingest.feature_asis.+

UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_nsvia',properties->>'nsvia')
WHERE file_id = 6;

UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('nsvia',clean_string(properties->>'old_nsvia','nsvia','BR-SP-Jundiai'))
WHERE file_id = 6;

-- Statistics from file_id=7 (via_full of 7600002501201 of BR-SP-Jundiai) in ingest.feature_asis.+

UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('old_via',properties->>'via')
WHERE file_id = 7;

UPDATE  ingest.feature_asis_discarded
SET properties = COALESCE (properties,'{}'::JSONB) || jsonb_build_object('via',clean_string(properties->>'old_via','via','BR-SP-Jundiai'))
WHERE file_id = 7;

```

## kx_ghs9 em feature_asis_discarded

Por padrão não é gerado kx_ghs9 em feature_asis_discarded. Inicialmente essa tabela seria uma 'lixeira' sem usar as geometrias dessa tabela para publicação. Nem sempre é possivel calcular kx_ghs9 para uma geometria nessa tabela. Sem kx_ghs9 não é possível publicar no CutGeo.

O Update a seguir gera kx_ghs9 para as possíveis.

```sql
update ingest.feature_asis_discarded set kx_ghs9 = f(geom,1::bigint,9)
```