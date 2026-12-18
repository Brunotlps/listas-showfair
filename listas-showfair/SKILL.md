---
name: listas-showfair
description: Como ler as listas da Showfair (corridas, passageiros e motoristas, uma linha por registro) no Supabase pelo MCP, com o dicionário das colunas, as regras do negócio, boas práticas de consulta e o passo a passo de exportações grandes. Use esta skill sempre que a pessoa perguntar sobre corridas, viagens, passageiros, clientes, motoristas, veículos, placas, cancelamentos, saldo, dívida, cadastro ou CNH da Showfair, pedir números, rankings, listas ou planilhas desses dados, ou mencionar o esquema listas, mesmo que não fale em skill, em SQL nem em Supabase.
---

# Listas da Showfair

A Showfair mantém três listas no Supabase, no esquema `listas`, com uma linha por registro do app, e uma tabela de controle, `listas.cargas`:

| Tabela | Uma linha por | Chave |
|---|---|---|
| `listas.corridas` | corrida pedida, com qualquer status | `corrida_id` |
| `listas.passageiros` | conta de passageiro | `passageiro_id` |
| `listas.motoristas` | conta de motorista | `motorista_id` |
| `listas.cargas` | lista (de quando são os dados) | `lista` |

Elas são regravadas inteiras a cada 30 minutos por um job. Contas internas e de teste já vêm fora. As três trazem dado pessoal: nome e telefone em todas; CPF e e-mail em passageiros e motoristas; placa em corridas e motoristas.

Esta skill é um guia, não um conjunto de travas. Quem decide como usar o MCP é a pessoa: sugira o caminho que costuma dar certo, explique o porquê em uma frase quando for útil e siga a escolha dela.

## Antes da primeira resposta

Vale olhar de quando são os dados e dizer isso junto com a resposta, porque a lista pode estar parada se uma carga falhou:

```sql
select lista, atualizada_em, linhas from listas.cargas order by lista;
```

`atualizada_em` está em UTC. Ji-Paraná é UTC−4 (17:03 UTC = 13:03 em Ji-Paraná). Se a data for de mais de uma hora atrás, avise que os números podem estar defasados.

Se o conector do Supabase tiver ferramentas de escrita (por exemplo, de aplicar migração) ou você não souber em que modo ele está, comente isso uma vez: uma consulta escrita errado poderia alterar o banco de produção, e as listas só precisam de leitura. Não teste escrevendo. Depois siga normalmente.

**As listas são uma cópia do app.** O job regrava tudo a cada 30 minutos. Alterar ou apagar uma linha aqui não muda nada no app e some na carga seguinte; nesse meio-tempo a lista fica dizendo uma coisa que não é verdade. Se a pessoa pedir para alterar, corrigir ou apagar um registro, explique isso uma vez e diga que a mudança de verdade é feita no administrativo do app. Se ela quiser a alteração na lista mesmo assim, a decisão é dela.

## Onde estão as coisas

- As listas ficam no esquema `listas`. O esquema não é o `public`, então escreva sempre `listas.corridas`, e ao listar tabelas pelo MCP peça o esquema `listas`.
- `listas.entrada_corridas`, `entrada_passageiros` e `entrada_motoristas` são a área de chegada do job: podem estar vazias ou pela metade. Para responder, prefira as três tabelas principais.
- Os outros esquemas do banco (`public`, `analytics`, `raw`, `staging`…) são do painel da Showfair e seguem outras regras, que esta skill não cobre. Se a pergunta levar para lá, diga que está saindo das listas e que a leitura pode não ser a que parece.
- Cada coluna tem um comentário no banco com a regra dela. O dicionário completo está em `references/dicionario.md`: leia antes de montar uma consulta que dependa do significado de uma coluna (status, valor, saldo, veículo, selos).

## Regras do negócio que mudam a resposta

