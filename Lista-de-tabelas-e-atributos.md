```sh
# Lista tabelas do schema optim

psql postgres://postgres@localhost/dl03t_main << EOF
COPY (

    SELECT
        n.nspname,
        c.relname,
        d.description

    FROM pg_class c

    LEFT JOIN pg_namespace n
        ON
            c.relnamespace = n.oid

    LEFT JOIN pg_description d
        ON
            c.oid = d.objoid AND
            objsubid = 0

    WHERE
            n.nspname = 'optim' AND
            c.relkind IN ('r') --r = ordinary table, i = index, S = sequence, t = TOAST table, v = view, m = materialized view, c = composite type, f = foreign table, p = partitioned table, I = partitioned index

    ORDER BY nspname, relname

) TO '/tmp/pg_io/doc_table_optim.csv' CSV HEADER
;
EOF

cat /tmp/pg_io/doc_table_optim.csv
```

```csv
nspname,relname,description
optim,auth_user,Authorized users to be a data pack responsible.
optim,codec_type,Custom codec for ingesting files.
optim,donated_packcomponent,Stores definitive descriptive summaries of each published feature type.
optim,donated_packcomponent_cloudcontrol,Stores filtered file hyperlinks for each publication feature type.
optim,donated_packcomponent_not_approved,Stores descriptive summaries of each feature type awaiting publication approval.
optim,donated_packfilevers,Stores history of donated package versions.
optim,donated_packtpl,"Donated pack template, unversioned package, only pack_id control and input logging. Only metadata common to versions."
optim,donor,Data package donor information.
optim,feature_type,Describes the types of data that can be ingested.
optim,housenumber_system_type,Stores descriptive house numbering systems.
optim,jurisdiction,Information about jurisdictions without geometry.
optim,jurisdiction_abbrev_option,Stores abbreviations for a jurisdiction.
optim,jurisdiction_abbrev_ref,Source of abbreviations.
optim,jurisdiction_geom,OpenStreetMap geometries for optim.jurisdiction.
```


```sh
# Retorna lista de atributos das tabelas do schema optim.
# Sobre pg_catalog ver https://www.postgresql.org/docs/15/catalogs.html

psql postgres://postgres@localhost/dl03t_main << EOF
COPY (

    SELECT
        n.nspname,
        c.relname,
        a.attname,
        t.typname,
        r.contype,
        d.description

    FROM pg_class c

    LEFT JOIN pg_namespace n
        ON
            c.relnamespace = n.oid

    LEFT JOIN pg_attribute a
        ON
            a.attrelid = c.oid

    LEFT JOIN pg_type t
        ON
            a.atttypid = t.oid

    LEFT JOIN pg_constraint r
        ON
            c.oid     = r.conrelid AND
            a.attnum  = ANY (r.conkey) AND
            r.contype IN ('p','f')

    LEFT JOIN pg_description d
        ON
            a.attnum   = d.objsubid AND
            a.attrelid = d.objoid

    WHERE
            -- c.relname = 'donor'
            n.nspname = 'optim' AND
            a.attnum > 0 AND
            c.relkind IN ('r') --r = ordinary table, i = index, S = sequence, t = TOAST table, v = view, m = materialized view, c = composite type, f = foreign table, p = partitioned table, I = partitioned index

    ORDER BY nspname, relname, contype, attname

) TO '/tmp/pg_io/doc_att_optim.csv' CSV HEADER
;
EOF

cat /tmp/pg_io/doc_att_optim.csv
```

