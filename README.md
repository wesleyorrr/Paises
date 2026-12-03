### Diagnóstico de qualidade dos dados — Projeto Países

**Origem:** comparação entre a planilha Excel (aba Bases) e a tabela Paises do SQL Server.

**Resultado:**
- Área: 10 divergências.
- Expectativa de vida: 3 divergências.
- Moeda: 10 divergências.
- Capital: 1 divergência.

**Observações:**
- As diferenças de área podem estar relacionadas ao arredondamento dos valores.
- As diferenças de expectativa de vida precisam de validação da fonte e do ano de referência.
- As moedas apresentam diferenças de padronização, pois o Excel contém códigos monetários.
- A capital dos Estados Unidos apresenta diferença de descrição.

**Decisão:** não realizar alterações nos dados antes da investigação e definição dos critérios de padronização.