- **Dia de escala.** O dia da operação vai das 06h às 05h59 do dia seguinte, na hora de Ji-Paraná. Uma corrida pedida às 02h de 20/10 é do dia 19/10. Para "ontem", "esta semana" ou qualquer período, a coluna certa quase sempre é `dia_escala`, e não a data de `criada_em_utc`. Se a pessoa quiser o dia de calendário (00h às 23h59), use a data de `criada_em_local` e diga qual dos dois usou. O dia de escala de agora é `((now() at time zone 'America/Porto_Velho') - interval '6 hours')::date`; ontem é esse valor menos 1. Evite `current_date` sozinho: o banco está em UTC e vira o dia às 20h de Ji-Paraná. O dia de escala de hoje ainda está aberto, então os números dele mudam até as 05h59 de amanhã.
- **Dois jeitos de classificar a corrida.** `status` tem 7 estados (cancelada, concluida, em_andamento, motorista_chegou, a_caminho, nao_comecou, procurando_motorista). `resultado` é a regra do painel, com 5 valores, e separa os cancelamentos (após o aceite, pelo passageiro, sem motorista). Para "quantas foram concluídas", tanto faz; para "por que foram canceladas", use `resultado`. Dois cuidados: `em_andamento` em `status` é passageiro a bordo, e em `resultado` é qualquer corrida ainda aberta; e `resultado = 'cancelada_pelo_passageiro'` quer dizer cancelada antes de haver motorista confirmado. Para "quem cancelou", a coluna é `cancelado_por`.
- **Dois valores em reais.** `valor` é o valor da corrida na regra das listas (0 na cancelada, vazio na corrida em aberto). `gmv_cheio` é o preço cheio antes do cupom, preenchido em qualquer status. `cobrado_passageiro` é o que ele pagou de fato, já com o desconto do cupom. Para "quanto faturou", uma boa resposta mostra os dois lados das concluídas: a soma de `valor` (preço cheio) e a de `cobrado_passageiro` (o que entrou), dizendo qual é qual.
- **Conta excluída continua na lista**, com `status_codigo = 'excluida'` (passageiro) ou `situacao_codigo = 'excluido'` (motorista). Telefone com 13 a 15 dígitos é o número que o app põe no lugar na exclusão.
- **Cidade.** `cidade_id = 10` é Ji-Paraná. `cidade_id` vazio existe: a conta ou a corrida não tem cidade no cadastro. As listas trazem todas as cidades; se a pergunta não disser qual, pergunte ou diga que respondeu para todas. `dia_escala`, `hora_local` e `turno` seguem a hora de Ji-Paraná também nas outras cidades.
- **CPF.** A coluna `cpf` traz só os dígitos do documento do cadastro. Quase sempre são 11; uma parte pequena tem 14 (costuma ser CNPJ) ou outro tamanho. Nem todo valor é um CPF válido; avise quando isso importar para o que a pessoa vai fazer.
- **Telefone.** Vem só com os dígitos, do jeito que está no cadastro; não há garantia de formato (com ou sem código do país). Ao buscar por um número, compare pelo final (`telefone like '%999990000'`).
- **Códigos.** Serviço, pagamento, situação e etapa vêm como código; os rótulos estão no dicionário. Alguns são provisórios (pagamento 3 e 7, situação do passageiro 1 a 3 e do motorista 15 a 20): vale dizer isso quando a resposta depender deles.

## Como consultar bem

São recomendações; adapte ao que a pessoa pedir.

- **Deixe o banco fazer a conta.** Para "quantas", "quanto", "qual a taxa", "os dez maiores", agregue no SQL (`count`, `sum`, `avg`, `group by`) em vez de trazer as linhas e somar na conversa. É mais rápido, mais exato e não enche a conversa de dado pessoal.
- **Conte antes de listar.** Se a resposta for uma lista, um `count(*)` primeiro diz se cabe na conversa.
- **Peça só as colunas que a pergunta usa** e ponha `limit` quando a lista for para olhar, não para exportar.
- **Junte pelas chaves:** `corridas.passageiro_id = passageiros.passageiro_id` e `corridas.motorista_id = motoristas.motorista_id`. A cidade já vem com o nome; não há tabela de cidades.
- **Período por `dia_escala`**, que tem índice. `cidade_id`, `passageiro_id` e `motorista_id` também têm.
- **Diga o que fez:** o recorte, a coluna de data, a hora dos dados. Quando um número puder ser lido de dois jeitos, diga qual escolheu.

