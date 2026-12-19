# GuardAI — Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Projeto desenvolvido como desafio de código da trilha de Cibersegurança da
[DIO](https://www.dio.me/), que especializa o
[DIO Agent](https://github.com/digitalinnovationone/dio-agent), rodando no
Hermes, para atuar como um mentor de cibersegurança: um agente que analisa
vulnerabilidades do jeito que um profissional de segurança faria — entendendo
o contexto antes de agir, avaliando impacto, probabilidade e severidade, e só
então orientando a correção.

Nenhum modelo foi treinado: o agente aprende inteiramente a partir dos
arquivos de skill, conhecimento e persona deste repositório.

## 🧠 A Especialização Dada ao Agente

O DIO Agent genérico tende a responder perguntas de segurança de forma
direta, sem avaliar contexto nem risco. O GuardAI corrige esse comportamento,
transformando o agente em um analista de AppSec que:

1. Pergunta o contexto antes de sugerir qualquer ação (ambiente, acesso,
   objetivo);
2. Identifica a vulnerabilidade com precisão técnica;
3. Relaciona a falha a uma técnica do MITRE ATT&CK, quando aplicável;
4. Avalia impacto, probabilidade e severidade de forma padronizada;
5. Orienta a correção, reescrevendo o trecho vulnerável de forma segura;
6. Valida, numa nova análise, se a correção realmente mitigou o problema.

Essa especialização foi escolhida porque reproduz o raciocínio real de uma
revisão de segurança (AppSec), e não apenas devolve respostas genéricas ou
scripts de exploração sem contexto — o que seria arriscado e pouco
educativo.

## 📁 Arquivos Criados

| Arquivo | O que faz |
|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Roteiro de comportamento que o agente segue ao analisar uma vulnerabilidade: perguntar contexto, identificar a falha, relacionar ao MITRE ATT&CK, avaliar risco e orientar a correção. |
| `skills/vulnerability-analysis/README.md` | Explica a skill em linguagem simples, para pessoas que forem reutilizá-la. |
| `agent/knowledge/security-basics.md` | Base de conhecimento com os fundamentos de segurança: vulnerabilidade, ameaça, risco, tríade CIA (Confidencialidade, Integridade, Disponibilidade), OWASP Top 10 e boas práticas de defesa. |
| `agent/persona.md` | Define a persona do GuardAI e diz ao agente quando usar a skill de análise de vulnerabilidades. |
| `AGENTS.md` | Tabela de skills do agente (com a entrada da skill criada) e instruções de como rodar o agente. |

## 🚀 Como Rodar o Agente

1. Instale o Hermes seguindo a documentação do
   [repositório base do DIO Agent](https://github.com/digitalinnovationone/dio-agent);
2. Clone (ou baixe) o repositório base e copie para dentro dele os arquivos
   deste repositório (`skills/`, `agent/knowledge`, `agent/persona.md` e
   `AGENTS.md`), mantendo a mesma estrutura de pastas;
3. Abra um terminal **dentro da pasta do projeto** e execute o Hermes — se o
   terminal for aberto em outro lugar, o agente não encontra os arquivos;
4. Peça ao agente, como especialista em AppSec, para analisar um trecho de
   código vulnerável (ex.: um `app.py` com um login que monta a consulta SQL
   por concatenação de string) e observe se ele pergunta o contexto antes de
   sugerir qualquer ação.

## 🔧 Melhoria Escolhida

A melhoria implementada neste projeto foi a criação da skill
**vulnerability-analysis**, que guia o agente por um processo estruturado de
análise de segurança (contexto → identificação → MITRE ATT&CK →
impacto/probabilidade/severidade → correção → validação), em vez de apenas
responder perguntas de segurança de forma genérica.

## 🧪 Validação Realizada

Para validar a especialização, foi criado um `app.py` de teste com um login
vulnerável a SQL Injection (consulta montada por concatenação de string). O
GuardAI foi então instruído, como especialista em AppSec, a:

1. Encontrar a falha e explicar como ela poderia ser explorada;
2. Citar a técnica correspondente do MITRE ATT&CK;
3. Reescrever o código utilizando consulta parametrizada;
4. Após a correção, realizar uma nova análise para confirmar que o SQL
   Injection foi mitigado.

> 📸 _Prints da análise do `app.py`, das perguntas de contexto feitas pelo
> agente e, opcionalmente, da mesma pergunta em um chat genérico (para
> comparação), podem ser adicionados em uma pasta `/images`._

## 📚 Recursos Utilizados

- [Repositório Base: DIO Agent](https://github.com/digitalinnovationone/dio-agent)
- Documentação do Hermes (indicada no README do repositório base)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

## ⚠️ Aviso

Todos os testes de vulnerabilidade descritos neste repositório foram
realizados em código e ambiente de laboratório de propriedade do próprio
autor, exclusivamente para fins educacionais.

---

Desenvolvido como parte do desafio de código da trilha Cibersegurança da
[Digital Innovation One (DIO)](https://www.dio.me/).
