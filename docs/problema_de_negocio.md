# Problema de negócio

> RASCUNHO: revisem e ajustem com as palavras de vocês. Esta seção tem no máximo 2 páginas.

## Contexto
Somos a equipe de BI de uma área de acompanhamento financeiro e transparência do Governo Federal. A área precisa prestar contas sobre os pagamentos feitos pelos órgãos federais e, para isso, usa os dados do SIAFI divulgados no Portal da Transparência (CGU). Hoje a informação é consultada em planilhas e extrações separadas, com milhões de linhas, o que dificulta enxergar o quadro geral e responder perguntas simples.

## Problema de negócio
**Quanto cada órgão federal pagou a favorecidos, em que período, em quais UFs e unidades gestoras, e a quem esse dinheiro chegou?**

A área precisa de uma visão única e confiável que mostre o total pago e sua evolução, a distribuição por órgão e território e os maiores favorecidos, além de permitir descer até a unidade gestora. Também precisa que cada gestor veja apenas o recorte pelo qual é responsável.

## Stakeholders
| Perfil | Uso do dashboard | Papel de segurança |
|---|---|---|
| Diretor | Visão executiva: total, evolução, órgãos de maior peso | Diretor (vê tudo) |
| Gestor de UF, órgão ou unidade | Acompanha somente a sua UF, órgão e unidade | Gestor (RLS dinâmico) |

## Hipóteses iniciais
1. Poucos órgãos superiores concentram a maior parte do valor pago.
2. Os pagamentos se concentram no Distrito Federal, por serem centralizados em Brasília.
3. Poucos lançamentos de valor muito alto puxam o total e a média.
4. Os maiores favorecidos são intermediários financeiros (bancos, fundos e repasses), e não o beneficiário final.
5. Existem estornos ou devoluções (valores negativos) que alteram o total líquido.

## Critério de sucesso
O projeto entrega valor se:
- o Diretor responde "quanto recebemos e como evoluiu?" em poucos segundos, na Visão Executiva;
- é possível descer de órgão superior a órgão e unidade gestora e chegar aos maiores favorecidos;
- cada perfil enxerga somente os dados permitidos, comprovado com "Exibir como";
- os números do dashboard batem com o total da base de origem;
- as limitações e os pontos de atenção dos dados (concentração, negativos) ficam explícitos.