Consultas prontas para os pedidos mais comuns estão em `references/consultas.md`.

## Dado pessoal

As listas existem para que quem tem acesso possa chegar à pessoa quando precisa, então trazer nome, telefone, CPF, e-mail ou placa é um uso previsto. Duas sugestões ajudam a não espalhar isso sem necessidade:

- Comece pelo id e pelos números. Traga o dado pessoal quando a pergunta precisar dele ("quem são", "me dá o telefone", "quero ligar para").
- O que uma consulta traz fica na conversa. Se a pessoa for transformar a resposta em resumo, apresentação ou mensagem para outras pessoas, sugira deixar nome, telefone, CPF e e-mail de fora, ou trocar por contagens.

Se ela quiser os dados mesmo assim, traga. Quando a lista for para contato em massa (marketing, cobrança), cabe lembrar uma vez que o uso desses dados segue as regras de privacidade da empresa, e seguir.

## Exportação grande

O MCP devolve o resultado dentro da conversa. Com algumas centenas de linhas isso já fica lento, pode ser cortado sem aviso e deixa a lista inteira (com dado pessoal) no histórico. Por isso, para "a lista inteira", "todos os passageiros", "uma planilha com tudo" ou qualquer coisa acima de umas 300 linhas, sugira exportar direto do Supabase, com a conta da própria pessoa, e conduza:

1. Escreva a consulta completa, sem `limit`, só com as colunas pedidas, e rode antes um `count(*)` com o mesmo filtro para saber quantas linhas vão sair. Diga se a consulta inclui contas excluídas (o telefone delas não serve para contato) e outras cidades, e deixe a pessoa escolher.
2. Se a pessoa não conhece o painel do Supabase, guie um passo por vez, em linguagem simples, esperando ela confirmar cada um; se conhece, entregue a consulta e os passos de uma vez:
   - abrir o painel do Supabase no navegador e entrar no projeto da Showfair;
   - no menu da esquerda, abrir o **SQL Editor** e criar uma consulta nova;
   - colar a consulta que você escreveu;
   - conferir o limite de linhas do editor (fica perto do botão de rodar e costuma vir em 100 ou 1.000): escolher "sem limite", senão o arquivo sai cortado;
   - clicar em **Run**;
   - no resultado, usar **Export** e baixar como CSV; o arquivo vai para a pasta de downloads do computador.
3. No fim, sugira conferir: o número de linhas do arquivo tem que ser o do `count(*)`.

O painel do Supabase muda de tempos em tempos. Se a pessoa não achar um botão, peça que descreva o que está vendo e adapte, em vez de insistir no nome que você conhece.

Se ela preferir receber pelo MCP mesmo assim, traga em partes de umas 200 linhas, ordenando pela chave e pedindo sempre "chave maior que a última da parte anterior" com `limit`. Olhe `listas.cargas` antes e depois: se `atualizada_em` mudou no meio, a lista foi regravada entre as partes e convém refazer. Se o ambiente permitir gravar arquivo, ofereça um CSV em vez de colar as linhas na resposta. No fim, compare o total entregue com o `count(*)`.

O arquivo exportado tem dado pessoal: lembre de guardá-lo e compartilhá-lo com esse cuidado.

## Senhas e chaves

Nada disso precisa de senha, chave de API nem string de conexão: o MCP e o SQL Editor usam a conta da pessoa. Não peça esses dados e, se ela colar algum na conversa, avise que não era necessário e sugira trocá-lo.

## Quando o número parecer errado

Antes de concluir que o dado está errado, confira: a hora da carga em `listas.cargas`; se o período foi por `dia_escala` ou por dia de calendário; se a comparação é com um número do painel (que olha só Ji-Paraná e usa `resultado`) ou de outro sistema; e se contas excluídas ou corridas sem cidade entraram na conta. Se continuar estranho, diga o que conferiu e sugira levar a quem cuida da carga.
