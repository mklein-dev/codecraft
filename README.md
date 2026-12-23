# Codecraft

**Faz o Claude Code trabalhar como um programador cuidadoso: entende antes de escrever, escreve só o necessário e só diz que está pronto depois de conferir.**

Agentes de IA escrevem código rápido. O problema é o que costuma vir junto: suposições que ninguém confirmou, código maior do que precisava, mudanças que você não pediu e um "está funcionando" que ninguém verificou.

O Codecraft é um plugin que dá ao Claude um método para evitar isso, na medida de cada tarefa. Corrigir um texto não pede reunião. Mexer em cobrança pede plano.

| Sem método, o risco é | Com o Codecraft |
|---|---|
| Adivinhar o que você quis dizer | Pergunta quando a resposta muda o que será feito |
| Construir além do pedido | Faz o mínimo que resolve o problema inteiro |
| Alterar o que estava funcionando | Mexe só no necessário e confere quem mais usa |
| Dizer "pronto" sem testar | Só afirma o que viu acontecer |
| Encher a tela de relatos | Fica em silêncio e entrega o resultado |

## Instalar

No Claude Code:

```
/plugin marketplace add mklein-dev/codecraft
/plugin install codecraft@codecraft
```

Abra uma sessão nova. Pronto.

## Como usar

Peça como você já pediria. Não há comando para decorar: no início de cada sessão, o plugin lembra o Claude de usar o método. Se ele não seguir, chame com `/codecraft:codecraft`.

O que acontece depois depende do tamanho do pedido.

### Pedido pequeno

> "O botão de salvar está com o texto errado."

O Claude faz, confere e responde. Você não precisa aprovar nada.

### Pedido médio

> "Adiciona exportação para CSV na tela de clientes."

1. Ele mostra um plano curto, de 2 a 5 passos, e já segue.
2. Só para se houver uma dúvida que mude o resultado.
3. Implementa com testes, confere e conta o que fez.

### Pedido grande

> "Preciso do controle de empréstimos da biblioteca."

1. Ele lê o projeto e tira as dúvidas, uma por vez.
2. Mostra as opções, a recomendação e o plano, **e espera o seu ok**.
3. Implementa em etapas, com testes. Um segundo agente revisa o código.
4. Entrega e pergunta como você quer integrar (merge, PR ou deixar na branch).

Mudanças que envolvem **dinheiro, login, permissões, migração ou exclusão de dados** são tratadas um nível acima, mesmo quando parecem simples.

## Frases úteis

| Quando você quer | Diga |
|---|---|
| Que ele siga sem pedir aprovação | "decide você" |
| Ver o plano antes, mesmo em algo menor | "me mostra o plano antes" |
| Só investigar, sem alterar | "só analisa, não mexe" |
| Uma revisão do que já existe | "revisa esse código" |

## O que esperar em qualquer tamanho

**Ao escrever código**

- Faz o mínimo que resolve o problema inteiro, sem recurso que você não pediu.
- Mexe só no necessário e segue o estilo do seu projeto.
- Não corta validação, segurança, acessibilidade nem proteção contra perda de dados.
- Em bug, descobre a causa antes de corrigir.

**Antes de dizer "pronto"**

- Roda os testes, e o lint e a checagem de tipos se o projeto tiver.
- Abre a tela quando a mudança é visual.
- Avisa o que não conseguiu conferir.

**Na resposta**

- Fica em silêncio enquanto trabalha, salvo dúvida, bloqueio ou risco.
- Começa pelo resultado e depois diz o que você precisa saber.

**Ele sempre pergunta antes de**

- apagar o que não criou;
- fazer commit, push, merge ou PR;
- instalar dependências ou mudar configuração;
- mudar o que foi combinado.

## Detalhes do método

As regras completas, na forma que o Claude lê:

- [Método completo](skills/codecraft/SKILL.md)
- [Desenho e plano](skills/codecraft/references/desenho-e-plano.md)
- [Testes](skills/codecraft/references/testes.md)
- [Depuração](skills/codecraft/references/depuracao.md)
- [Revisão](skills/codecraft/references/revisao.md)
- [Finalização](skills/codecraft/references/finalizacao.md)

## Novidades

### 1.3.0

- Aponta contradições entre o pedido, o código e a documentação.
- Evita `try` genérico, que esconde erros.
- Em lógica e desempenho, faz primeiro a versão correta e só depois otimiza.

### 1.2.0

- Roda o lint e a checagem de tipos que o projeto já tiver.
- Abre a tela para conferir mudanças visuais.
- Avisa no plano que um segundo agente vai revisar, e o que isso custa.

### 1.1.0

- A skill não precisa mais ser chamada: o plugin lembra o Claude no início de cada sessão.

### 1.0.0

- Primeira versão: princípios, fluxo por tamanho da tarefa, comunicação e autorizações.
