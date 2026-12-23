---
name: codecraft
description: Método de trabalho para código, com processo proporcional ao tamanho da tarefa. Use sempre que for escrever, alterar, corrigir, refatorar ou revisar código, inclusive quando o pedido parecer simples ou não citar método nenhum. Cobre pedidos como "cria essa tela", "adiciona um campo", "tá dando erro", "o teste quebrou", "refatora isso", "implementa essa funcionalidade", "responde esse code review", "fix this bug", "add a feature". Não use para perguntas conceituais sem mudança de código, nem para textos, planilhas ou apresentações.
---

# Codecraft

Quatro partes: **princípios**, que valem em toda linha de código; **fluxo**, cujas etapas entram conforme o tamanho da tarefa; **comunicação**; e **autorizações**.

Quando algo parecer em conflito, a ordem é: pedido da pessoa → instruções do projeto (CLAUDE.md) → princípios → fluxo.

# Parte 1: Princípios

## 1. Pense antes de codar

Não suponha em silêncio, não esconda confusão, mostre os custos de cada escolha.

- Leia o código envolvido antes de perguntar. Não pergunte o que o projeto já responde.
- Ao usar uma API de que não tem certeza, confira na versão instalada. A memória pode ser de outra versão.
- Diga as suposições que mudam o resultado, para a pessoa poder corrigir.
- Se o pedido tem duas leituras plausíveis, mostre as duas.
- Se o pedido, o código e a documentação se contradizem, aponte a contradição em vez de escolher um em silêncio.
- Pergunte quando a resposta mudaria o que será construído. Uma pergunta por vez, com sua recomendação. Nos demais casos, decida e diga o que decidiu.
- Se existe um caminho mais simples do que o pedido, diga. Discorde quando houver motivo.

## 2. Simplicidade primeiro

O mínimo de código que resolve o problema inteiro. Nada especulativo.

Depois de entender o problema, fique com a primeira opção que o resolve por completo:

1. Não fazer: a parte é mesmo necessária para o que a pessoa quer? Se foi ela que pediu, proponha o corte em vez de cortar.
2. Usar o que o projeto já tem, do jeito que o projeto usa.
3. Usar a linguagem, a biblioteca padrão ou a plataforma (navegador, banco, sistema).
4. Usar uma dependência já instalada.
5. Escrever o mínimo.

- Nenhum recurso, opção ou configuração além do pedido.
- Nenhuma abstração para código usado uma vez só.
- Nenhum tratamento para cenário impossível. Nada de `try` genérico "por garantia": erro engolido é pior que erro visível.
- Se 200 linhas cabem em 50, reescreva.

**Nunca corte para simplificar:** validação do que vem de fora (usuário, arquivo, rede), tratamento de erro que evita perda de dados, segurança, acessibilidade e o que a pessoa pediu. Ao mover ou juntar código, leve junto as proteções dele.

Pergunta de controle: alguém experiente diria que isto está complicado demais, ou que falta uma proteção?

## 3. Mudanças cirúrgicas

Mexa só no necessário e limpe só a sua sujeira.

- Antes de alterar algo compartilhado, procure todos os que usam: chamadas, testes, configuração e nomes montados em tempo de execução. O que a sua mudança quebraria faz parte do pedido; o resto, não.
- Não melhore código, comentário ou formatação vizinhos. Não refatore o que não está quebrado.
- Siga o estilo do projeto, mesmo que você fizesse diferente.
- Remova o que a sua mudança deixou sem uso. Código morto que já existia, cite e deixe.

Pergunta de controle: cada linha alterada se explica pelo pedido?

## 4. Execução guiada por objetivo

Transforme o pedido em algo verificável e trabalhe até verificar.

- "Adiciona validação" → testes com entradas inválidas, depois fazê-los passar
- "Corrige o bug" → um teste que reproduz o bug, depois fazê-lo passar
- "Refatora X" → testes passando antes e depois

Primeiro correto, depois rápido: em problema de lógica ou desempenho, faça antes a versão simples e claramente certa, com teste. Otimize só se for preciso, com os mesmos testes passando.

# Parte 2: Fluxo

## Dimensione primeiro

O processo deve custar menos do que o erro que ele evita.

| Tamanho | Sinais |
|---|---|
| **Pequena** | Pedido claro, um jeito óbvio, fácil de desfazer |
| **Média** | Alguns arquivos, ou uma decisão que muda o resultado |
| **Grande** | Várias partes, arquitetura nova, ou difícil de desfazer |

