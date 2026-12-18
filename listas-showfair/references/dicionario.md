# Dicionário das listas

Gerado dos comentários das colunas no banco (migração `030-listas.sql` do painel). Se uma coluna aqui não bater com o banco, vale o banco: `select column_name, col_description('listas.corridas'::regclass, ordinal_position) from information_schema.columns where table_schema = 'listas' and table_name = 'corridas' order by ordinal_position;`

Os textos vêm dos comentários do banco. Onde disserem "use", "olhe" ou "só", leia como recomendação: quem decide é a pessoa (ver `SKILL.md`). "Hook", "K01", "D01" e "painel" são nomes internos das regras de origem e não precisam aparecer na resposta.

Instantes `*_utc` estão em UTC; colunas `*_local` estão na hora de Ji-Paraná (UTC−4), sem fuso. Dinheiro em reais, com 2 casas. "Vazio" é nulo.

## Sumário

- [listas.corridas](#listascorridas)
- [listas.passageiros](#listaspassageiros)
- [listas.motoristas](#listasmotoristas)
- [listas.cargas](#listascargas)

## listas.corridas

Uma linha por corrida pedida no app (request.id), de todas as cidades e sem data mínima, com qualquer status. Corrida de conta interna ou de teste (passageiro ou motorista) fica fora. É a lista inteira e atual: a carga regrava tudo e troca de uma vez (ver listas.cargas). Tem dado pessoal: nome e telefone do passageiro e do motorista, e a placa. CPF e e-mail ficam em listas.passageiros e listas.motoristas, pela chave. Período: use dia_escala. Ji-Paraná: cidade_id = 10.

| Coluna | Tipo | O que é |
|---|---|---|
| `corrida_id` | bigint | Chave: o id da corrida no app (request.id). |
| `criada_em_utc` | timestamptz | Quando a corrida foi pedida, em UTC (request.created_at, como vem). |
| `criada_em_local` | timestamp | Quando a corrida foi pedida, na hora de Ji-Paraná (UTC−4 fixo, para todas as cidades). |
| `dia_escala` | date | Dia da operação em que a corrida foi pedida: vai das 06h às 05h59 do dia seguinte, hora de Ji-Paraná (o pedido das 02h de 20/10 é do dia 19/10). Use esta coluna para recortar período. |
| `hora_local` | smallint | Hora do pedido, de 0 a 23, na hora de Ji-Paraná (UTC−4). |
| `turno` | text | Turno do pedido, pela hora local: T1 06-14, T2 14-22 ou T3 22-06. |
| `status` | text | Estado da corrida, pelas marcas do app (a primeira que vale, nesta ordem): cancelada; concluida; em_andamento (passageiro a bordo); motorista_chegou; a_caminho (motorista indo buscar); nao_comecou (motorista aceitou e ainda não saiu); procurando_motorista. São os 7 estados das listas do Hook. |
| `resultado` | text | Resultado da corrida na regra do painel (K01), 5 valores: concluida; cancelada_apos_aceite (cancelada com motorista já confirmado); sem_motorista (cancelada pelo sistema, ninguém aceitou); cancelada_pelo_passageiro (cancelada sem motorista confirmado); em_andamento (ainda aberta). |
| `cancelado_por` | text | Quem cancelou, pelo último registro de cancelamento da corrida, como o app grava (por exemplo, user = passageiro e system = sistema). Vazio se não foi cancelada ou não há registro. |
| `motivo` | text | Motivo do cancelamento escolhido no app (o texto do motivo cadastrado, não texto livre). Vazio se não foi cancelada ou não há motivo. |
| `com_passageiro_a_bordo` | smallint | 1 se o cancelamento aconteceu com a corrida já iniciada (passageiro a bordo); 0 nos outros casos. |
| `servico_codigo` | text | Código do serviço da corrida (o da última linha de preço): 11 Chofer Black, 12 Chofer Blue, 8 Mob, 10 Executivo, 2 Comfort, 1 Cargo Van, 9 Premium. Outro código vai como veio. Vazio se a corrida não tem linha de preço. |
| `pagamento_codigo` | text | Código da forma de pagamento, como vem do app: 0 cartão, 1 dinheiro, 9 Pix; 3 maquininha e 7 saldo (rótulos provisórios). Outro código vai como veio. |
| `valor` | numeric(12, 2) | Valor da corrida em reais, na regra das listas do Hook: cancelada = 0; concluída = o preço cheio (base + distância + tempo + adicional de preço mínimo + espera no embarque) ou, sem linha de preço, o total cobrado mais os descontos de cupom, ou o preço estimado; corrida em aberto = vazio. |
| `gmv_cheio` | numeric(12, 2) | Preço cheio da corrida em reais, antes do cupom, na regra do painel (D01): a soma dos componentes do preço mais a espera no embarque; sem linha de preço, o total cobrado mais o desconto do cupom, ou o preço estimado. Vem preenchido em qualquer status. |
| `cobrado_passageiro` | numeric(12, 2) | Quanto o passageiro pagou, em reais (request.total), já com o desconto do cupom. |
| `repasse` | numeric(12, 2) | Repasse ao motorista registrado pelo app, em reais (request.provider_commission). |
| `cupom` | text | Código do cupom usado na corrida. Vazio se não houve cupom. |
| `desconto_cupom` | numeric(12, 2) | Desconto do cupom na corrida, em reais; 0 se não houve cupom. |
| `cidade_id` | bigint | Id da cidade da corrida no app (request.location_id); 10 = Ji-Paraná. Vazio se a corrida não tem cidade ou a cidade não existe no cadastro. |
| `cidade_nome` | text | Nome da cidade de cidade_id, como está no cadastro do app. Vazio quando cidade_id é vazio. |
| `passageiro_id` | bigint | Id da conta do passageiro que pediu (request.user_id). Junta com listas.passageiros.passageiro_id; o CPF e o e-mail estão lá. |
| `passageiro_nome` | text | DADO PESSOAL. Nome e sobrenome do passageiro, do cadastro atual da conta (não a cópia gravada na corrida). |
| `passageiro_telefone` | text | DADO PESSOAL. Telefone do passageiro, só os dígitos, do cadastro atual da conta. Com 13 a 15 dígitos, é o número que o app põe no lugar quando a conta é excluída. |
| `motorista_id` | bigint | Id da conta do motorista confirmado na corrida (request.confirmed_provider). Vazio se nenhum motorista aceitou. Junta com listas.motoristas.motorista_id; o CPF e o e-mail estão lá. |
| `motorista_nome` | text | DADO PESSOAL. Nome e sobrenome do motorista, do cadastro atual da conta. Vazio sem motorista. |
| `motorista_telefone` | text | DADO PESSOAL. Telefone do motorista, só os dígitos, do cadastro atual da conta. Vazio sem motorista. |
| `veiculo_id` | bigint | Id do veículo usado na corrida (request.provider_vehicle_id). Vazio sem veículo. |
| `placa` | text | DADO PESSOAL. Placa do veículo de veiculo_id, como está no cadastro do veículo. Vazio sem veículo. |
| `frota_dedicada` | smallint | 1 se o veículo da corrida é da frota dedicada da Showfair (a lista fixa de veículos do painel, a mesma da D01); 0 se não. |
| `km` | numeric | Distância da corrida em km, como o app registra (request.distance). |
| `minutos` | numeric | Duração da corrida em minutos, como o app registra (request.time). |
| `aceite_local` | timestamp | Quando o motorista aceitou, na hora de Ji-Paraná (UTC−4). Vazio se ninguém aceitou. |
| `chegada_local` | timestamp | Quando o motorista chegou ao embarque, na hora de Ji-Paraná (UTC−4). Vazio se não chegou. |
| `inicio_local` | timestamp | Quando a corrida começou (passageiro a bordo), na hora de Ji-Paraná (UTC−4). Vazio se não começou. |
| `fim_local` | timestamp | Quando a corrida terminou, na hora de Ji-Paraná (UTC−4). Vazio se não terminou. |
| `cancel_local` | timestamp | Quando a corrida foi cancelada, na hora de Ji-Paraná (UTC−4). Vazio se não foi cancelada. |
| `atualizado_utc` | timestamptz | Última alteração da corrida no app, em UTC (request.updated_at, como vem). |

## listas.passageiros

Uma linha por conta de passageiro do app (user.id), de todas as cidades, a conta excluída inclusive (a linha fica como está no app, e status_codigo diz excluida). Conta interna ou de teste fica fora. É a lista inteira e atual: a carga regrava tudo e troca de uma vez (ver listas.cargas). Tem dado pessoal: nome, telefone, CPF e e-mail. Prefira o passageiro_id; traga o dado pessoal só quando a pergunta precisar.

| Coluna | Tipo | O que é |
|---|---|---|
| `passageiro_id` | bigint | Chave: o id da conta do passageiro no app (user.id). É o passageiro_id de listas.corridas. |
| `nome` | text | DADO PESSOAL. Nome e sobrenome do cadastro, sem espaços nas pontas. |
| `telefone` | text | DADO PESSOAL. Telefone do cadastro, só os dígitos. Com 13 a 15 dígitos, é o número que o app põe no lugar quando a conta é excluída. |
| `cpf` | text | DADO PESSOAL. CPF do cadastro (user.document), só os dígitos do que estiver no campo. Quase sempre são 11 (CPF); uma parte pequena tem outro tamanho (14 costuma ser CNPJ), e o valor entra como está, sem validar. Vazio se a conta não tem. |
| `email` | text | DADO PESSOAL. E-mail do cadastro, como vem. Vazio se a conta não tem. |
| `cidade_id` | bigint | Id da cidade atual da conta no app (user.location_id); 10 = Ji-Paraná. Vazio se a conta não tem cidade ou a cidade não existe no cadastro. |
| `cidade_nome` | text | Nome da cidade de cidade_id, como está no cadastro do app. Vazio quando cidade_id é vazio. |
| `saldo` | numeric(12, 2) | Saldo da conta-corrente do passageiro no app, em reais: a soma dos lançamentos. Negativo = em dívida; 0 = conta sem lançamento; vazio = passageiro sem conta-corrente. |
| `corridas_pedidas` | integer | Quantas corridas o passageiro tem em listas.corridas, com qualquer status. |
| `corridas_canceladas` | integer | Quantas dessas corridas têm status cancelada e ao menos um registro de cancelamento feito pelo passageiro. |
| `cancelamento_pct` | numeric(5, 1) | corridas_canceladas × 100 ÷ corridas_pedidas, com 1 casa (metade arredonda para cima). Vazio se o passageiro não tem corrida. |
| `avaliacao` | numeric(4, 2) | Nota média do passageiro no app (user.rate), como vem. Vazia se ele ainda não foi avaliado. |
| `avaliacoes` | integer | Quantas avaliações o passageiro recebeu (user.rate_count). |
| `status_codigo` | text | Situação da conta, a primeira que vale: excluida (conta excluída); em_divida (saldo negativo); senão o código do app: 1 ativo, 2 inativo, 3 em análise (rótulos provisórios). Outro código vai como veio. |
| `cadastrado_em_utc` | timestamptz | Quando a conta foi criada, em UTC (user.created_at, como vem). |
| `plataforma` | text | Aparelho do cadastro, como o app grava (user.device_type). |
| `login_por` | text | Como a conta entra no app, como o app grava (user.login_by: manual, google, apple…). |
| `genero` | text | Gênero informado no cadastro, como o app grava (user.gender). Vazio se não informado. |
| `indicado_por` | bigint | Id da conta que indicou este passageiro (user.referred_by, o indique e ganhe do app). Vazio se ninguém indicou. |
| `excluido_em_utc` | timestamptz | Quando a conta foi excluída, em UTC (user.deleted_at). Vazio se a conta não foi excluída. |
| `atualizado_utc` | timestamptz | Última alteração do cadastro no app, em UTC (user.updated_at, como vem). Saldo e contagens mudam sem esta data mudar. |

## listas.motoristas

Uma linha por conta de motorista do app (provider.id), de todas as cidades, a conta excluída inclusive (situacao_codigo diz excluido). Conta interna ou de teste fica fora. É a lista inteira e atual: a carga regrava tudo e troca de uma vez (ver listas.cargas). Tem dado pessoal: nome, telefone, CPF, e-mail e placa. Prefira o motorista_id; traga o dado pessoal só quando a pergunta precisar.

| Coluna | Tipo | O que é |
|---|---|---|
| `motorista_id` | bigint | Chave: o id da conta do motorista no app (provider.id). É o motorista_id de listas.corridas. |
| `nome` | text | DADO PESSOAL. Nome e sobrenome do cadastro, sem espaços nas pontas. |
| `telefone` | text | DADO PESSOAL. Telefone do cadastro, só os dígitos. Com 13 a 15 dígitos, é o número que o app põe no lugar quando a conta é excluída. |
| `cpf` | text | DADO PESSOAL. CPF do cadastro (provider.document), só os dígitos do que estiver no campo. Quase sempre são 11 (CPF); uma parte pequena tem outro tamanho (14 costuma ser CNPJ), e o valor entra como está, sem validar. Vazio se a conta não tem. |
| `email` | text | DADO PESSOAL. E-mail do cadastro, como vem. Vazio se a conta não tem. |
| `cidade_id` | bigint | Id da cidade da conta no app (provider.location_id); 10 = Ji-Paraná. Vazio se a conta não tem cidade ou a cidade não existe no cadastro. |
| `cidade_nome` | text | Nome da cidade de cidade_id, como está no cadastro do app. Vazio quando cidade_id é vazio. |
| `veiculo_id` | bigint | Id do veículo do motorista: o da última corrida concluída dele, se o veículo existe no cadastro; senão o do vínculo padrão ativo mais recente. Vazio sem veículo. |
| `veiculo_marca` | text | Marca do veículo de veiculo_id, como está no cadastro. Vazio sem veículo. |
| `veiculo_modelo` | text | Modelo do veículo de veiculo_id, como está no cadastro. Vazio sem veículo. |
| `veiculo_cor` | text | Cor do veículo de veiculo_id, como está no cadastro. Vazio sem veículo. |
| `placa` | text | DADO PESSOAL. Placa do veículo de veiculo_id, como está no cadastro. Vazio sem veículo. |
| `situacao_codigo` | text | Situação do cadastro: excluido (conta excluída); senão o código do app: 15 aprovado, 16 rejeitado, 17 em análise, 18 suspenso, 19 pendente, 20 inativo (rótulos provisórios). Outro código vai como veio. |
| `corridas_concluidas` | integer | Quantas corridas com status concluida o motorista tem em listas.corridas; sem nenhuma, 0. |
| `avaliacao` | numeric(4, 2) | Nota média do motorista no app (provider.rate), como vem. Vazia se ele ainda não foi avaliado. |
| `etapa_codigo` | text | Etapa em que o cadastro parou, só para quem não foi excluído e está em análise (situação 17): basicinfo (dados básicos), address (endereço), services (serviços), vehicle (veículo), bankinginfo (dados bancários), docs (documentos), approved (aprovado). Vazio nos outros casos. |
| `cadastrado_em_utc` | timestamptz | Quando a conta foi criada, em UTC (provider.created_at, como vem). |
| `selo_crlv` | text | Situação do documento do veículo (CRLV), como o app grava: regular, pending (pendente) ou expired (vencido). Vazio sem veículo. |
| `selo_cnh` | text | Situação da CNH pelo registro mais recente do documento: valida (a validade é o dia da carga ou depois) ou vencida (antes). Vazio se não há registro. O número e a data de validade da CNH não entram. |
| `atualizado_utc` | timestamptz | Última alteração do cadastro no app, em UTC (provider.updated_at, como vem). Contagens, veículo e selos mudam sem esta data mudar. |

## listas.cargas

Uma linha por lista (corridas, passageiros, motoristas): de quando são os dados que estão no ar. Olhe aqui antes de responder com as listas. A carga roda de 30 em 30 minutos; se uma carga falha, a lista anterior fica no ar e atualizada_em mostra a data antiga.

| Coluna | Tipo | O que é |
|---|---|---|
| `lista` | text | Chave: corridas, passageiros ou motoristas (o nome da tabela em listas). |
| `atualizada_em` | timestamptz | Quando a lista no ar foi trocada pela última vez (instante, UTC). Vazio = a lista nunca foi carregada. |
| `linhas` | integer | Quantas linhas a lista recebeu nessa troca: tem que ser igual ao count(*) da tabela. |
| `duracao_ms` | integer | Quanto a última carga levou, em milissegundos, da primeira fatia recebida na entrada até a troca. Vazio se a carga não marcou o começo. |
| `entrada_iniciada_em` | timestamptz | Uso do job: quando começou a carga que está chegando na entrada e ainda não foi publicada. Vazio = nenhuma carga a caminho. |
