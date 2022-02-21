Propriedades presentes em todos os layers:

* ghs_bytes: inteiro. soma da quantidade de bytes dos itens (SUM(length(St_asGeoJson(geom)))
* ghs_area: duas casa decimais. area do ghs, em km2
* ghs_len: inteiro. tamanho de ghs
* ghs_items: inteiro. quantidade de itens em ghs
* ghs_itemsDensity: duas casas decimais. densidade, ghs_items por ghs_area (itens por unidade de área).
* ghsval_unit: nome da unidade utilizada como métrica da distribuição (tipicamente "ghs_bytes" ou "ghs_items".

Propriedade que variam conforme os layers:
* size: duas casas decimais. tamanho total dos itens em ghs, (unidade para linhas:km. unidade para polígonos: km2. não utilizada para pontos.)
* size_unit:
  * dim0 = pontos = não precisa de soma de métrica
  * dim1= linhas = tem soma de métrica km  
  * dim2 = polígonos = tem soma de km2, e densidade_km2
* size_unitDensity
