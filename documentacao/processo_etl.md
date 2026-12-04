# Processo ETL — Projeto Países

## 1. Objetivo

Desenvolver um processo ETL utilizando Python, Pandas e SQL Server para extrair, transformar, validar e atualizar dados de países.

## 2. Tecnologias utilizadas

- Python
- Pandas
- SQL Server Express
- SQL Server Management Studio (SSMS)
- SQLAlchemy
- PyODBC
- Excel

## 3. Extração dos dados

Os dados foram extraídos de duas fontes locais:

- Planilha Excel, aba `Bases`.
- Banco SQL Server, tabela `Paises`, relacionada à tabela `Continentes`.

Foram utilizados Pandas e SQLAlchemy para realizar a leitura e integração dos dados.

## 4. Tratamento e qualidade dos dados

Foram realizadas as seguintes verificações:

- Valores ausentes: nenhum encontrado.
- Registros duplicados: nenhum encontrado.
- Tipos de dados: conferidos.
- Valores numéricos: validados.
- Padronização dos nomes das colunas.
- Comparação dos registros entre Excel e SQL Server.

## 5. Identificação das divergências

Foram identificadas diferenças nos seguintes campos:

| Campo | Divergências |
|---|---:|
| Área (km²) | 10 |
| Expectativa de vida | 3 |
| Moeda | 10 |
| Capital | 1 |

A planilha não apresentava fontes nem ano de referência. Por isso, os valores numéricos divergentes foram preservados, sem correção arbitrária.

## 6. Transformação dos dados

Foram padronizados:

- Nomes das moedas, incluindo códigos ISO 4217.
- Nome da capital dos Estados Unidos: Washington, D.C.

As transformações foram realizadas inicialmente em uma cópia do DataFrame, preservando os dados originais.

## 7. Carga e atualização no SQL Server

Foi realizada uma atualização controlada na tabela `Paises`.

Somente as colunas `Moeda` e `Capital` foram atualizadas.

A operação utilizou transação SQL com `BEGIN TRANSACTION` e confirmação por `COMMIT`.

Foram preservados os identificadores dos países e seus relacionamentos com os continentes.

## 8. Validação final

Após a atualização, os dados foram consultados novamente pelo Python.

Resultado da validação:

- Registros no SQL Server: 10.
- Países únicos: 10.
- Duplicações: nenhuma.
- Moedas e capitais: padronizadas e conferidas.

## 9. Conclusão

O processo demonstrou a aplicação de extração, transformação, validação e atualização de dados utilizando Python, Pandas e SQL Server.

Também foram identificadas limitações relacionadas à ausência de fontes e datas de referência, reforçando a importância da qualidade, rastreabilidade e documentação dos dados.