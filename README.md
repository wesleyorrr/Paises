# Diagnóstico de Qualidade dos Dados — Projeto Países

## 1. Objetivo

Verificar a consistência das informações do Projeto Países por meio da comparação entre os dados da planilha Excel (aba `Bases`) e os registros armazenados na tabela `Paises`, no SQL Server.

## 2. Resultados da comparação

Durante a validação, foram identificadas diferenças nos seguintes campos:

| Campo | Divergências identificadas |
|---|---:|
| Área (km²) | 10 |
| Expectativa de vida | 3 |
| Moeda | 10 |
| Capital | 1 |

## 3. Análise das divergências

- **Área (km²):** foram identificadas diferenças que podem estar relacionadas ao nível de precisão ou arredondamento dos valores.
- **Expectativa de vida:** as divergências exigem consulta às fontes originais e verificação dos respectivos anos de referência.
- **Moeda:** foram observadas diferenças de padronização entre as representações utilizadas nas duas bases.
- **Capital:** foi identificada uma diferença na descrição da capital dos Estados Unidos.

## 4. Decisão técnica

As divergências foram registradas e analisadas antes de qualquer alteração nos dados.

Não foram realizadas correções numéricas sem comprovação por fontes confiáveis. As padronizações foram limitadas aos campos em que foi possível realizar ajustes seguros, preservando a integridade das informações.

## 5. Conclusão

A comparação entre Excel e SQL Server permitiu identificar inconsistências e avaliar a qualidade dos dados antes de sua utilização nas etapas de análise.

Esse processo reforça a importância da validação, da padronização e da rastreabilidade das informações em projetos de análise de dados.

**Tecnologias utilizadas:** Microsoft Excel, Python, Pandas e SQL Server.
