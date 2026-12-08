# Segurança por perfil (RLS)

A segurança usa a tabela `rls_seguranca`, que liga cada e-mail ao recorte de UF, órgão e unidade que a pessoa pode ver. O símbolo `*` significa "sem restrição naquela coluna". As restrições se combinam: quanto mais colunas preenchidas, mais estreito o recorte.

## Papéis
Foram implementados 2 papéis, simulando perfis reais do negócio.

| Papel | Regra | Mecanismo |
|---|---|---|
| Diretor | Enxerga todos os dados | Papel sem filtro |
| Gestor | Vê só a UF, o órgão e a unidade da linha do seu e-mail em `rls_seguranca` | RLS dinâmico com `USERPRINCIPALNAME()` em `fRecebimentos`, `dLocalidade` e `dOrgao` |

## Filtro DAX do papel Gestor (tabela `fRecebimentos`)
```dax
COUNTROWS(FILTER(rls_seguranca,
    rls_seguranca[Email] = USERPRINCIPALNAME()
    && (rls_seguranca[Sigla UF] = "*" || rls_seguranca[Sigla UF] = fRecebimentos[Sigla UF])
    && (rls_seguranca[Código Órgão] = "*"
        || rls_seguranca[Código Órgão] = FORMAT(fRecebimentos[Código Órgão], "0"))
    && (rls_seguranca[Código Unidade Gestora] = "*"
        || rls_seguranca[Código Unidade Gestora] = FORMAT(fRecebimentos[Código Unidade Gestora], "0"))
)) > 0
```
O mesmo critério foi aplicado a `dLocalidade` e `dOrgao`, para que os slicers listem só as UFs e os órgãos permitidos.

## Como foi testado
O teste foi feito em **Modelagem › Exibir como**, escolhendo o papel e "Outro usuário" com o e-mail simulado. Os e-mails de teste (como `unidade.df@empresa.com`) são fictícios.

### Evidências (prints do "Exibir como")

**Papel Diretor:** vê todos os dados (Total Recebido de R$ 781,68 bi, com os filtros em "Todos").

![Papel Diretor](img/rls_diretor.png)

**Papel Gestor, usuário sem permissão cadastrada:** o e-mail do usuário não consta em `rls_seguranca`, então nenhuma linha é liberada e os cartões ficam em branco. Isso mostra que o acesso é negado por padrão.

![Papel Gestor sem acesso](img/rls_gestor_sem_acesso.png)

**Papel Gestor, usuário com permissão cadastrada:** o e-mail consta em `rls_seguranca`, e o Total Recebido cai de R$ 781,68 bi (Diretor) para R$ 720,37 mi, mostrando só o recorte autorizado.

![Papel Gestor com acesso](img/rls_gestor.png)

## Após publicar
No serviço do Power BI, atribuir os usuários reais a cada papel em Modelo semântico › Segurança.
