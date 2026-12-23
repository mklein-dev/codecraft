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

**Instale em dois comandos** e peça o que você já pediria:

```
/plugin marketplace add mklein-dev/codecraft
/plugin install codecraft@codecraft
```

## Sumário

- [Como funciona](#como-funciona)
- [Princípios](#princípios)
- [Fluxo de trabalho](#fluxo-de-trabalho)
- [Comunicação](#comunicação)
- [Autorizações](#autorizações)
- [Equipe](#equipe)
- [Instalar e usar](#instalar-e-usar)
- [Novidades](#novidades)

## Como funciona

O método tem quatro partes:

1. **Princípios:** valem em toda linha de código.
2. **Fluxo:** etapas que entram conforme o tamanho da tarefa.
3. **Comunicação:** o que o Claude diz, e quando.
4. **Autorizações:** o que ele precisa perguntar antes de fazer.

Se houver conflito, a ordem de prioridade é: seu pedido, instruções do projeto (`CLAUDE.md`), princípios e fluxo.

## Princípios

### 1. Pensar antes de codar

Não supor em silêncio nem esconder dúvida.

- Ler o código envolvido antes de perguntar.
- Conferir na versão instalada qualquer API de que não tenha certeza.
- Dizer as suposições que mudam o resultado.
- Se o pedido tem duas leituras, mostrar as duas.
- Apontar contradições entre o pedido, o código e a documentação.
- Perguntar quando a resposta muda o que será construído: uma pergunta por vez, com uma recomendação.
- Apontar um caminho mais simples quando existir e discordar quando houver motivo.

### 2. Simplicidade primeiro

O mínimo de código que resolve o problema inteiro. Depois de entender o problema, vale a primeira opção que o resolve por completo:

1. Não fazer, se a parte não é necessária (se foi você que pediu, o corte é proposto, não feito).
2. Usar o que o projeto já tem.
3. Usar a linguagem, a biblioteca padrão ou a plataforma.
4. Usar uma dependência já instalada.
5. Escrever o mínimo.

Nada de recurso não pedido, abstração usada uma vez só, tratamento para cenário impossível ou `try` genérico que esconde erro.

**O que nunca é cortado para simplificar:** validação do que vem de fora (usuário, arquivo, rede), tratamento de erro que evita perda de dados, segurança, acessibilidade e o que você pediu.

### 3. Mudanças cirúrgicas

- Mexer só no necessário. Antes de alterar algo compartilhado, procurar todos que usam.
- Não melhorar nem refatorar o que está em volta.
- Seguir o estilo do projeto.
- Remover o que a própria mudança deixou sem uso. Código morto antigo é apontado, não apagado.

### 4. Execução guiada por objetivo

Todo pedido vira algo que dá para conferir, e o trabalho só termina depois de conferido.

| Pedido | Objetivo verificável |
|---|---|
| "Adiciona validação" | Testes com entradas inválidas passando |
| "Corrige o bug" | Um teste que reproduz o bug passando |
| "Refatora isso" | Testes passando antes e depois |

Primeiro correto, depois rápido: a versão simples e testada vem antes de qualquer otimização.

## Fluxo de trabalho

### Tamanho da tarefa

| Tamanho | Sinais |
|---|---|
| **Pequena** | Pedido claro, um jeito óbvio, fácil de desfazer |
| **Média** | Alguns arquivos, ou uma decisão que muda o resultado |
| **Grande** | Várias partes, arquitetura nova ou difícil de desfazer |

Dinheiro, login, permissões, migração ou exclusão de dados sobem um nível, mesmo em uma linha. Uma funcionalidade nova com várias regras ligadas entre si conta como grande. Se a tarefa crescer no caminho, o Claude avisa e sobe de nível.

### Etapas por tamanho

| Etapa | Pequena | Média | Grande |
|---|---|---|---|
| 1. Desenhar | não | se houver decisão em aberto | sim, com aprovação |
| 2. Planejar | não | 2 a 5 passos na conversa | arquivo de plano, com aprovação |
| 3. Implementar com testes | sim | sim | sim |
| 4. Depurar | se falhar | se falhar | se falhar |
| 5. Revisar | reler o diff | reler o diff | revisor independente |
| 6. Verificar | sim | sim | sim |
| 7. Finalizar | relatar | relatar | relatar e perguntar como integrar |

### 1. Desenhar

Entender o que você quer e por quê, apresentar 2 ou 3 abordagens com o custo de cada uma e recomendar uma. Em tarefa grande, nenhum código é escrito antes da aprovação. Para pular essa parada, diga algo como "decide você".

### 2. Planejar

Cada passo tem um resultado que dá para conferir. Em tarefa grande, desenho e plano ficam em um só documento, com o que fica fora do escopo, os riscos e as etapas.

### 3. Implementar com testes

O ciclo para todo comportamento novo ou alterado:

1. Escrever o teste.
2. Ver o teste falhar pelo motivo certo.
3. Escrever o mínimo para passar.
4. Ver passar.
5. Limpar o código escrito.

Um bom teste aponta um defeito real, tem o valor esperado escrito à mão e usa o código de verdade. Protótipo descartável, configuração, ajuste visual e texto são conferidos rodando e olhando.

### 4. Depurar

Nenhuma correção antes de conhecer a causa:

1. Ler o erro inteiro e reproduzir.
2. Achar onde o valor errado nasce.
3. Formular uma hipótese e testar uma mudança por vez.
4. Corrigir na origem, com teste.

Depois de três tentativas sem sucesso, o Claude para e discute, porque o problema provavelmente está no desenho.

### 5. Revisar

O diff é relido em toda tarefa. Em tarefa grande, um segundo agente, que não escreveu o código, revisa cada etapa e o conjunto. O plano avisa isso e o custo, e aprovar o plano autoriza. Cada sugestão é conferida no código antes de ser aplicada.

### 6. Verificar

Só se afirma o que foi visto acontecer, depois da última mudança: rodar os testes ou o programa, rodar o lint e a checagem de tipos que o projeto já tiver, abrir a tela em mudança visual, comparar com o pedido item por item e relatar o que não deu para verificar.

### 7. Finalizar

Relatar o resultado. Em tarefa grande, perguntar como integrar: juntar localmente, abrir um PR ou deixar a branch como está.

## Comunicação

**Durante o trabalho, silêncio.** O Claude só escreve para uma pergunta, um bloqueio, um risco, uma mudança no combinado ou um custo alto inesperado.

**No final, a resposta vem primeiro:**

1. O que funciona agora, do ponto de vista de quem usa.
2. O que você precisa saber: riscos, falhas antigas, o que não foi verificado, escolhas que talvez mudasse.
3. Uma pergunta, se houver decisão pendente.

O tamanho da resposta vem do conteúdo, não de um limite. Uma informação fica se, sem ela, você decidiria diferente, levaria um susto depois ou acreditaria em algo que não é verdade.

## Autorizações

O Claude pergunta antes de:

- apagar código, arquivos ou dados que não criou na tarefa;
- fazer commit, push, merge ou PR, ou reescrever o histórico do git;
- instalar dependências ou mudar a configuração do projeto;
- mudar o escopo combinado.

Vale o que você já autorizou no pedido ou ao aprovar um plano. Silêncio não é autorização.

## Equipe

Além do método automático, há comandos que você chama quando quiser. Sem chamar, o codecraft funciona como antes.

| Comando | Faz |
|---|---|
| `/codecraft:coordenar` | conduz do plano à entrega e chama os agentes só quando compensam |
| `/codecraft:planejar` | desenha e planeja, e para antes de implementar |
| `/codecraft:revisar` | chama o `revisor` |
| `/codecraft:testar` | chama o `qa` |

| Agente | Papel |
|---|---|
| `dev` | implementa e corrige; o único que edita código |
| `revisor` | lê o diff: bugs, segurança e excesso |
| `qa` | roda o programa, inclusive a tela, e confere o pedido |

### Modos do coordenar

| Modo | Quando | Quem escreve | Quem confere |
|---|---|---|---|
| Direto | tarefa pequena | a sessão principal | ela mesma |
| **Leve** (padrão) | média, ou grande que cabe em uma conversa | a sessão principal | `revisor`, uma vez |
| Completo | projeto com várias etapas longas, ou a seu pedido | `dev` | `revisor` a cada etapa |

O `qa` entra no final quando há tela ou um fluxo que os testes não cobrem. Login, permissões, dinheiro e exclusão de dados são revisados antes de a próxima etapa começar.

```
/codecraft:coordenar login por e-mail
plano → seu OK → escrever → revisor → qa → relatório
                    ↑          │       │
                    └──────────┴───────┘  se reprovar
```

Depois do seu OK no plano, o trabalho segue sem perguntar. O coordenador só para por uma dúvida que muda o resultado, pelo mesmo problema três vezes, por um plano inviável ou por uma autorização. Peça "passo a passo" para acompanhar cada passagem, "usa a equipe" para o modo completo ou "manda pro qa" para chamar um só.

Cada agente é uma conversa à parte e gasta tokens. Em um teste com uma tarefa de duas etapas, a sessão única, o modo leve e o completo cumpriram o pedido. A sessão única gastou bem menos, mas deixou testes que falhavam às vezes; o `revisor` do modo leve achou isso e a correção resolveu. Com essa rodada de correção, o modo leve gastou perto do que o completo gastou. Foi uma rodada de cada, então é um indício, não uma medida.

O `qa` usa as ferramentas conectadas para abrir o navegador. Ele é instruído a não usar as demais, mas não há bloqueio.

## Instalar e usar

No Claude Code:

```
/plugin marketplace add mklein-dev/codecraft
/plugin install codecraft@codecraft
```

Depois, abra uma sessão nova e peça normalmente: "cria essa tela", "tá dando erro", "refatora isso". Não precisa chamar a skill: no início de cada sessão, o plugin avisa o Claude para usá-la em tarefas de código.

Se em algum pedido o método não for seguido, chame com `/codecraft:codecraft`.

## Estrutura

```
.claude-plugin/          dados do plugin e do marketplace
skills/codecraft/
  SKILL.md               o método completo
  CREDITOS.md            licença
  references/            detalhes de cada etapa, lidos quando necessário
skills/coordenar/        os comandos da equipe, um por pasta
skills/planejar/
skills/revisar/
skills/testar/
agents/                  dev, revisor e qa
hooks/                   lembrete enviado no início de cada sessão
```

## Novidades

### 2.0.0

- Equipe opcional: agentes `dev`, `revisor` e `qa`.
- Comandos `coordenar`, `planejar`, `revisar` e `testar`.
- O método automático não mudou.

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
