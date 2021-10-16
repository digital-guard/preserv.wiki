Welcome to the preserv wiki!


------

need_join=nj

ftid |       ftname       | geomtype | nj |                                                                                                            descr
------|-------------------|----------|-----------|------------------------------------------------------------------------------
0 | address            | class    |           | Endereço cadastral, representação por nome de via e numeração predial.
2 | address_cmpl       | none     | t         | 
3 | address_noid       | none     | f         | 
   10 | cadvia             | class    |           | Via cadastral (nome de via), complemento da geográfica. Logradouro representado por dados cadastrais apenas.
   11 | cadvia_cmpl        | none     | t         | 
   12 | cadvia_noid        | none     | f         | 
   15 | cadgenericvia      | class    |           | Generic-via cadastral (nome de Generic-via), complemento da geográfica. Generic-via representado por dados cadastrais apenas.
   16 | cadgenericvia_cmpl | none     | t         | 
   17 | cadgenericvia_noid | none     | f         | 
   20 | geoaddress         | class    |           | Geo-endereço. Representação geográfica do endereço, como ponto.
   21 | geoaddress_full    | point    | f         | 
   22 | geoaddress_ext     | point    | t         | 
   23 | geoaddress_none    | point    | f         | 
   30 | via                | class    |           | Eixo de via. Logradouro representado por linha central, com nome oficial e codlog opcional.
   31 | via_full           | line     | f         | 
   32 | via_ext            | line     | t         | 
   33 | via_none           | line     | f         | 
   40 | genericvia         | class    |           | Via complementar generalizada. Qualquer linha divisora de lotes e quadras: rios, ferrovias, etc. Permite gerar a quadra generalizada.
   41 | genericvia_full    | line     | f         | 
   42 | genericvia_ext     | line     | t         | 
   43 | genericvia_none    | line     | f         | 
   50 | building           | class    |           | Polígono de edificação.
   51 | building_full      | poly     | f         | 
   52 | building_ext       | poly     | t         | 
   53 | building_none      | poly     | f         | 
   60 | parcel             | class    |           | Polígono de lote.
   61 | parcel_full        | poly     | f         | 
   62 | parcel_ext         | poly     | t         | 
   63 | parcel_none        | poly     | f         | 
   70 | nsvia              | class    |           | Espaço-de-nomes para vias, um nome delimitado por polígono. Tipicamente nome de bairro ou de loteamento. Complementa o nome de via em nomes duplicados (repetidos dentro do mesmo município mas não dentro do mesmo nsvia).
   71 | nsvia_full         | poly     | f         | 
   72 | nsvia_ext          | poly     | t         | 
   80 | block              | class    |           | Quadras ou divisões poligonais similares.
   81 | block_full         | poly     | f         | 
   82 | block_none         | poly     | f         | 
