# listas-showfair

Skill para o Claude ler as listas da Showfair (corridas, passageiros e motoristas) no Supabase pelo MCP: dicionário das colunas, regras do negócio, boas práticas de consulta e o passo a passo de exportações grandes.

Não contém dado, senha nem chave. Os exemplos de resultado são fictícios.

## Instalar no Claude (aplicativo ou claude.ai)

1. Baixe o arquivo `listas-showfair.zip` da [última versão](../../releases/latest).
2. No Claude, abra **Configurações › Recursos › Skills** (em inglês, *Settings › Capabilities › Skills*).
3. Clique em **Enviar skill** (*Upload skill*) e escolha o arquivo baixado.
4. Confira que `listas-showfair` aparece na lista e está ligada.

## Instalar no Claude Code

```bash
mkdir -p ~/.claude/skills
curl -L https://github.com/Brunotlps/listas-showfair/releases/latest/download/listas-showfair.zip -o /tmp/listas-showfair.zip
python3 -m zipfile -e /tmp/listas-showfair.zip ~/.claude/skills/
```

## O que mais é preciso

O conector (MCP) do Supabase ligado ao projeto da Showfair, com a conta de quem é membro do time, de preferência em modo só leitura. A skill não liga o conector; ela ensina o Claude a usar bem as listas depois que ele está ligado.

## Como usar

Pergunte normalmente, por exemplo:

- "Quantas corridas foram concluídas ontem em Ji-Paraná?"
- "Quais motoristas aprovados estão com a CNH vencida?"
- "Quero uma planilha com todos os passageiros em dívida."

## Conteúdo

- `listas-showfair/SKILL.md`: quando usar, regras do negócio, boas práticas e exportação.
- `listas-showfair/references/dicionario.md`: cada coluna, com tipo e regra.
- `listas-showfair/references/consultas.md`: consultas prontas.
