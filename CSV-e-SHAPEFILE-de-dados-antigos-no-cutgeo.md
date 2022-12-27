```sql
COPY (
select id, packvers_id, ftid, lineage_md5  from optim.donated_packcomponent order by 2,3
) TO '/tmp/pg_io/donated_packcomponent_public.csv' CSV HEADER
;

DROP TABLE ingest.donated_PackComponent_optim;
CREATE TABLE ingest.donated_PackComponent_optim(
  id bigserial NOT NULL PRIMARY KEY,  -- layerfile_id
  packvers_id bigint NOT NULL ,
  ftid smallint NOT NULL,
  lineage_md5 text NOT NULL
);

COPY ingest.donated_PackComponent_optim(id,packvers_id,ftid,lineage_md5) FROM '/tmp/pg_io/donated_packcomponent_public.csv' CSV HEADER;

DROP TABLE ingest.donated_PackComponent_bck;
CREATE TABLE ingest.donated_PackComponent_bck AS
SELECT *
FROM ingest.donated_PackComponent
;


UPDATE  ingest.donated_PackComponent AS a
SET packvers_id = b.packvers_id, ftid = b.ftid, lineage_md5 = b.lineage_md5
FROM ingest.donated_PackComponent_optim AS b
WHERE substring(LPAD(a.packvers_id::text,7,'0'),1,5) = substring(b.packvers_id::text,6,5) AND substring(LPAD(a.packvers_id::text,7,'0'),6,2)::smallint = (b.ftid/10)*10 
;


SELECT a.id, b.packvers_id, b.ftid, a.is_evidence, a.proc_step, a.lineage, b.lineage_md5, a.kx_profile
FROM ingest.donated_PackComponent a
INNER JOIN ingest.donated_PackComponent_optim b
ON substring(LPAD(a.packvers_id::text,7,'0'),1,5) = substring(b.packvers_id::text,6,5) AND substring(LPAD(a.packvers_id::text,7,'0'),6,2)::smallint = (b.ftid/10)*10
;
```

```sh
DATABASE='ingestcutgeo'
psql postgres://postgres@localhost/${DATABASE} -qtAX -c " \
SELECT 'gen_csv ${DATABASE} ' || id \
FROM ingest.donated_PackComponent a \
WHERE a.ftid IN (20,21,22,23);"

psql postgres://postgres@localhost/${DATABASE} -qtAX -c " \
SELECT 'gen_shapefile ${DATABASE} ' || id \
FROM ingest.donated_PackComponent a \
WHERE a.packvers_id > 10000000;"
```

