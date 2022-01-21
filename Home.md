Lembrar de rever a [[Documentação]]

----
* Guia do make_conf, https://github.com/digital-guard/preserv/blob/main/docs/pt/man-makeConf.md
* Listagem dos downloads preservados por hash, ver https://github.com/digital-guard/preserv/blob/main/docs/pt/list-primaryData-byHash.md
* Gerando listagem de arquivos preservados, ver https://github.com/digital-guard/preserv/blob/main/docs/pt/report-primaryData.md
------
Pendências:

1. Documentar o desmembramento do WS e das bases do projeto AddressForAll original em schemas e WS de dg, osmc e a4a.
2. Apagar Wikis velhas ou já contempladas por docs
3. Migrar wikis para docs
4. Padronizar o que pode e o que não pode nas Wikis.. Decidindo quando usar Discuss.

-----
need_join=nj. Com geometria:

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
