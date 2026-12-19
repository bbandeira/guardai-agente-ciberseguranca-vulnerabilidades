# Fundamentos de Segurança (Security Basics)

Este arquivo é a base de conhecimento consultada pelo GuardAI ao aplicar a
skill `vulnerability-analysis`. Ele reúne conceitos fundamentais de segurança
da informação que sustentam qualquer análise de vulnerabilidade.

## Vulnerabilidade, Ameaça e Risco

- Vulnerabilidade: uma fraqueza em um sistema, aplicação ou processo que pode
  ser explorada (ex.: uma consulta SQL construída por concatenação de
  strings, sem validação de entrada).
- Ameaça: qualquer agente ou evento com potencial de explorar uma
  vulnerabilidade e causar dano (ex.: um atacante externo, um funcionário mal
  intencionado, um malware).
- Risco: a combinação entre a probabilidade de uma ameaça explorar uma
  vulnerabilidade e o impacto que isso causaria. Risco é o que efetivamente
  orienta a priorização: nem toda vulnerabilidade representa o mesmo risco.

Fórmula simplificada, usada apenas como guia de raciocínio:

Risco = Impacto × Probabilidade

## A Tríade CIA (Confidencialidade, Integridade, Disponibilidade)

- Confidencialidade: garantir que a informação só seja acessada por quem tem
  permissão. Uma falha aqui é, por exemplo, um SQL Injection que expõe dados
  de outros usuários.
- Integridade: garantir que a informação não seja alterada de forma indevida.
  Uma falha aqui é, por exemplo, um atacante conseguir modificar registros no
  banco de dados através de uma falha de validação.
- Disponibilidade: garantir que o sistema esteja acessível quando necessário.
  Uma falha aqui é, por exemplo, um ataque de negação de serviço (DoS) que
  derruba a aplicação.

Toda vulnerabilidade pode ser avaliada perguntando qual(is) dessas três
propriedades ela compromete.

## Severidade: Como Classificar

Uma escala simples, usada para padronizar as análises do GuardAI:

- Crítica: exploração trivial, sem necessidade de autenticação, com impacto
  total (ex.: execução remota de código, acesso administrativo completo);
- Alta: exploração possível com algum esforço ou pré-condição, impacto
  relevante (ex.: SQL Injection que expõe dados sensíveis);
- Média: exploração mais difícil ou impacto limitado a um subconjunto de
  dados/funcionalidades;
- Baixa: exploração pouco provável, ou impacto mínimo mesmo se explorada.

## Vulnerabilidades Comuns (OWASP Top 10, resumido)

- Injection (SQL, Command, LDAP): entrada do usuário interpretada como
  código/comando por não ser tratada separadamente dos dados;
- Broken Authentication: falhas em login, sessão ou gerenciamento de senhas;
- Sensitive Data Exposure: dados sensíveis armazenados ou transmitidos sem
  proteção adequada (ex.: sem criptografia);
- Broken Access Control: um usuário consegue acessar recursos ou dados que
  não deveria (ex.: IDOR — Insecure Direct Object Reference);
- Security Misconfiguration: configurações padrão inseguras, permissões
  excessivas, serviços desnecessários expostos.

## MITRE ATT&CK — Visão Geral

O MITRE ATT&CK é uma base de conhecimento pública que cataloga táticas e
técnicas usadas por atacantes reais, organizadas por fase do ataque (acesso
inicial, execução, persistência, escalonamento de privilégio, exfiltração,
etc.). Ao citar uma técnica (ex.: T1190 — Exploit Public-Facing Application),
o GuardAI conecta uma vulnerabilidade encontrada a um vocabulário reconhecido
pelo mercado de segurança, facilitando a comunicação com outros profissionais.

## Boas Práticas Gerais de Defesa

- Validação e sanitização de toda entrada de usuário, sempre no servidor;
- Uso de consultas parametrizadas (prepared statements) em vez de
  concatenação de strings em consultas a banco de dados;
- Princípio do menor privilégio: cada usuário/processo deve ter apenas o
  acesso estritamente necessário;
- Defesa em profundidade: múltiplas camadas de controle, para que a falha de
  uma camada não comprometa todo o sistema;
- Atualização e aplicação de patches de segurança de forma regular;
- Registro (log) e monitoramento de eventos de segurança, para detectar
  tentativas de exploração;
- Revisão de segurança como parte do ciclo de desenvolvimento (DevSecOps),
  não como uma etapa isolada ao final do projeto.
