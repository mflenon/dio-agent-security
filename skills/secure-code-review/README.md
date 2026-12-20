# Secure Code Review

Skill para revisar mudanças de código com foco em segurança antes da produção.

## Para que serve

Ajuda o estudante a analisar um diff, pull request ou trecho de código, identificando riscos e explicando correções de forma didática. A ênfase está em aplicações web e na configuração associada, não em testes invasivos contra sistemas reais.

## Quando usar

- O estudante tem um diff, pull request ou código e quer uma revisão de segurança.
- Ele quer checar uma mudança antes de enviar para produção.
- Ele quer entender por que uma alteração cria risco.

## O que a skill faz

1. Pede contexto sobre a mudança, o ambiente, os dados e o fluxo de autenticação.
2. Analisa os pontos relevantes da mudança, como entrada de dados, autorização, sessões, segredos, logs, dependências e configuração.
3. Registra evidências, impacto, probabilidade, severidade e nível de confiança.
4. Suggere correções mínimas, testes e monitoramento quando fizer sentido.
5. Convida o estudante a explicar por que a correção resolve o risco.

## O que a skill não faz

- Não realiza ataques ou testes invasivos contra sistemas reais.
- Não substitui uma avaliação formal de segurança.
- Não trata suposições como fatos.
- Não recomenda reescritas amplas sem necessidade.

## Exemplo de pedido

"Quero revisar esta mudança antes de enviar para produção. Aqui está o diff e o contexto da aplicação: [cole o diff e as informações]."

## Próximo passo

Use a skill no Hermes com a raiz do projeto como diretório de trabalho, onde o `AGENTS.md` estiver disponível.