# Decisões de modelagem e ETL

Este documento registra de onde vieram os dados, como foram tratados no Power Query e como o modelo foi organizado, com o motivo de cada decisão.

## 1. Origem dos dados
**Fonte:** Portal da Transparência do Governo Federal (CGU), consulta de recursos recebidos por favorecido. Os registros vêm do SIAFI. Cada linha traz o mês do lançamento, o favorecido, a localidade, o órgão pagador e o valor recebido.

Por que esse dataset:
- **Dado público e oficial:** sem restrição de uso, citável e verificável.
- **Volume real:** 3,1 milhões de linhas justificam um modelo dimensional e otimizações que uma planilha não suportaria bem.
- **Hierarquias naturais:** órgão superior, órgão e unidade gestora formam três níveis de drill-down; UF e município dão a dimensão geográfica.
- **Base para segurança por perfil:** a divisão por UF, órgão e unidade permite simular gestores reais com RLS.
- **Privacidade:** o CPF já vem mascarado (por exemplo, `***.508.718-**`).

| Item | Detalhe |
|---|---|
| Ferramenta | Power BI Desktop, tabelas em modo Importar |
| Período | Jan e fev de 2024, 2025 e 2026 (202401 a 202602) |
| Volume | 3.126.112 lançamentos, 823.251 favorecidos, 36 órgãos superiores, 28 UFs (incluindo "EX", exterior) |

## 2. Transformações no Power Query
Todo o tratamento foi feito no Power Query.

| Etapa | O que foi feito | Por quê |
|---|---|---|
| Importação | Carga da base em uma única consulta (`fRecebimentos`), em modo Importar | Melhor velocidade e todas as funções DAX de inteligência de tempo |
| Tipos de dados | Código do favorecido como texto; códigos de órgão, órgão superior e unidade gestora como inteiro; Valor Recebido como decimal | O código do favorecido é CPF/CNPJ mascarado e tem zeros à esquerda, que se perderiam como número |
| Conversão de data | Período AAAAMM (ex.: 202401) convertido em data, sempre no dia 1 do mês | É preciso uma data real para relacionar com o calendário e calcular YTD, MoM e YoY |
| Dimensões | A partir da base, foram criadas `dFavorecido` (código e nome), `dLocalidade` (UF e município) e `dOrgao` (códigos e nomes de órgão superior, órgão e unidade gestora), com duplicatas removidas | Evita repetir textos longos em milhões de linhas e cria filtros reutilizáveis (modelo estrela) |
| Calendário | `dCalendario` criada em DAX, de 01/01/2024 a 31/12/2026, com Ano, Mês, Mês/Ano e AnoMês | A inteligência de tempo exige datas contínuas e uma tabela de datas própria |
| Ordenação | Mês/Ano classificado por AnoMês e Mês por Mês Número | Sem isso o texto ordena alfabeticamente (abr, ago, dez...) |
| Medidas | Tabela `medidas` dedicada, com coluna auxiliar oculta | Separa cálculo de dado e facilita a manutenção |
| Segurança | `rls_seguranca` importada de Excel (e-mail, perfil, UF, órgão e unidade), tudo como texto | Permite alterar acessos sem editar DAX; o texto permite usar `*` para "todos" |

### Tabela calendário (DAX)
```dax
dCalendario =
ADDCOLUMNS(
    CALENDAR(DATE(2024, 1, 1), DATE(2026, 12, 31)),
    "Ano", YEAR([Date]),
    "Mês Número", MONTH([Date]),
    "Mês", FORMAT([Date], "mmmm", "pt-BR"),
    "Mês/Ano", FORMAT([Date], "mmm/yyyy", "pt-BR"),
    "AnoMês", YEAR([Date]) * 100 + MONTH([Date])
)
```

## 3. Modelo dimensional (star schema)
O modelo segue o esquema estrela: uma tabela fato no centro e dimensões ao redor, com relacionamentos de um para muitos e filtro em uma só direção. Isso deixa os filtros previsíveis e as medidas simples.

![Modelo dimensional](modelo_dimensional.png)

```mermaid
erDiagram
    dCalendario ||--o{ fRecebimentos : "Date -> data do lançamento"
    dFavorecido ||--o{ fRecebimentos : "Código Favorecido"
    dOrgao ||--o{ fRecebimentos : "Código Órgão"
    dLocalidade ||--o{ fRecebimentos : "Sigla UF"
```

| Tabela | Tipo | Granularidade | Relacionamento |
|---|---|---|---|
| `fRecebimentos` | Fato | 1 linha por lançamento (3.126.112) | Lado "muitos" de todas as dimensões |
| `dCalendario` | Dimensão | 1 linha por dia (2024 a 2026) | Date → data do lançamento |
| `dFavorecido` | Dimensão | 1 linha por favorecido (823.251) | Código Favorecido |
| `dOrgao` | Dimensão | 36 linhas | Código Órgão |
| `dLocalidade` | Dimensão | 28 linhas | Sigla UF |
| `medidas` | Medidas | Sem dados | Sem relacionamento |
| `rls_seguranca` | Segurança | 6 linhas | Sem relacionamento: é consultada pelo DAX |

### Justificativas
- **Granularidade da fato:** uma linha por lançamento, o nível mais detalhado disponível, que permite agregar para qualquer nível sem perder informação.
- **Fato e dimensões:** o valor recebido é o fato numérico; favorecido, localidade, órgão e data descrevem o contexto e viraram dimensões.
- **Desnormalização:** órgão superior, órgão e unidade gestora ficaram juntos em `dOrgao` para formar a hierarquia de drill-down sem cadeias de relacionamentos.
- **Filtro em uma direção:** evita ambiguidade e mantém o desempenho com 3 milhões de linhas.