```csv
nspname,relname,attname,typname,contype,description
optim,auth_user,username,text,p,username in host account.
optim,auth_user,info,jsonb,,Other account details on host.
optim,codec_type,descr_encode,jsonb,,
optim,codec_type,descr_mime,jsonb,,
optim,codec_type,extension,text,,
optim,codec_type,variant,text,,
optim,donated_packcomponent,ftid,int2,f,Feature type identifier.
optim,donated_packcomponent,packvers_id,int8,f,donated_PackFileVers identifier.
optim,donated_packcomponent,id,int8,p,bigserial identifier.
optim,donated_packcomponent,is_evidence,bool,,
optim,donated_packcomponent,kx_profile,jsonb,,Others information.
optim,donated_packcomponent,lineage,jsonb,,General information.
optim,donated_packcomponent,lineage_md5,text,,md5 from the file.
optim,donated_packcomponent,proc_step,int4,,Date of approval of the donation.
optim,donated_packcomponent_cloudcontrol,ftid,int2,f,Feature type identifier.
optim,donated_packcomponent_cloudcontrol,packvers_id,int8,f,donated_PackFileVers identifier.
optim,donated_packcomponent_cloudcontrol,id,int8,p,bigserial identifier.
optim,donated_packcomponent_cloudcontrol,hashedfname,text,,sha256.ext of filtred file.
optim,donated_packcomponent_cloudcontrol,hashedfnametype,text,,"type, csv or shp."
optim,donated_packcomponent_cloudcontrol,hashedfnameuri,text,,hashedfname file cloud link.
optim,donated_packcomponent_cloudcontrol,info,jsonb,,Others information.
optim,donated_packcomponent_cloudcontrol,lineage_md5,text,,md5 from the file.
optim,donated_packcomponent_not_approved,ftid,int2,f,Feature type identifier.
optim,donated_packcomponent_not_approved,packvers_id,int8,f,donated_PackFileVers identifier.
optim,donated_packcomponent_not_approved,id,int8,p,bigserial identifier.
optim,donated_packcomponent_not_approved,is_evidence,bool,,
optim,donated_packcomponent_not_approved,kx_profile,jsonb,,Others information.
optim,donated_packcomponent_not_approved,lineage,jsonb,,General information.
optim,donated_packcomponent_not_approved,lineage_md5,text,,md5 from the file.
optim,donated_packcomponent_not_approved,proc_step,int4,,Date of approval of the donation.
optim,donated_packfilevers,pack_id,int8,f,donated_PackTpl identifier.
optim,donated_packfilevers,user_resp,text,f,User responsible for ingesting the file.
optim,donated_packfilevers,id,int8,p,id=pack_id*1000+pack_item*100+kx_pack_item_version
optim,donated_packfilevers,hashedfname,text,,sha256.ext of file.
optim,donated_packfilevers,info,jsonb,,Others information.
optim,donated_packfilevers,kx_pack_item_version,int4,,Version (serial) corresponding to pack_item_accepted_date. Trigger: next value.
optim,donated_packfilevers,pack_item,int4,,make_conf_tpl->files->file corresponding to hashedfname.
optim,donated_packfilevers,pack_item_accepted_date,date,,Date of approval of the donation.
optim,donated_packtpl,donor_id,int4,f,Package donor identifier.
optim,donated_packtpl,user_resp,text,f,User responsible for the README and makefile testing.
optim,donated_packtpl,id,int8,p,id = donor_id::bigint*100::bigint + pk_count::bigint
optim,donated_packtpl,info,jsonb,,Others information.
optim,donated_packtpl,kx_num_files,int4,,Cache for jsonb_array_length(make_conf_tpl->files).
optim,donated_packtpl,make_conf_tpl,jsonb,,"Cache, parsing result from original_tpl (YAML) to JSON."
optim,donated_packtpl,original_tpl,text,,"make_conf.yaml backup by replacing ""version"" and ""file"" with mustache placeholder."
optim,donated_packtpl,pk_count,int4,,Serial number of the package donated by the donor.
optim,donor,scope_osm_id,int8,f,osm_id of jurisdiction.
optim,donor,id,int4,p,id = country_id*1000000+local_serial
optim,donor,country_id,int4,,ISO3166-1-numeric COUNTRY ID (e.g. Brazil is 76) or negative for non-iso (ex. oceans).
optim,donor,info,jsonb,,Others information.
optim,donor,kx_vat_id,text,,Cache for normalized vat_id.
optim,donor,legalname,text,,in the Brazilian case is Razao Social.
optim,donor,local_serial,int4,,"Numeric official ID like IBGE_ID of BR jurisdiction. For example ACRE is 12 and its cities are {1200013, 1200054,etc}."
optim,donor,scope_label,text,,OSM convention for admin_level tag in country.
optim,donor,shortname,text,,Abreviation or acronym (local)
optim,donor,url,text,,Official home page of the organization.
optim,donor,vat_id,text,,in the Brazilian case is CNPJ number.
optim,donor,wikidata_id,int8,,wikidata identifier without Q prefix.
optim,feature_type,ftid,int2,p,Feature type numeric identifier.
optim,feature_type,description,text,,Feature type description.
optim,feature_type,ftname,text,,Feature type name.
optim,feature_type,geomtype,text,,Feature type geometry type.
optim,feature_type,info,jsonb,,Others information.
optim,feature_type,need_join,bool,,"If feature type needs join. false=no, true=yes, null=both (at class)"
optim,housenumber_system_type,hstid,int2,p,
optim,housenumber_system_type,description,text,,
optim,housenumber_system_type,hstname,text,,
optim,housenumber_system_type,regex_sort,text,,
optim,jurisdiction,parent_id,int8,f,osm_id of top admin_level.
optim,jurisdiction,osm_id,int8,p,Relation identifier in OpenStreetMap.
optim,jurisdiction,abbrev,text,,
optim,jurisdiction,admin_level,int2,,OSM convention for admin_level tag in country.
optim,jurisdiction,ddd,int4,,Direct distance dialing.
optim,jurisdiction,housenumber_system_type,text,,Housenumber system.
optim,jurisdiction,info,jsonb,,Others information.
optim,jurisdiction,isolabel_ext,text,,Cache from parent_abbrev (ISO) and name (camel case); e.g. BR-SP-SaoPaulo.
optim,jurisdiction,isolevel,int4,,
optim,jurisdiction,jurisd_base_id,int4,,ISO3166-1-numeric COUNTRY ID (e.g. Brazil is 76) or negative for non-iso (ex. oceans).
optim,jurisdiction,jurisd_local_id,int4,,"Numeric official ID like IBGE_ID of BR jurisdiction. For example ACRE is 12 and its cities are {1200013, 1200054,etc}."
optim,jurisdiction,lex_urn,text,,Housenumber system law.
optim,jurisdiction,lexlabel,text,,Cache from name; e.g. sao.paulo.
optim,jurisdiction,name,text,,Name of jurisdiction
optim,jurisdiction,name_en,text,,
optim,jurisdiction,parent_abbrev,text,,
optim,jurisdiction,wikidata_id,int8,,wikidata identifier without Q.
optim,jurisdiction_abbrev_option,abbrevref_id,int4,f,optim.jurisdiction_abbrev_ref primary key referencek.
optim,jurisdiction_abbrev_option,abbrevref_id,int4,p,optim.jurisdiction_abbrev_ref primary key referencek.
optim,jurisdiction_abbrev_option,insert_date,date,p,Date the abbreviation was added..
optim,jurisdiction_abbrev_option,isolabel_ext,text,p,"ISO and name (camel case), e.g. BR-SP-SaoPaulo."
optim,jurisdiction_abbrev_option,abbrev,text,,Abbreviation.
optim,jurisdiction_abbrev_option,selected,bool,,Standard jurisdiction abbreviation.
optim,jurisdiction_abbrev_ref,abbrevref_id,int4,p,Source identifier.
optim,jurisdiction_abbrev_ref,info,jsonb,,Others information.
optim,jurisdiction_abbrev_ref,name,text,,Source name.
optim,jurisdiction_geom,osm_id,int8,p,Relation identifier in OpenStreetMap.
optim,jurisdiction_geom,geom,geometry,,Geometry for osm_id identifier
optim,jurisdiction_geom,geom_svg,geometry,,
optim,jurisdiction_geom,isolabel_ext,text,,ISO 3166-1 alpha-2 code and name (camel case); e.g. BR-SP-SaoPaulo.
optim,jurisdiction_geom,kx_ghs1_intersects,_text,,
optim,jurisdiction_geom,kx_ghs2_intersects,_text,,
```
