# KPIs e OKRs

> RASCUNHO: os KPIs vêm das medidas já criadas. As metas e os prazos dos OKRs são uma proposta: ajustem ao que a dupla considera realista.

## KPIs
| # | KPI | Fórmula | Unidade | Meta | Justificativa |
|---|---|---|---|---|---|
| 1 | Total Recebido | `SUM(fRecebimentos[Valor Recebido])` | R$ | Acompanhamento, sem meta fixa | Medida-base: responde quanto foi pago. |
| 2 | Total Recebido YTD | `Total Recebido` acumulado desde janeiro do ano | R$ | Acompanhamento | Mostra o ritmo de pagamento dentro do ano. |
| 3 | Variação MoM % | (Atual − mês anterior) / mês anterior | % | Acompanhamento | Detecta variações bruscas entre meses. |
| 4 | Variação YoY % | (Atual − mesmo período do ano anterior) / ano anterior | % | Acompanhamento | Compara anos sem efeito de sazonalidade. |
| 5 | Qtd Favorecidos | `DISTINCTCOUNT(Código Favorecido)` | nº de favorecidos | Acompanhamento | Mostra a abrangência: quantos receberam, sem repetir. |
| 6 | % do Órgão Superior | `Total Recebido / Total Órgão Superior` | % | Acompanhamento | Mostra a participação de cada órgão ou unidade dentro do órgão superior. |
| 7 | Peso do Centro-Oeste | `Total Centro-Oeste / Total Geral` | % | Acompanhamento | Mede a concentração geográfica (DF, GO, MT, MS). |

## OKR 1: Dar à diretoria uma visão clara e confiável do dinheiro pago pela União

| Key Result | KPI vinculado |
|---|---|
| KR1: Refletir 100% dos meses fechados de 2027 no dashboard até o 10º dia útil do mês seguinte (12 de 12 meses) | Total Recebido, Total Recebido YTD |
| KR2: Apresentar a variação MoM e YoY em 100% das reuniões mensais de acompanhamento de 2027 | Variação MoM %, Variação YoY % |
| KR3: Revisar, a cada trimestre de 2027, os 10 maiores favorecidos e classificar cada um como intermediário ou beneficiário final | Qtd Favorecidos |

## OKR 2: Reduzir o risco de leitura distorcida dos totais

| Key Result | KPI vinculado |
|---|---|
| KR1: Classificar 100% dos lançamentos negativos (estornos e devoluções) em uma coluna de tipo de lançamento até 31/03/2027 | Total Recebido |
| KR2: Reconciliar o peso do Centro-Oeste e o % por órgão superior com o total geral (diferença igual a zero) em 100% das cargas mensais de 2027 | Peso do Centro-Oeste, % do Órgão Superior |
| KR3: Revisar os 10 maiores lançamentos de cada período e documentar a causa de cada um até 30/04/2027 | Total Recebido |
