# Dados

## Origem
Portal da Transparência do Governo Federal, mantido pela Controladoria-Geral da União (CGU), na consulta de **recursos recebidos por favorecido**. Os registros vêm do SIAFI, o sistema de execução financeira da União. Cada linha traz o mês do lançamento, o favorecido, a localidade, o órgão pagador e o valor recebido.

- **Link do dataset:** (https://portaldatransparencia.gov.br/download-de-dados/despesas-favorecidos)
- **Site:** https://portaldatransparencia.gov.br
- **Data de obtenção:** 07/12/2026
- **Licença / uso:** dados públicos do Governo Federal, divulgados conforme a Lei de Acesso à Informação (Lei nº 12.527/2011). 

## Conteúdo usado
- Período: jan e fev de 2024, 2025 e 2026.
- 3.126.112 lançamentos, 823.251 favorecidos, 36 órgãos superiores e 28 UFs (incluindo "EX", exterior).

## Privacidade
O CPF dos favorecidos já vem mascarado na origem (por exemplo, `***.508.718-**`), então não há tratamento adicional de dados pessoais.

## Por que os arquivos não estão no repositório
A base tem mais de 3 milhões de linhas e pode ultrapassar o limite de 100 MB por arquivo do GitHub. Para reproduzir, baixe os dados no link acima e aponte o caminho nas consultas do Power Query.

A tabela `rls_seguranca` (e-mail, perfil, UF, órgão e unidade) é um Excel pequeno, com e-mails fictícios de teste.
