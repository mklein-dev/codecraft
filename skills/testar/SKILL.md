---
name: testar
description: Chama o QA do codecraft para testar o que foi pedido, inclusive a tela, sem editar nada.
disable-model-invocation: true
argument-hint: "[o que testar]"
---

# Testar

O que testar: $ARGUMENTS (se vazio, a mudança atual)

Chame o agente `codecraft:qa`, passando o pedido, os exemplos combinados, se houver, e, se você souber, como rodar o projeto.

Relate o resultado (`APROVADO`, `REPROVADO` ou `INCOMPLETO`), as falhas com os passos para reproduzir e o que não foi testado. **Não corrija nada** sem a pessoa pedir.
