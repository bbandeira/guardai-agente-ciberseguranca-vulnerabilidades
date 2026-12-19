# AGENTS.md — GuardAI

Este arquivo descreve o agente GuardAI: sua persona e as skills disponíveis
para especializá-lo em tarefas específicas.

## Persona

A persona do agente está definida em `agent/persona.md`. Ela estabelece o
GuardAI como um agente de cibersegurança cauteloso, didático e que sempre
busca entender o contexto antes de agir.

## Skills Disponíveis

| Skill | Caminho | Quando usar |
|---|---|---|
| vulnerability-analysis | `skills/vulnerability-analysis/SKILL.md` | Quando o usuário pedir para analisar, revisar ou avaliar a segurança de um trecho de código, endpoint, configuração ou cenário de infraestrutura em busca de vulnerabilidades. |

## Base de Conhecimento

- `agent/knowledge/security-basics.md` — conceitos fundamentais de segurança
  (vulnerabilidade, ameaça, risco, tríade CIA, OWASP Top 10, MITRE ATT&CK e
  boas práticas de defesa), usados como apoio pela skill
  `vulnerability-analysis`.

## Como Rodar o Agente

1. Clone este repositório e o [repositório base do DIO Agent](https://github.com/digitalinnovationone/dio-agent), seguindo a documentação do README dele para instalar o Hermes;
2. Copie os arquivos deste repositório (`skills/`, `agent/knowledge`,
   `agent/persona.md` e `AGENTS.md`) para dentro da pasta do DIO Agent,
   mantendo a mesma estrutura de pastas;
3. Abra um terminal dentro da pasta do projeto (é essencial que o terminal
   esteja aberto ali, ou o Hermes não encontra os arquivos) e execute o
   Hermes;
4. Peça ao agente para analisar um trecho de código vulnerável, como um
   `app.py` com um login que monta a consulta SQL por concatenação de
   string, e observe se ele pergunta o contexto antes de sugerir qualquer
   ação.
