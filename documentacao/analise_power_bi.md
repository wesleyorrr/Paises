# Projeto Países — Análise no Power BI

## 1. Objetivo do Projeto

O objetivo deste projeto é desenvolver um dashboard interativo
para análise comparativa de 10 países, utilizando indicadores
demográficos, econômicos e de desenvolvimento humano.

O projeto busca transformar dados em informações visuais,
facilitando a identificação de padrões, comparações e
indicadores relevantes.

## 2. Tecnologias Utilizadas

- Microsoft Power BI
- SQL Server
- SQL Server Management Studio (SSMS)
- DAX
- Power Query

## 3. Modelagem de Dados

Foi estabelecido um relacionamento entre as tabelas
Continentes e Paises.

- Tabela principal: Continentes
- Chave primária: Id
- Tabela relacionada: Paises
- Chave estrangeira: ContinenteId
- Cardinalidade: Um para muitos (1:*)
- Direção do filtro: Única

Esse relacionamento permite agrupar e analisar os países
de acordo com seus respectivos continentes.

## 4. Medidas DAX

Foram criadas as seguintes medidas:

### Total de Países

DISTINCTCOUNT(Paises[Pais])

Conta a quantidade de países distintos.

### População Total

SUM(Paises[Populacao_Milhoes])

Calcula a soma da população dos países, em milhões.

### PIB Total

SUM(Paises[PIB_Trilhoes])

Calcula a soma do PIB dos países, em trilhões de dólares.

### IDH Médio

AVERAGE(Paises[IDH])

Calcula a média do Índice de Desenvolvimento Humano
dos países analisados.

### IDH Médio por Continente

AVERAGE(Paises[IDH])

Permite analisar o IDH médio considerando o continente
selecionado no visual.
## 5. Principais Resultados e Análises

O dashboard permitiu realizar comparações entre os 10 países da base de dados.

Principais resultados identificados:

- **Maior população:** China, com 1.412 milhões de habitantes.
- **Maior PIB:** Estados Unidos, com US$ 26,90 trilhões.
- **Maior IDH:** Austrália, com 0,951.
- **Maior IDH médio por continente:** Oceania, considerando os países da amostra.
- **Maior PIB agregado por continente na amostra:** América do Norte.

Foram desenvolvidas visualizações para comparar população, PIB e IDH, além de rankings e indicadores gerais.

## 6. Limitações da Análise

- A base possui somente 10 países.
- A amostra não representa necessariamente todos os países ou continentes.
- Os resultados dependem dos dados disponíveis na base.
- Os valores não devem ser interpretados como totais oficiais dos continentes.
- Não foi estabelecido um ano de referência para todos os indicadores.

## 7. Conclusão

O projeto permitiu aplicar conceitos de modelagem de dados, relacionamentos entre tabelas, criação de medidas DAX e desenvolvimento de dashboards no Power BI.

A solução transforma dados estruturados em indicadores e visualizações que facilitam a análise comparativa entre países.

O projeto também proporcionou prática em interpretação de resultados e comunicação de informações por meio de dados.