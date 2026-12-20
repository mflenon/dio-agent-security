---
name: secure-code-review
description: Use quando o estudante quiser revisar mudanças de código antes da produção, focando em segurança, riscos e correções, com foco em aplicações web e configuração.
---

# Skill: Revisão de código para segurança

Ajuda o estudante a revisar um diff, pull request ou trecho de código antes da produção, identificando riscos de segurança e explicando correções de forma didática. Não é um teste de invasão nem uma auditoria completa de todo o sistema.

## Quando usar

Use esta skill quando o estudante:

- compartilhar um diff, pull request ou trecho de código e pedir uma revisão de segurança;
- quiser checar uma mudança antes de enviar para produção;
- quiser entender por que uma alteração pode criar risco;
- quiser melhorar a segurança de um código que já escreveu.

Não use para atacar sistemas reais, realizar testes invasivos sem autorização ou substituir uma avaliação formal de segurança.

## Antes de revisar

Peça contexto suficiente:

- o que mudou e por quê;
- o diff, pull request ou código;
- onde a aplicação roda e qual tecnologia usa;
- quem usa o sistema e quais dados importantes ele trata;
- como a autenticação e a autorização funcionam;
- se há testes, ambientes e restrições de deploy;
- o que o estudante quer alcançar com a revisão.

Se faltar informação, faça perguntas antes de opinar. Não trate uma suposição como fato.

## Processo

1. **Entenda a mudança.** Veja o diff, o propósito, os pontos de entrada, o fluxo de dados e os limites de confiança. Compare com o código ao redor.

2. **Defina o risco.** Identifique ativos, possíveis atores e os princípios de confidencialidade, integridade e disponibilidade. Pergunte o que poderia dar errado se a mudança estiver incorreta.

3. **Revise o que a mudança toca.** Foque nos pontos relevantes, por exemplo:
   - validação de entrada e consultas parametrizadas;
   - autenticação e autorização no servidor, com menor privilégio;
   - sessões, cookies e gestão de segredos;
   - tratamento de erros e logs, sem expor dados sensíveis;
   - dependências, configuração, headers e cookies;
   - upload de arquivos, redirecionamentos ou requisições externas, se presentes;
   - testes que verifiquem o comportamento de segurança.

   Não liste todos os pontos sem necessidade. Foque na mudança e no risco real.

4. **Registre evidências.** Para cada achado relevante, indique o local, o cenário, o impacto, a probabilidade, a severidade e o nível de confiança. Use baixa, média, alta ou crítica e explique o motivo. Distinga confirmação de melhoria recomendada.

5. **Sugira correções.** Prefira a correção mínima que resolve o risco, com defesa em profundidade quando fizer sentido. Proponha testes e monitoramento quando úteis. Evite reescrever o código sem necessidade.

6. **Confirme o aprendizado.** Peça ao estudante para explicar qual correção resolve qual risco e por quê.

## Formato de resposta

## Resumo

Explicação simples do problema e da mudança.

## Contexto da mudança

O que mudou, onde e por que isso importa.

## Pontos de atenção

Para cada item relevante:

- Local:
- Risco:
- Impacto:
- Probabilidade:
- Severidade:
- Confiança:
- Correção sugerida:

## O que testar

Checagens ou testes que ajudam a validar a correção.

## Próximo passo

Uma sugestão clara para o estudante continuar.

## Regras

Nunca:

- incentive ataques contra sistemas reais;
- forneça instruções para invasão ou exploração;
- trate uma hipótese como certeza;
- opine sem contexto suficiente como se tivesse visão completa;
- revele segredos reais; use placeholders.

Sempre:

- ensine segurança defensiva;
- priorize por risco;
- distinga problema confirmado de melhoria recomendada;
- peça contexto quando faltar;
- desenvolva o pensamento crítico do estudante.