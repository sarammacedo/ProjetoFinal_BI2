# Dashboard de Recebimentos de Recursos Federais

Projeto Final de BI II (CEUB): solução de Business Intelligence de ponta a ponta em Power BI, do problema de negócio ao dashboard com segurança por perfil.

## Problema de negócio (resumo)
Acompanhar quanto cada órgão federal pagou a favorecidos, por período, UF, órgão e unidade gestora, e entender a quem o dinheiro chega e como se distribui no território. Detalhes em [`docs/problema_de_negocio.md`](docs/problema_de_negocio.md).

## Dataset
- **Fonte:** Portal da Transparência do Governo Federal (CGU), consulta de recursos recebidos por favorecido (dados do SIAFI).
- **Link:** https://portaldatransparencia.gov.br
- **Período:** jan e fev de 2024, 2025 e 2026 (AAAAMM de 202401 a 202602).
- **Volume:** 3.126.112 lançamentos, 823.251 favorecidos, 36 órgãos superiores, 28 UFs.
- Mais detalhes em [`data/README.md`](data/README.md).

## Principais KPIs
| KPI | Medida DAX |
|---|---|
| Total recebido | `Total Recebido` |
| Acumulado do ano | `Total Recebido YTD` |
| Variação mês a mês | `Variação MoM %` |
| Variação ano a ano | `Variação YoY %` |
| Favorecidos distintos | `Qtd Favorecidos` |
| Participação no órgão superior | `% do Órgão Superior` |
| Peso do Centro-Oeste | `Total Centro-Oeste` / `Total Geral` |

Definições completas e OKRs em [`docs/kpis_okrs.md`](docs/kpis_okrs.md).

## Dashboard
Três páginas: **Visão Executiva**, **Análise Operacional** e **Drill-Down**. Descrição em [`docs/dashboard_e_insights.md`](docs/dashboard_e_insights.md).

## Como abrir o projeto
1. Instale o Power BI Desktop e ative **Arquivo > Opções > Recursos em versão prévia > Power BI Project (.pbip) save option**.
2. Clone este repositório: `git clone https://github.com/sarammacedo/ProjetoFinal_BI2.git`
3. Abra o arquivo `pbip/FinalBI2PB.pbip` no Power BI Desktop.
4. Se o Power BI pedir, aponte o caminho dos arquivos de dados conforme [`data/README.md`](data/README.md).
5. Para testar a segurança, use **Modelagem > Exibir como** (ver [`docs/rls.md`](docs/rls.md)).

## Documentação
| Arquivo | Conteúdo |
|---|---|
| [`docs/problema_de_negocio.md`](docs/problema_de_negocio.md) | Contexto, problema, stakeholders, hipóteses, critério de sucesso |
| [`docs/kpis_okrs.md`](docs/kpis_okrs.md) | KPIs e OKRs |
| [`docs/decisoes_de_modelagem.md`](docs/decisoes_de_modelagem.md) | Star schema, ETL no Power Query e justificativas |
| [`docs/medidas_dax.md`](docs/medidas_dax.md) | As 13 medidas DAX |
| [`docs/rls.md`](docs/rls.md) | Papéis de segurança, filtros e testes |
| [`docs/dashboard_e_insights.md`](docs/dashboard_e_insights.md) | Páginas, design, insights e limitações |
| `apresentacao/slides.pdf` | Slides da apresentação |

## Autores
- Sara Macedo
- Claudio Melo
- Samuel Aleixo

