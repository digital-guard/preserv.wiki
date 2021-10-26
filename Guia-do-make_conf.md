Arquivos `make_conf.yaml` precisam de um Guia rápido...

----

JSON e YAML são equivalentes, se precisar use ferramentas online de conversão "JSON to YAML". A preferência por YAML é por ser mais "legível ao humano" (*human readable*),  assim como mais fácil de interpretar no *diff* de cada novo *commit* do *git*. Adotamos o padrão [YAML v1.2.2](https://yaml.org/spec/1.2.2), que preserva sua compatibilidade sintática com a especificação de 2001, [RFC&#160;2822](https://www.rfc-editor.org/rfc/rfc2822.txt), e estende sua semântica para interpretadores JSON.

Os arquivos `make_conf.yaml` têm como finalidade principal a conversão automática para [*makefile*](https://en.wikipedia.org/wiki/Make_(software)#Makefile), mas são também previstas as conversões para README e e-mail do workflow de aprovação.

## Estrutura e sintaxe mais comum

Os *templates* são flexíveis, mas as variantes são pouco usadas, de modo que a estrutura mais comum acaba servindo de referência para 90% dos casos. A estrutura a seguir é utilizada por exemplo em [BR-pk046](https://github.com/digital-guard/preserv-BR/blob/main/data/AC/RioBranco/_pk046/make_conf.yaml).

Primeiro nível, cabeçalho: 

* `pkid`:      identificador local (país) do package, um número sequencial controlado por  
* `pkversion`: entre aspas o número de versão, "001" para que não seja depois seja convertido em decimal corretamente. <br/>(bug do YAML que poderia ser corrigido no Python)
* `schemaId_input`:

Primeiro nível, demais objetos:

* `files`: lista dos arquivos preservados a serem submetidos a algum tipo de transformação para se tornarem úteis para os projetos-patrocinadores. Cada item da lista é contextualmente único e totalmente identificável.  

* `layers`: chaves definidoras de layers conforme convenções especificadas em ... Cada layer pode ter um ou mais arquivos como fonte, e dois layers diferentes podem ser oriundos de um mesmo arquivo (por exemplo OSM gera todos os layers). 

A seguir cada subseção descritiva de segundo nível segue a nomenclatura da respectiva chave de primeiro nível.

### files

Cada item da lista de arquivos é especificado da seguinte maneira:

* `-`

  * `p:`    Identificador local do arquivo no arquivo de configuração

  * `file:` nome de arquivo no formato "sha256.ext".

  * `name:` nome livre, sugerindo conteúdos do arquivo.

...

### layers

Comumente, cada layer é especificado pelas seguintes chaves:

* `layer:` nome do layer.

  * `subtype:` completeza do layer com relação a dados-core do sponsor: full, ext ou none. Dados complementares (cadastrais) aos dados-core são descritos pelos valores: cmpl, noid e none.

  * `method:` método de conversão utilizado para a ingestão de `file`. Os mais comuns são shp2sql e ogr2ogr. Outros disponíveis são csv2sql e ogrWshp.

  * `p:` identificador do arquivo seguido de letra identificadora do layer.

  * `file:` referência ao identificador `p` de um dos itens da lista de arquivos `files`.

  * `query_view:` [OPCIONAL] query completa referenciando "FROM $(tabname)". Torna inócua `select_sql`.

  * `select_sql:` [OPCIONAL] lista de nomes de coluna da tabela de referência do method. É obrigatória se `query_view` não existir.

  * `orig_filename:` nome do arquivo (ou arquivo de referência como no caso de shape) a ser utilizado pelo método de conversão.

...

## Outras estruturas
(Avaliar se é o local correto)
Além das opções mais comuns, outras podem ser utilizadas:

  * `multiple_files:` valor boleano, informa se o respectivo `file` de um layer possui mais de um arquivo. É obrigatória quando `file` possuir vários arquivos.

  * `orig_subfilename:` nome do arquivo para o caso de `file` possuir arquivo compactado dentro de arquivo compactado.

  * `join_column:` nome da coluna utilizada para correlacionar um layer e seu respectivo layer complementar(cadastral).

  * `orig_ext:` utilizada em algumas situações com os métodos csv2sql (apenas para a extensão .xlsx) e ogr2ogr para indicar a extensão do arquivo.

  * `method_opts:` opções para os programas shp2pgsql (utilizado pelo método shp2sql) e xlsx2csv (utilizado por csv2sql na conversão de um arquivo xlsx para csv, quando combinado com orig_ext: .xlsx).

  * `7z_opts:` opções para o compactador de arquivos 7z utilizado na descompactação de dos arquivos listados em `files`.

  * `srid:` ou `srid_local` (???).

  * `tabname:` (obsoleta?)


Estrutura do arquivo commomFirst.yaml

O arquivo é utilizado para configurações de cada jurisdição ...

* `pg_io:`   ??? /tmp/pg_io

* `orig:`    ??? /var/www/preserv.addressforall.org/download

* `pg_uri:`  URI para conexão com base de dados (postgres://postgres@localhost)

* `pg_db:`   nome da base de dados.

* `sandbox:` caminho de diretório temporário utilizado durante o processo de ingestão de dados.

* `thisTplFile_root:` ??? Como foi centralizado em preserv, acho que essa chave se tornou obsoleta.


## Commom files

## Processamento

O processamento dos arquivos `make_conf.yaml` é feito pelo software [run_mustache.py](https://github.com/digital-guard/preserv/blob/main/src/run_mustache.py), escrito em python, utilizando templates Mustache. Os principais templates utilizados estão em [src/maketemplates](https://github.com/digital-guard/preserv/tree/main/src/maketemplates). Antes da renderização é incluído no arquivo `make_conf.yaml` o conteúdo do arquivo [commomFirst.yaml](https://github.com/digital-guard/preserv-BR/blob/main/src/maketemplates/commomFirst.yaml), especifico para cada jurisdição.  

... usando Mustache... usando 

## Semânica

* Uso do makefile como [ETL](https://en.wikipedia.org/wiki/Extract,_transform,_load) ...
* Semântica dos dados-origem e dos dados gerados ...

<table role="table">
<thead>
<tr>
<th>ftid</th> <th>ftname</th> <th>geomtype</th> <th>nj</th> <th>descr</th>
</tr>
</thead>
<tbody>
<tr>
<td>21</td>
<td>geoaddress_full</td>
<td>point</td>
<td>f</td>
<td rowspan="3">Geo-endereço. Representação geográfica do endereço, como ponto.</td>
</tr>
<tr>
<td>22</td>
<td>geoaddress_ext</td>
<td>point</td>
<td>t</td>
</tr>
<tr>
<td>23</td>
<td>geoaddress_none</td>
<td>point</td>
<td>f</td>
</tr>

<tr>
<td>31</td>
<td>via_full</td>
<td>line</td>
<td>f</td>
<td rowspan="3">Eixo de via. Logradouro representado por linha central, com nome oficial e codlog opcional.</td>
</tr>
<tr>
<td>32</td>
<td>via_ext</td>
<td>line</td>
<td>t</td>
</tr>
<tr>
<td>33</td>
<td>via_none</td>
<td>line</td>
<td>f</td>
</tr>

<tr>
<td>41</td>
<td>genericvia_full</td>
<td>line</td>
<td>f</td>
<td rowspan="3">Via complementar generalizada. Qualquer linha divisora de lotes e quadras: rios, ferrovias, etc. Permite gerar a quadra generalizada.</td>
</tr>
<tr>
<td>42</td>
<td>genericvia_ext</td>
<td>line</td>
<td>t</td>
</tr>
<tr>
<td>43</td>
<td>genericvia_none</td>
<td>line</td>
<td>f</td>
</tr>

<tr>
<td>51</td>
<td>building_full</td>
<td>poly</td>
<td>f</td>
<td rowspan="3">Polígono de edificação.</td>
</tr>
<tr>
<td>52</td>
<td>building_ext</td>
<td>poly</td>
<td>t</td>
</tr>
<tr>
<td>53</td>
<td>building_none</td>
<td>poly</td>
<td>f</td>
</tr>
<tr>

<tr>
<td>61</td>
<td>parcel_full</td>
<td>poly</td>
<td>f</td>
<td rowspan="3">Polígono de lote.</td>
</tr>
<tr>
<td>62</td>
<td>parcel_ext</td>
<td>poly</td>
<td>t</td>
</tr>
<tr>
<td>63</td>
<td>parcel_none</td>
<td>poly</td>
<td>f</td>
</tr>

<tr>
<td>71</td>
<td>nsvia_full</td>
<td>poly</td>
<td>f</td>
<td rowspan="2">Espaço-de-nomes para vias, um nome delimitado por polígono. Tipicamente nome de bairro ou de loteamento. Complementa o nome de via em nomes duplicados (repetidos dentro do mesmo município mas não dentro do mesmo nsvia).</td>
</tr>
<tr>
<td>72</td>
<td>nsvia_ext</td>
<td>poly</td>
<td>t</td>
</tr>

<tr>
<td>81</td>
<td>block_full</td>
<td>poly</td>
<td>f</td>
<td rowspan="2">Quadras ou divisões poligonais similares.</td>
</tr>
<tr>
<td>82</td>
<td>block_none</td>
<td>poly</td>
<td>f</td>
</tr>
</tbody>
</table>


Cadastral:
<table role="table">
<thead>
<tr>
 <th>ftid</th> <th>ftname</th>  <th>nj</th> <th>descr</th>
</tr>
</thead>

<tbody>
<tr>
<td>2</td>
<td>address_cmpl</td>
<td>t</td>
<td rowspan="2">Endereço cadastral, representação por nome de via e numeração predial.</td>
</tr>
<tr>
<td>3</td>
<td>address_noid</td>
<td>f</td>
</tr>

<tr>
<td>11</td><td>cadvia_cmpl</td><td>t</td>
<td rowspan="2">Via cadastral (nome de via), complemento da geográfica. Logradouro representado por dados cadastrais apenas.</td>
</tr>
<tr>
<td>12</td><td>cadvia_noid</td><td>f</td>
</tr>
<tr>
<td>16</td>
<td>cadgenericvia_cmpl</td>
<td>t</td>
<td rowspan="2">Generic-via cadastral (nome de Generic-via), complemento da geográfica. Generic-via representado por dados cadastrais apenas.</td>
</tr>
<tr>
<td>17</td>
<td>cadgenericvia_noid</td>
<td>f</td>
</tr>
</thead>
</table>


----

##  Referências

Outros documentos A4A:
* ...

Casos análogos:
* https://github.com/pelias/pelias#how-does-it-work
* https://github.com/openaddresses/openaddresses/blob/master/CONTRIBUTING.md
* ...