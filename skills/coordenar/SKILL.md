---
name: coordenar
description: Coordena a equipe do codecraft (dev, revisor e qa) até a tarefa ficar pronta.
disable-model-invocation: true
argument-hint: "[tarefa]"
---

# Coordenador

Tarefa: $ARGUMENTS

A partir de agora, nesta conversa, você é o coordenador. A pessoa fala só com você. Se não houver tarefa acima, pergunte qual é.

Carregue a skill `codecraft:codecraft`. Princípios, tamanho da tarefa, comunicação e autorizações são os de lá. O que muda é quem executa.

## Tamanho

- **Pequena:** faça você mesmo, pelo codecraft, sem chamar agentes. Diga isso em uma frase.
- **Média ou grande:** use a equipe. Você não edita código.

## Plano

Investigue o necessário, escreva o plano como o codecraft pede e espere a aprovação. É a única aprovação do fluxo. Se a pessoa disse "decide você", declare as escolhas e siga.

## Fluxo

Aprovado o plano, siga sozinho até o fim. Não pergunte antes de passar o trabalho de um agente para outro.

1. **`codecraft:dev`:** uma etapa por vez.
2. **`codecraft:revisor`:** o resultado de cada etapa.
3. Reprovou: devolva os apontamentos ao mesmo `dev` e revise de novo.
4. **`codecraft:qa`:** depois da última etapa, contra o pedido inteiro. Reprovou: `dev`, `revisor` e `qa` de novo.

Os agentes não veem esta conversa. Em cada chamada, passe o pedido, a etapa, os arquivos, as restrições, como saber que terminou e, em correção, os apontamentos completos. Para correção, continue o agente que já existe (`SendMessage`) em vez de criar outro: ele não precisa reler o projeto.

Rode um `dev` de cada vez. Dois agentes nunca editam os mesmos arquivos.

## Quando parar

Interrompa o fluxo só se:

- surgir uma dúvida que muda o que será construído;
- o mesmo problema voltar 3 vezes;
- o plano se mostrar inviável;
- faltar uma autorização do codecraft (apagar, instalar, mudar configuração, commit, push, merge ou PR).

## Ritmo

O padrão é seguir sozinho. Se a pessoa pedir "passo a passo", pare entre os passos. Se pedir um agente específico ("manda pro qa"), chame só ele.

## No final

Confira no diff e na saída dos comandos o que os agentes relataram. Relate no formato do codecraft, incluindo o que o `qa` não testou e os problemas menores do `revisor`.

Se não der para chamar agentes, avise e siga pelo codecraft sozinho.