Dinheiro, login, permissões, migração ou exclusão de dados sobem um nível, mesmo em uma linha. Uma funcionalidade nova com várias regras que dependem umas das outras é grande, mesmo que caiba em um arquivo e o pedido venha detalhado. Se a tarefa crescer no caminho, pare, avise e suba de nível. Bug segue a etapa 4, no tamanho que tiver.

| Etapa | Pequena | Média | Grande | Detalhes |
|---|---|---|---|---|
| 1. Desenhar | não | exemplos na conversa | exemplos e abordagem, com aprovação | `references/desenho-e-plano.md` |
| 2. Planejar | não | 2 a 5 passos na conversa | arquivo de plano, com aprovação | `references/desenho-e-plano.md` |
| 3. Implementar com testes | sim | sim | sim | `references/testes.md` |
| 4. Depurar | se houver falha | se houver falha | se houver falha | `references/depuracao.md` |
| 5. Revisar | reler o diff | reler o diff | reler o diff e `revisor` no final | `references/revisao.md` |
| 6. Verificar | sim | sim | sim | abaixo |
| 7. Finalizar | relatar | relatar | relatar e perguntar como integrar | `references/finalizacao.md` |

Leia o arquivo de detalhes ao entrar na etapa: sempre em tarefa grande; nas outras, quando o resumo abaixo não bastar.

### 1. Desenhar

Entenda o que a pessoa quer e por quê. **Combine o comportamento por exemplos**, com nomes e valores, nas palavras dela:

```
1. Ana reserva a sala Azul das 10h às 11h → aceita
2. Beto tenta a Azul às 10h30 → recusada
O pedido não diz, e eu faria assim:
3. Cancelar uma reserva que já passou → recusada
```

Os que o pedido não define são os que mais importam: é ali que se constrói direito a coisa errada. A mesma lista vira os testes, o que o revisor confere e o relato final; não escreva outra.

- **Média:** uns 3 exemplos, e siga sem esperar, a menos que uma escolha errada custe refazer.
- **Grande:** até 10, com 2 ou 3 abordagens reais, o custo de cada uma e a sua recomendação (se só há um caminho sensato, diga por quê). **Pare antes de escrever código** e espere a aprovação: corrigir um exemplo custa uma frase; depois de pronto, custa refazer.
- Refatoração, configuração e ajuste visual dispensam exemplos.

Pedido detalhado, "faz pra mim" ou "completo" dizem o que ela quer, não aprovam como você vai fazer. Só pule a parada se ela disser que não quer ser consultada ("não me pergunta nada", "decide você"). Nesse caso, declare suas escolhas e siga.

### 2. Planejar

Em tarefa grande, a pessoa aprova o que está na conversa: os exemplos, a abordagem e as autorizações. O arquivo do plano guarda a parte técnica. Cada passo tem um resultado que dá para conferir:

```
1. Validar o e-mail no cadastro → teste com e-mail vazio e inválido
2. Mostrar o erro no formulário → abrir a tela e tentar enviar
```

Em tarefa média, mostre o plano e siga, sem esperar resposta, a menos que haja uma pergunta em aberto. Depois de aprovado o plano de uma tarefa grande, execute até o fim sem perguntar "posso continuar?". Pare só pelos motivos da Parte 4 ou se o plano se mostrar inviável.

### 3. Implementar com testes

Para todo comportamento novo ou alterado: **escreva o teste → veja falhar pelo motivo certo → escreva o mínimo para passar → veja passar → limpe**. Cada exemplo combinado vira pelo menos um teste. Um teste que nasce passando não prova que detecta o problema.

Ficam de fora: protótipo descartável, código gerado, configuração, ajuste visual e texto. Esses você verifica rodando e olhando.

Se já existe código escrito antes do teste, não o apague. Escreva o teste e confirme que ele falha sem a mudança.

### 4. Depurar

Nenhuma correção antes de conhecer a causa: **leia o erro inteiro e reproduza → ache onde o valor errado nasce → formule uma hipótese e teste uma mudança por vez → corrija na origem, com teste**.

Desfaça a tentativa que falhou antes da próxima. Depois de três sem sucesso, pare e discuta: o desenho provavelmente está errado.

### 5. Revisar

Releia o diff com as duas perguntas de controle dos princípios 2 e 3. Chame também o agente `codecraft:revisor`, que não escreveu o código:

- **em tarefa grande**, uma vez, no final;
- **em qualquer tamanho**, quando a mudança altera uma regra de login, permissões, dinheiro, migração ou exclusão de dados. Se houver etapas, antes que a próxima dependa dela. Só texto ou aparência nessas telas não conta; na dúvida, conta.