```sh
source /var/gits/_dg/preserv/src/generateFiles.sh

#gen_csv ingestcutgeo 2 &> /home/$USER/log_geracao_csv
gen_csv ingestcutgeo 29
gen_csv ingestcutgeo 31
gen_csv ingestcutgeo 34
gen_csv ingestcutgeo 40
gen_csv ingestcutgeo 42
gen_csv ingestcutgeo 68
gen_csv ingestcutgeo 84
gen_csv ingestcutgeo 86
gen_csv ingestcutgeo 90
gen_csv ingestcutgeo 104
gen_csv ingestcutgeo 107
gen_csv ingestcutgeo 111
gen_csv ingestcutgeo 114
gen_csv ingestcutgeo 132


gen_shapefile ingestcutgeo 1
gen_shapefile ingestcutgeo 2
gen_shapefile ingestcutgeo 3
gen_shapefile ingestcutgeo 4
gen_shapefile ingestcutgeo 5
gen_shapefile ingestcutgeo 6
gen_shapefile ingestcutgeo 7
gen_shapefile ingestcutgeo 12
gen_shapefile ingestcutgeo 13
gen_shapefile ingestcutgeo 14
gen_shapefile ingestcutgeo 15
gen_shapefile ingestcutgeo 16
gen_shapefile ingestcutgeo 17
gen_shapefile ingestcutgeo 18
gen_shapefile ingestcutgeo 19
gen_shapefile ingestcutgeo 20
gen_shapefile ingestcutgeo 21
gen_shapefile ingestcutgeo 22
gen_shapefile ingestcutgeo 23
gen_shapefile ingestcutgeo 24
gen_shapefile ingestcutgeo 25
gen_shapefile ingestcutgeo 26
gen_shapefile ingestcutgeo 27
gen_shapefile ingestcutgeo 28
gen_shapefile ingestcutgeo 29
gen_shapefile ingestcutgeo 30
gen_shapefile ingestcutgeo 31
gen_shapefile ingestcutgeo 32
gen_shapefile ingestcutgeo 33
gen_shapefile ingestcutgeo 34
gen_shapefile ingestcutgeo 35
gen_shapefile ingestcutgeo 36
gen_shapefile ingestcutgeo 37
gen_shapefile ingestcutgeo 38
gen_shapefile ingestcutgeo 39
gen_shapefile ingestcutgeo 40
gen_shapefile ingestcutgeo 41
gen_shapefile ingestcutgeo 42
gen_shapefile ingestcutgeo 47
gen_shapefile ingestcutgeo 48
gen_shapefile ingestcutgeo 49
gen_shapefile ingestcutgeo 50
gen_shapefile ingestcutgeo 51
gen_shapefile ingestcutgeo 52
gen_shapefile ingestcutgeo 53
gen_shapefile ingestcutgeo 54
gen_shapefile ingestcutgeo 55
gen_shapefile ingestcutgeo 56
gen_shapefile ingestcutgeo 57
gen_shapefile ingestcutgeo 58
gen_shapefile ingestcutgeo 59
gen_shapefile ingestcutgeo 60
gen_shapefile ingestcutgeo 61
gen_shapefile ingestcutgeo 62
gen_shapefile ingestcutgeo 63
gen_shapefile ingestcutgeo 64
gen_shapefile ingestcutgeo 65
gen_shapefile ingestcutgeo 66
gen_shapefile ingestcutgeo 67
gen_shapefile ingestcutgeo 68
gen_shapefile ingestcutgeo 69
gen_shapefile ingestcutgeo 70
gen_shapefile ingestcutgeo 71
gen_shapefile ingestcutgeo 72
gen_shapefile ingestcutgeo 73
gen_shapefile ingestcutgeo 74
gen_shapefile ingestcutgeo 75
gen_shapefile ingestcutgeo 76
gen_shapefile ingestcutgeo 77
gen_shapefile ingestcutgeo 78
gen_shapefile ingestcutgeo 79
gen_shapefile ingestcutgeo 80
gen_shapefile ingestcutgeo 81
gen_shapefile ingestcutgeo 82
gen_shapefile ingestcutgeo 83
gen_shapefile ingestcutgeo 84
gen_shapefile ingestcutgeo 85
gen_shapefile ingestcutgeo 86
gen_shapefile ingestcutgeo 87
gen_shapefile ingestcutgeo 88
gen_shapefile ingestcutgeo 89
gen_shapefile ingestcutgeo 90
gen_shapefile ingestcutgeo 91
gen_shapefile ingestcutgeo 92
gen_shapefile ingestcutgeo 93
gen_shapefile ingestcutgeo 94
gen_shapefile ingestcutgeo 96
gen_shapefile ingestcutgeo 97
gen_shapefile ingestcutgeo 98
gen_shapefile ingestcutgeo 99
gen_shapefile ingestcutgeo 100
gen_shapefile ingestcutgeo 101
gen_shapefile ingestcutgeo 102
gen_shapefile ingestcutgeo 103
gen_shapefile ingestcutgeo 104
gen_shapefile ingestcutgeo 105
gen_shapefile ingestcutgeo 106
gen_shapefile ingestcutgeo 107
gen_shapefile ingestcutgeo 108
gen_shapefile ingestcutgeo 109
gen_shapefile ingestcutgeo 110
gen_shapefile ingestcutgeo 111
gen_shapefile ingestcutgeo 112
gen_shapefile ingestcutgeo 113
gen_shapefile ingestcutgeo 114
gen_shapefile ingestcutgeo 115
gen_shapefile ingestcutgeo 116
gen_shapefile ingestcutgeo 117
gen_shapefile ingestcutgeo 118
gen_shapefile ingestcutgeo 119
gen_shapefile ingestcutgeo 120
gen_shapefile ingestcutgeo 121
gen_shapefile ingestcutgeo 122
gen_shapefile ingestcutgeo 123
gen_shapefile ingestcutgeo 124
gen_shapefile ingestcutgeo 125
gen_shapefile ingestcutgeo 126
gen_shapefile ingestcutgeo 130
gen_shapefile ingestcutgeo 131
gen_shapefile ingestcutgeo 132
gen_shapefile ingestcutgeo 133
gen_shapefile ingestcutgeo 134
gen_shapefile ingestcutgeo 135
gen_shapefile ingestcutgeo 136
gen_shapefile ingestcutgeo 137
gen_shapefile ingestcutgeo 138
gen_shapefile ingestcutgeo 139
gen_shapefile ingestcutgeo 140
gen_shapefile ingestcutgeo 141
gen_shapefile ingestcutgeo 144
gen_shapefile ingestcutgeo 145
gen_shapefile ingestcutgeo 146
```