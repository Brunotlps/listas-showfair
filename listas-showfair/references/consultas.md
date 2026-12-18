# Consultas prontas

Modelos para os pedidos mais comuns. Troque datas, cidade e limites pelo que a pessoa pediu. Todas são de leitura. Os resultados mostrados são fictícios, só para dar a forma.

## 1. De quando são os dados

```sql
select lista, atualizada_em, atualizada_em at time zone 'America/Porto_Velho' as hora_ji_parana, linhas
from listas.cargas
order by lista;
```

## 2. Corridas por dia e status, num período

```sql
select dia_escala, status, count(*) as corridas
from listas.corridas
where dia_escala between date '2026-12-01' and date '2026-12-07'
  and cidade_id = 10
group by dia_escala, status
order by dia_escala, status;
```

| dia_escala | status | corridas |
|---|---|---|
| 2026-12-01 | cancelada | 41 |
| 2026-12-01 | concluida | 187 |

## 3. Taxa de conclusão por dia

```sql
select dia_escala,
       count(*) as pedidas,
       count(*) filter (where status = 'concluida') as concluidas,
       round(100.0 * count(*) filter (where status = 'concluida') / nullif(count(*), 0), 1) as conclusao_pct
from listas.corridas
where dia_escala >= ((now() at time zone 'America/Porto_Velho') - interval '6 hours')::date - 14
  and cidade_id = 10
group by dia_escala
order by dia_escala;
```

O dia de hoje ainda está aberto: a taxa dele muda até as 05h59 de amanhã.

## 4. Por que as corridas não aconteceram

```sql
select resultado, count(*) as corridas
from listas.corridas
where dia_escala between date '2026-12-01' and date '2026-12-07' and cidade_id = 10
group by resultado
order by corridas desc;
```

Para o motivo escolhido no app, agrupe também por `motivo` (só nas canceladas).

## 5. Faturamento do período

```sql
select count(*) filter (where status = 'concluida') as concluidas,
       coalesce(sum(valor) filter (where status = 'concluida'), 0) as valor_das_concluidas,
       coalesce(sum(cobrado_passageiro) filter (where status = 'concluida'), 0) as cobrado,
       coalesce(sum(desconto_cupom) filter (where status = 'concluida'), 0) as descontos_de_cupom
from listas.corridas
where dia_escala between date '2026-12-01' and date '2026-12-07' and cidade_id = 10;
```

Diga qual coluna usou: na corrida concluída, `valor` é o preço cheio; `cobrado_passageiro` já tem o desconto do cupom.

## 6. Corridas por hora e por turno

```sql
select turno, hora_local, count(*) as pedidas, count(*) filter (where status = 'concluida') as concluidas
from listas.corridas
where dia_escala between date '2026-12-01' and date '2026-12-07' and cidade_id = 10
group by turno, hora_local
order by turno, hora_local;
```

## 7. Passageiros por situação

```sql
select cidade_nome, status_codigo, count(*) as passageiros
from listas.passageiros
group by cidade_nome, status_codigo
order by cidade_nome, passageiros desc;
```

## 8. Passageiros em dívida

Primeiro o tamanho:

```sql
select count(*) as em_divida, sum(saldo) as divida_total
from listas.passageiros
where status_codigo = 'em_divida';
```

Depois, se a pessoa quiser a lista para contato:

```sql
select passageiro_id, nome, telefone, saldo, corridas_pedidas
from listas.passageiros
where status_codigo = 'em_divida'
order by saldo
limit 50;
```

`em_divida` é saldo negativo em conta não excluída. Conta excluída com saldo negativo aparece com `status_codigo = 'excluida'`.

```sql
-- a dívida das contas excluídas, à parte
select count(*), sum(saldo) from listas.passageiros where status_codigo = 'excluida' and saldo < 0;
```

## 9. Quem mais usa

```sql
select passageiro_id, corridas_pedidas, corridas_canceladas, cancelamento_pct
from listas.passageiros
where cidade_id = 10
order by corridas_pedidas desc
limit 20;
```

Num período, conte em `listas.corridas`: `corridas_pedidas` é o total desde sempre.

```sql
select passageiro_id, count(*) filter (where status = 'concluida') as concluidas
from listas.corridas
where dia_escala >= date '2026-12-01' and cidade_id = 10
group by passageiro_id
order by concluidas desc
limit 20;
```

## 10. Motoristas por situação e etapa do cadastro

```sql
select situacao_codigo, coalesce(etapa_codigo, '(sem etapa)') as etapa, count(*) as motoristas
from listas.motoristas
where cidade_id = 10
group by situacao_codigo, etapa_codigo
order by situacao_codigo, motoristas desc;
```

Situações (rótulos provisórios): 15 aprovado, 16 rejeitado, 17 em análise, 18 suspenso, 19 pendente, 20 inativo; e `excluido`.

## 11. Documentos vencidos ou pendentes

```sql
select motorista_id, situacao_codigo, selo_cnh, selo_crlv, corridas_concluidas
from listas.motoristas
where situacao_codigo = '15'
  and (selo_cnh = 'vencida' or selo_crlv in ('pending', 'expired'))
order by corridas_concluidas desc;
```

Inclua `nome` e `telefone` se a pessoa for entrar em contato. `selo_cnh` vem em português (`valida`, `vencida`) e `selo_crlv` como o app grava (`regular`, `pending`, `expired`). Aprovado sem registro de CNH tem `selo_cnh` vazio: vale contar à parte. A consulta traz todas as cidades; acrescente `cidade_id = 10` para Ji-Paraná.

## 12. Produção por motorista no período

```sql
select c.motorista_id,
       count(*) filter (where c.status = 'concluida') as concluidas,
       sum(c.valor) filter (where c.status = 'concluida') as valor,
       sum(c.repasse) filter (where c.status = 'concluida') as repasse
from listas.corridas c
where c.dia_escala between date '2026-12-01' and date '2026-12-07'
  and c.motorista_id is not null
group by c.motorista_id
order by concluidas desc
limit 30;
```

Para o nome, junte com `listas.motoristas m on m.motorista_id = c.motorista_id`.

## 13. Uma corrida, um passageiro ou um motorista específico

Um comando por vez (o MCP costuma devolver só o resultado do último). O `select *` aqui é de propósito, porque a pessoa quer ver o registro inteiro.

```sql
select * from listas.corridas where corrida_id = 12345;
```

```sql
select * from listas.passageiros where passageiro_id = 678;
```

```sql
select corrida_id, dia_escala, status, valor from listas.corridas where passageiro_id = 678 order by corrida_id desc limit 30;
```

Busca por telefone: só os dígitos, comparando pelo final (`where telefone like '%999990000'`). Por CPF: só os dígitos (`where cpf = '00000000000'`).

## 14. Exportação: a lista inteira de passageiros de uma cidade

Para rodar no SQL Editor (ver "Exportação grande" no `SKILL.md`), sem `limit`:

```sql
select passageiro_id, nome, telefone, cpf, email, cidade_nome, status_codigo, saldo,
       corridas_pedidas, corridas_canceladas, avaliacao, cadastrado_em_utc
from listas.passageiros
where cidade_id = 10
order by passageiro_id;
```

E a contagem para conferir o arquivo:

```sql
select count(*) from listas.passageiros where cidade_id = 10;
```