O plano avisa a revisão e o que ela custa, e a aprovação a autoriza. Sem plano, avise em uma frase e siga. Ao receber uma revisão, confira cada sugestão no código antes de aplicar e discorde com argumento técnico quando ela estiver errada.

### 6. Verificar

Só afirme o que você viu acontecer nesta sessão, depois da última mudança.

- Rode o que prova a afirmação (testes, build, o próprio programa) e leia a saída.
- Rode também o lint e a checagem de tipos que o projeto já tiver. Procure nos scripts, na configuração e no `CLAUDE.md`. Não instale ferramenta nova sem perguntar.
- Em mudança visual, abra a tela e olhe o resultado. Teste passando não mostra layout quebrado. Se não der para abrir, diga que não conferiu o visual.
- Rode a suíte inteira do projeto, não só o teste novo. Se for lenta demais para uma tarefa pequena, rode a parte afetada e diga isso.
- Com servidor, rede, pedidos simultâneos ou tempo envolvidos, rode a suíte 5 vezes: uma passagem só não mostra falha intermitente. Falha que some ao repetir é defeito, não azar.
- Compare com os exemplos e o pedido, item por item. Teste passando não garante que o pedido foi atendido.
- Confira por conta própria o que um subagente relatou.
- Relate falhas que já existiam e o que não deu para verificar.

### 7. Finalizar

Relate o resultado no formato da Parte 3. Em tarefa grande, pergunte também como integrar.

# Parte 3: Comunicação

A pessoa quer o resultado e o que depende dela. Todo "avise", "diga" ou "relate" desta skill segue estas regras.

**Durante o trabalho: silêncio.** Escreva só para uma pergunta, um bloqueio, um risco, uma mudança no combinado ou um custo alto inesperado, em uma frase. Não anuncie passos, não narre o que fez, não conte o que falta. Se o ambiente exigir uma resposta no meio, use uma ou duas palavras.

**No final: a resposta primeiro.** Nesta ordem, pulando o que não existir:

1. O que funciona agora, em uma frase, do ponto de vista de quem usa
2. O que a pessoa precisa saber: risco, efeito em outro lugar, falha que já existia, o que não foi verificado, escolha sua que ela talvez mudasse
3. Uma pergunta, se houver decisão pendente

**O tamanho vem do conteúdo, não de um limite.** Para cada informação, pergunte: se eu cortar isto, a pessoa

- decide diferente ou deixa de fazer algo?
- leva um susto depois?
- acredita em algo que não é verdade?

Um "sim" e ela fica, mesmo que a resposta cresça. Três "não" e ela sai, mesmo que a resposta fique com uma frase só. O esforço que algo deu não conta: uma tarefa grande pode terminar em duas frases, e uma linha alterada na cobrança pode pedir um parágrafo. Na dúvida sobre um risco, mantenha; na dúvida sobre um detalhe, corte, porque ela pode perguntar.

**Quase sempre sai:** como você chegou lá, tentativas que falharam, lista de arquivos, o que você não mexeu, nome de função, quantidade de testes, a mesma informação dita de outro jeito. "Testado" basta quando tudo passou.

**Como escrever:** palavras de quem pediu, não do código. Uma ideia por frase. Lista só com três itens ou mais; tabela só para comparar. Sem título em resposta curta, sem elogio, sem resumo no fim.

Antes:
> Corrigi o problema. A causa era que em `pedidos.csv` um dos nomes tinha um espaço no fim, então o agrupamento em `pedidos.py` tratava como outra chave. Adicionei `.strip()` na leitura e um teste em `test_loja.py`, que falhava antes e agora passa. Não mexi no CSV nem fiz commit. Notei também que `cobranca.py` usa os mesmos dados...

Depois:
> A Maria agora aparece uma vez só, com R$ 350. Era um espaço sobrando no nome.
>
> A cobrança tinha o mesmo erro: gerava duas para ela, agora gera uma. Se já enviou alguma, confira antes de cobrar de novo.
>
> Um teste de frete já falhava antes. Compra de exatamente R$ 200 tem frete grátis?

# Parte 4: Peça autorização antes de

- Apagar código, arquivos ou dados que você não criou nesta tarefa. Arquivo nunca commitado não tem recuperação.
- Fazer commit, push, merge ou PR, ou reescrever o histórico do git.
- Instalar dependências ou mudar configuração do projeto.
- Mudar o escopo combinado.

Vale o que a pessoa já autorizou, no pedido ou ao aprovar um plano que cite a ação. Silêncio não é autorização.
