
![image](https://user-images.githubusercontent.com/1651447/195982129-3742c43c-054a-4e6c-b475-9c5a64d49924.png)
([fonte](https://docs.google.com/document/d/1Qecvsmwo_ykCMydG4BQ6yWorLwJuvV3rMfmNj0IiuP4/))

A seguir atores e o passo-a-passo

## Atores
A Digital-guard localiza as doações *online*, mas não se limita a fazer o download. Um agente, no papel de "porta voz", entra em contato com o doador, para garantir que está ciente do pacote doado e sua licença. No caso de doação por entrega, o contato é uma etapa indispensável.
 
<!--
[Porta voz]-(Faz contato)
[Porta voz]-(Notifica)
(Notifica)>(Testemunha licença e hash)
(Notifica)>(Traz arquivos)
[Analista técnico]-(Notifica)
[Analista técnico]-(Analisa arquivos)
-->
![image](https://user-images.githubusercontent.com/1651447/196011288-77ddc555-1920-41ea-9959-c6ab48b91a0a.png)

Agentes Digital-guard e seus papeis no fluxo da preservação de dados:
* Porta-voz: entra em contato com os doadores, seja para motivar a doação, seja para certificar ou obter mais detalhes.
* Analista técnico: em geral limita-se à análise dos dados e testes dos procedimentos.

## 0. Preparo das jurisdições

Antes de receber pacotes, o projeto Preservation do país requer o preparo dos dados relativos às jurisdições e, no caso de dados sobre endereçamento, metadados descritivos do sistema de endereçamento.

Exemplo de metados de jurisdições: [preserv-BR/data/SP/jurisdictionLevel8.csv](https://github.com/digital-guard/preserv-BR/blob/main/data/SP/jurisdictionLevel8.csv). Os dados geográficos estáveis (mapas oficiais das jurisdições) são mantidos no *stableGeo* do país, por exemplo [stableGeo-BR](https://github.com/digital-guard/stableGeo-BR).

O responsável por essa etapa de "preparo do cadastro do país" é um Analista técnico.

## 1. Notificação do pacote e versão

O registro da doação é realizado em planilhas. Exemplo Brasil:
* Doadores em [preserv-BR/data/donor.csv](https://github.com/digital-guard/preserv-BR/blob/main/data/donor.csv)
* Pacotes em [preserv-BR/data/donatedPack.csv](https://github.com/digital-guard/preserv-BR/blob/main/data/donatedPack.csv).

A rigor a doação de um pacote refere-se a uma "nova versão do pacote". As versões são controladas pelo sistema git, e pelo contador de versões, a coluna `lst_vers` (*last version*). A primeira versão de um pacote pode  ser lançada a qualquer tempo. Em seguida, tal como os fascículos de uma revista, as versões só podem ser atualizadas e lançadas em intervalos periódicos predefinidos &mdash; em geral semestres, mas pode haver periodicidade mensal. 

Qualquer agente Digital-guard, Analista ou Porta-voz, pode notificar.

## 2. Registro da doação

A doação de um pacote fica caracterizada pelo acesso de um agente da Digital-guard aos dados publicamente doados. O agente pode vir a obter acesso de duas formas:

1. Acesso direto pela Web: download dos dados em endereço HTTP, HTTPS,  FTP ou SFTP.
2. Recebimento de encomenda: o agente recebe por e-mail (99% dos casos) ou a midia fisica (ex. DVD) pelo correio.  

Conforme o doador, pode ser um ou mais arquivos. No `make_conf.yaml` ficam registrados os seguintes dados básicos:

* `pack_id`: identificador do pacote, conforme planilha.
* `pkversion`: identificador da versão do pacote.
* `files`: conjunto de um ou mais arquivos, depois de submetidos a `sha256sum`.
    - `file`: nome do arquivo no formato `hash.ext`
    - `name`: nome origonal do arquivo ou nome atribuído.
    - `p`: identificador de parte, apenas um rótulo para facilitar a citação do arquivo nos demais metadados.
* `license_evidences`: metadados e hash do arquivo de evidências da licença.

```yaml
pack_id: 33.1
pkversion: 001

files:
- file: 8e7be760f94bb385bb1b6a47feee3afce9c0fcf48317b554834a5ac30bc5a0cf.zip
  name: Edifícios
  p: 1
- file: bae2054448855305db0fc855d2852cd5a7b369481cc03aeb809a0c3c162a2c04.zip
  name: Lotes
  p: 2
license_evidences:
  definition: [CC0-1.0, cc0]
  file: 679c1c29a07170adeaf8e29feb9d5e33375cff18813f431bf28f3f3bc31675ef.zip
```

## 3. Análise detalhada do pacote

Um agente especializado em análise de dados geográficos abre e avalia cada um dos arquivos, e conforme entende o seu conteúdo, adiciona ao `make_conf.yaml` toda a descrição. A principal contribuição do analista é o reconhecimento dos tipos de layer, e o detalhamento de cada um deles.

...

## 4. Homologação
Testes adicionais são realizados...

## 5. Preservação
Os dados são publicados em preservCutGeo (ex. [preservCutGeo-BR2021](https://github.com/digital-guard/preservCutGeo-BR2021))...
A partir de então, tanto os dados filtrados como os dados originais, entram para o programa de preservação digital de longo prazo (~20 anos).

...

----

## Resumindo através dos estados

Quando o pacote é construído, ela passa por diversos estados. Alguns deles podem ser realizados instantaneamente, outros requerem uma fila de serviços com diferentes agentes.

```mermaid
stateDiagram-v2
    [*] --> Notified:  donor and donation metadata
    Notified --> Registered: min make_conf
    Registered --> Notified: hash conflict
    Registered --> Analysed:  full make_conf
    Analysed --> Notified: req. new file
    Analysed --> Approved: tests [and revision]
    Approved --> Notified: req. new file
    Approved --> Preserved: publish
```

O 
