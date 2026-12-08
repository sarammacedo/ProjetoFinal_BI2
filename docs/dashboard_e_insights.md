# Dashboard, insights e limitações

## Páginas
| Página | Propósito | Principais visuais |
|---|---|---|
| Visão Executiva | Responder "quanto recebemos e como evoluiu?" | Cartões de Total, YTD, MoM, YoY e favorecidos; evolução mensal com acumulado; Top 10 órgãos superiores |
| Análise Operacional | Responder "onde e de que forma?" | Cartões de volume, média, maior valor e acima de 10 mil; total por UF; mix por origem; peso do Centro-Oeste |
| Drill-Down | Responder "de quem veio esse valor?" | Matriz Órgão Superior › Órgão › Unidade Gestora por mês; Top 10 favorecidos |

### Decisões de design
- **Template visual:** fundo e cards de vidro desenhados no PowerPoint e exportados como imagem (1280 × 720) para cada página. Azul claro e liso, texto em azul-marinho, para leitura sóbria.
- **Slicers:** quatro por página, em lista suspensa e nomeados no topo, perto dos KPIs que filtram.
- **Navegação:** botões transparentes sobre as três pílulas do cabeçalho, com ação de navegação de página.
- **Drill:** a matriz tem hierarquia expansível, e é possível chegar à página Drill-Down por drill-through a partir do órgão superior.

### Página Análise Operacional
![Página Análise Operacional](img/dashboard_analise_operacional.png)

> ADICIONAR prints das páginas Visão Executiva e Drill-Down em `docs/img/` e referenciar aqui.

## Insights
Valores lidos no relatório, com os slicers em "Todos", sobre todo o período carregado.

| Indicador | Valor | Leitura |
|---|---|---|
| Total recebido | R$ 781,68 bi | Soma líquida de jan e fev de 2024, 2025 e 2026 |
| Qtd. de lançamentos | 3,13 mi | Alto volume de operações pequenas e grandes |
| Média por lançamento | R$ 250,05 mil | Puxada por poucos lançamentos gigantes |
| Maior recebimento | R$ 414,08 bi | Um único lançamento equivale a cerca de 53% do total |
| Centro-Oeste no total | cerca de 65% | A maior parte do dinheiro aparece em DF/GO/MT/MS |

- **O total é dominado por poucos lançamentos.** A média de R$ 250 mil esconde a distribuição real: um lançamento de R$ 414 bi pesa mais que milhões de pagamentos comuns. Para analisar o dia a dia, vale filtrar os maiores valores.
- **Quem mais recebe são intermediários financeiros.** O Top 10 de favorecidos é liderado por operações como pagamento da dívida interna, benefícios do INSS, repasses do Tesouro e fundos de participação, com bancos públicos na lista. O ranking mostra o fluxo do dinheiro, não o beneficiário final.
- **A geografia reflete a sede do pagamento.** O Distrito Federal concentra a maior fatia, com o Rio de Janeiro em segundo e as demais UFs muito abaixo. Isso é coerente com pagamentos centralizados em Brasília, e não com o local onde o recurso é aplicado.
- **O mix por origem é equilibrado.** Quatro origens dividem o total, com participações de 32,3%, 27,2%, 20,8% e 19,7%.
- **Há sinal de lançamentos negativos.** O total acima de R$ 10 mil (R$ 3,69 tri) é maior que o total geral (R$ 781,68 bi). Isso só ocorre se existirem valores negativos, como estornos ou devoluções, que reduzem o total líquido. Vale conferir esses registros antes de apresentar o total como "valor pago".
- **O período é curto para tendências.** Com dois meses por ano, o MoM só existe em fevereiro e o YoY só em 2025 e 2026.

## Limitações e melhorias
- **Granularidade das dimensões:** `dOrgao` (36 linhas) e `dLocalidade` (28 linhas) têm uma linha por órgão superior e por UF. Por isso os slicers de órgão, unidade e município usam as colunas da fato. Uma dimensão completa, com uma linha por unidade gestora e por município, seria o próximo passo.
- **Valores negativos:** separar estornos de pagamentos em uma coluna de tipo de lançamento deixaria os totais mais claros.
- **Publicação:** após publicar no serviço do Power BI, atribuir os usuários reais a cada papel em Modelo semântico › Segurança.
