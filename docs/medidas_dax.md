# Medidas DAX

Foram criadas 13 medidas, todas na tabela `medidas`: 5 básicas, 3 de inteligência de tempo e 5 com `CALCULATE` e modificadores de filtro. As mais complexas têm comentários no código do `.pbip`.

## Medidas básicas
| Medida | DAX | Por que existe |
|---|---|---|
| Total Recebido | `SUM(fRecebimentos[Valor Recebido])` | Medida-base: todas as outras partem dela |
| Média por Lançamento | `AVERAGE(fRecebimentos[Valor Recebido])` | Mostra o ticket médio dos pagamentos |
| Qtd Lançamentos | `COUNTROWS(fRecebimentos)` | Mede o volume de operações |
| Qtd Favorecidos | `DISTINCTCOUNT(fRecebimentos[Código Favorecido])` | Conta quem recebeu, sem repetir |
| Maior Recebimento | `MAX(fRecebimentos[Valor Recebido])` | Detecta lançamentos fora do padrão |

## Inteligência de tempo

**Total Recebido YTD**: acumulado do ano, reiniciado a cada janeiro.
```dax
CALCULATE([Total Recebido], DATESYTD(dCalendario[Date]))
```

**Variação MoM %**: compara com o mês anterior. O `IF` evita variação sem base.
```dax
VAR Atual = [Total Recebido]
VAR Anterior = CALCULATE([Total Recebido], DATEADD(dCalendario[Date], -1, MONTH))
RETURN
    IF(NOT ISBLANK(Atual) && NOT ISBLANK(Anterior),
        DIVIDE(Atual - Anterior, Anterior))
```

**Variação YoY %**: compara o mesmo período do ano anterior.
```dax
VAR Atual = [Total Recebido]
VAR AnoAnt = CALCULATE([Total Recebido], SAMEPERIODLASTYEAR(dCalendario[Date]))
RETURN
    IF(NOT ISBLANK(Atual) && NOT ISBLANK(AnoAnt),
        DIVIDE(Atual - AnoAnt, AnoAnt))
```

## CALCULATE com modificadores de filtro

**Total Geral**: denominador fixo para percentuais.
```dax
CALCULATE([Total Recebido], REMOVEFILTERS())
```

**Total Acima de 10 mil**: isola os lançamentos de maior valor.
```dax
CALCULATE([Total Recebido], fRecebimentos[Valor Recebido] > 10000)
```

**Total Centro-Oeste**: peso da região. `KEEPFILTERS` respeita o slicer de UF.
```dax
CALCULATE([Total Recebido],
    KEEPFILTERS(dLocalidade[Sigla UF] IN {"DF", "GO", "MT", "MS"}))
```

**Total Órgão Superior**: total do órgão superior da linha, ignorando órgão e unidade.
```dax
CALCULATE([Total Recebido],
    ALLEXCEPT(fRecebimentos,
        fRecebimentos[Nome Órgão Superior],
        fRecebimentos[Código Órgão Superior]))
```

**% do Órgão Superior**: participação de cada órgão ou unidade dentro do seu órgão superior.
```dax
DIVIDE([Total Recebido], [Total Órgão Superior])
```
