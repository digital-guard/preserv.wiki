Arquivos `make_conf.yaml` precisam de um Guia rápido...

----

JSON e YAML são equivalentes, se precisar use ferramentas online de conversão "JSON to YAML". A preferência por YAML é por ser mais "legível ao humano" (*human readable*),  assim como mais facil de interpretar no *diff* de cada novo *commit* do *git*. Adotamos o padrão [YAML v1.2.2](https://yaml.org/spec/1.2.2), que preserva sua compatibilidade sintática com a especificação de 2001, [RFC&#160;2822](https://www.rfc-editor.org/rfc/rfc2822.txt), e estende sua semântica para interpretadores JSON.

Os arquivos `make_conf.yaml` têm como finalidade principal a conversão automatática para [*makefile*](https://en.wikipedia.org/wiki/Make_(software)#Makefile), mas são também previstas as conversões para README e e-mail do workflow de aprovação.

## Estrutura e sintaxe mais comum

Os *templates* são flexíveis, mas as variantes são pouco usadas, de modo que a estrutura mais comum acaba servindo de referência para 90% dos casos. A estrutura a seguir é utilizada por exemplo em [BR-pk046](https://github.com/digital-guard/preserv-BR/blob/main/data/AC/RioBranco/_pk046/make_conf.yaml).

Primeiro nível, cabeçalho: 

* `pkid`:      identificador local (país) do package, um número sequencial controlado por  
* `pkversion`: entre aspas o número de versão, "001" para que não seja depois seja convertido em decimal corretamente. <br/>(bug do YAML que poderia ser corrigido no Python)
* `schemaId_input`:

Primeiro nível, demais objetos:

* `files`: lista dos arquivos preservados a serem submetidos a algum tipo de transformação para se tornarem úteis para os projetos-patrocinadores. Cada item da lista é contextualmente único e totalmente identificável.  

* `layers`: chaves definidoras de layers conforme convenções especificadas em ... Cada layer pode ter um ou mais arquivos como fonte, e dois layers diferentes podem ser oriundos de um mesmo arquivo (por exemplo OSM gera todos os layers). 

A seguir cada subseção descritva de segundo nível segue a nomenclatura da respectiva chave de primeiro nivel.

### files
...

### layers
...

## Outras estruturas

## Commom files

## Processamento 
... usando Mustache... usando 

## Semânica

* Uso do makefile como [ETL](https://en.wikipedia.org/wiki/Extract,_transform,_load) ...
* Semântica dos dados-origem e dos dados gerados ...

----

##  Referências

Outros documentos A4A:
* ...

Casos análogos:
* https://github.com/pelias/pelias#how-does-it-work
* https://github.com/openaddresses/openaddresses/blob/master/CONTRIBUTING.md
* ...