# Codecraft

**Faz o Claude Code trabalhar como um programador cuidadoso: entende antes de escrever, escreve só o necessário e só diz que está pronto depois de conferir.**

Agentes de IA escrevem código rápido. O problema é o que costuma vir junto: suposições que ninguém confirmou, código maior do que precisava, mudanças que você não pediu e um "está funcionando" que ninguém verificou.

O Codecraft é um plugin que dá ao Claude um método para evitar isso, na medida de cada tarefa. Corrigir um texto não pede reunião. Mexer em cobrança pede plano.

| Sem método, o risco é | Com o Codecraft |
|---|---|
| Adivinhar o que você quis dizer | Combina exemplos concretos antes de codar |
| Construir além do pedido | Faz o mínimo que resolve o problema inteiro |
| Alterar o que estava funcionando | Mexe só no necessário e confere quem mais usa |
| Dizer "pronto" sem testar | Só afirma o que viu acontecer, e chama um revisor quando o erro custa caro |
| Encher a tela de relatos | Fica em silêncio e entrega o resultado |
| Repetir o mesmo erro na próxima sessão | Propõe anotar na ficha do projeto o que deu errado |

**Instale em dois comandos** e peça o que você já pediria:

```
/plugin marketplace add mklein-dev/codecraft
/plugin install codecraft@codecraft
```

## Sumário

- [Como funciona](#como-funciona)
- [Um exemplo do começo ao fim](#um-exemplo-do-começo-ao-fim)
- [Princípios](#princípios)
- [Fluxo de trabalho](#fluxo-de-trabalho)
- [Comunicação](#comunicação)
- [Autorizações](#autorizações)
- [Revisor e QA](#revisor-e-qa)
- [Ficha do projeto](#ficha-do-projeto)
- [Instalar e usar](#instalar-e-usar)
- [Estrutura](#estrutura)
- [Novidades](#novidades)

## Como funciona

O método tem quatro partes:

1. **Princípios:** valem em toda linha de código.
2. **Fluxo:** etapas que entram conforme o tamanho da tarefa.
3. **Comunicação:** o que o Claude diz, e quando.
4. **Autorizações:** o que ele precisa perguntar antes de fazer.

Se houver conflito, a ordem de prioridade é: seu pedido, instruções do projeto (`CLAUDE.md`), princípios e fluxo.

Quem planeja, escreve, testa e entrega é a mesma sessão, sem perder contexto no caminho. Um segundo agente, o `revisor`, entra quando o erro custa caro.

## Um exemplo do começo ao fim

Você pede: *"Faz uma página para reservar as salas de reunião."* É uma tarefa grande, então o Claude para antes de codar e mostra algo assim:

> 1. Ana reserva a Azul das 10h às 11h → aceita
> 2. Beto tenta a Azul às 10h30 → recusada
>
> O pedido não diz, e eu faria assim:
>
> 3. São 14h10 e alguém reserva a partir das 14h → recusada
> 4. Ana cancela uma reserva que já começou → recusado
>
> A página abre só no seu computador ou para o escritório todo?

Você responde: *"A 4 pode aceitar. Só no meu computador. Pode seguir."*

Daí em diante ele vai até o fim: transforma os exemplos em testes, escreve o código, chama o `revisor`, corrige o que ele achar e confere na tela. Só volta a falar com você se surgir uma dúvida que muda o resultado ou algo que precise de autorização.

No final, diz quais exemplos funcionam, o que não conseguiu verificar e pergunta como integrar.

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
| 1. Desenhar | não | uns 3 exemplos na conversa | até 10 exemplos e a abordagem, com aprovação |
| 2. Planejar | não | 2 a 5 passos na conversa | arquivo de plano, com aprovação |
| 3. Implementar com testes | sim | sim | sim |
| 4. Depurar | se falhar | se falhar | se falhar |
| 5. Revisar | reler o diff | reler o diff | reler o diff e `revisor` |
| 6. Verificar | sim | sim | sim |
| 7. Finalizar | relatar | relatar | relatar e perguntar como integrar |

### 1. Desenhar

Entender o que você quer e por quê, e combinar o comportamento por exemplos:

```
1. Ana reserva a sala Azul das 10h às 11h → aceita
2. Beto tenta a Azul às 10h30 → recusada
O pedido não diz, e eu faria assim:
3. Cancelar uma reserva que já passou → recusada
```

O que o pedido não diz é onde mais se constrói a coisa errada, por isso vem separado. Você corrige com uma frase, sem ler nada técnico. A mesma lista vira os testes, o que o revisor confere e o relatório final.

Em tarefa média, os exemplos aparecem e o trabalho segue, a menos que uma escolha errada custe refazer. Em tarefa grande, vêm junto as abordagens com o custo de cada uma e uma recomendação, e nenhum código é escrito antes da aprovação. Para pular essa parada, diga algo como "decide você". Refatoração, configuração e ajuste visual dispensam exemplos.

### 2. Planejar

Cada passo tem um resultado que dá para conferir. Em tarefa grande, você aprova o que aparece na conversa: os exemplos, a abordagem e as autorizações. A parte técnica fica em um documento, com o que fica fora do escopo e as etapas.

### 3. Implementar com testes

O ciclo para todo comportamento novo ou alterado:

1. Escrever o teste.
2. Ver o teste falhar pelo motivo certo.
3. Escrever o mínimo para passar.
4. Ver passar.
5. Limpar o código escrito.

Cada exemplo combinado vira pelo menos um teste.

Um bom teste aponta um defeito real, tem o valor esperado escrito à mão e usa o código de verdade. Protótipo descartável, configuração, ajuste visual e texto são conferidos rodando e olhando.

### 4. Depurar

Nenhuma correção antes de conhecer a causa:

1. Ler o erro inteiro e reproduzir.
2. Achar onde o valor errado nasce.
3. Formular uma hipótese e testar uma mudança por vez.
4. Corrigir na origem, com teste.

Depois de três tentativas sem sucesso, o Claude para e discute, porque o problema provavelmente está no desenho.

Se o bug já tinha passado por testes ou revisão, ele também diz por que escapou e propõe anotar isso na ficha do projeto.

### 5. Revisar

O diff é relido em toda tarefa. O `revisor`, um segundo agente que não escreveu o código, entra no final de tarefa grande e, em qualquer tamanho, quando a mudança altera uma regra de login, permissões, dinheiro, migração ou exclusão de dados. O plano avisa isso e o custo, e aprovar o plano autoriza; sem plano, o Claude avisa e segue. Cada sugestão é conferida no código antes de ser aplicada.

### 6. Verificar

Só se afirma o que foi visto acontecer, depois da última mudança:

- rodar os testes, o build ou o programa, e ler a saída;
- rodar o lint e a checagem de tipos que o projeto já tiver;
- abrir a tela em mudança visual;
- repetir a suíte 5 vezes quando há servidor, rede, pedidos simultâneos ou tempo envolvidos, porque uma passagem só não mostra falha intermitente;
- comparar com os exemplos e o pedido, item por item;
- relatar o que não deu para verificar.

### 7. Finalizar

Relatar o resultado. Em tarefa grande, perguntar como integrar: juntar localmente, abrir um PR ou deixar a branch como está. Se algo novo foi descoberto sobre o projeto, propor uma linha para a ficha.

## Comunicação

**Durante o trabalho, silêncio.** O Claude só escreve para mostrar os exemplos e o plano, uma pergunta, um bloqueio, um risco, uma mudança no combinado ou um custo alto inesperado.

**No final, a resposta vem primeiro:**

1. O que funciona agora, do ponto de vista de quem usa, exemplo por exemplo se eles foram combinados.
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

## Revisor e QA

Dois agentes conferem o trabalho. Eles começam sem o histórico da conversa, e por isso enxergam o que quem escreveu deixou passar. Nenhum dos dois edita código: apontam, e a sessão principal corrige.

| | `revisor` | `qa` |
|---|---|---|
| **O que faz** | lê o código | usa o programa |
| **Procura** | bugs, falhas de segurança, perda de dados, testes fracos e excesso | item do pedido que não funciona, entrada vazia, inválida, repetida ou no limite, tela quebrada no celular ou no computador |
| **Responde** | `APROVADO` ou `REPROVADO`, com arquivo, linha, efeito e correção sugerida | `APROVADO`, `REPROVADO` ou `INCOMPLETO`, com a prova de cada item |
| **Quando entra** | sozinho, no final de tarefa grande e ao mudar regra em área sensível; ou com `/codecraft:revisar` | só com `/codecraft:testar` |

Os comandos aceitam um alvo: `/codecraft:revisar o projeto todo`, `/codecraft:testar o cadastro`. Sem alvo, valem para a mudança atual. Eles relatam e não corrigem nada sem você pedir.

**O que saber antes:**

- Cada chamada é uma conversa à parte e gasta tokens. O `qa` costuma gastar mais, porque usa o programa de verdade.
- A proibição de editar não é um bloqueio completo, porque os dois têm acesso ao terminal.
- O `qa` usa as ferramentas conectadas para abrir o navegador. Ele é instruído a não usar as demais, mas não há bloqueio.
- Aprovado não quer dizer sem defeito. Em algo que lida com dinheiro ou dados de clientes, vale também a revisão de uma pessoa.

## Ficha do projeto

Uma seção curta no `CLAUDE.md` do seu projeto, com o que o Claude teria de redescobrir a cada sessão:

```markdown
## Ficha do projeto
- Rodar: python app.py --porta 8765
- Testar: python -m unittest (5 vezes se mexer no servidor)
- Área sensível: cancelamento de reservas
- Já deu errado: responder sem ler o corpo do pedido derruba a conexão no Windows
```

Quando descobre algo novo, ou quando um bug escapou dos testes, o Claude propõe a linha e só grava se você aprovar. São até 10 linhas, sem senhas nem dados de clientes. Os agentes também a leem.

## Instalar e usar

No Claude Code:

```
/plugin marketplace add mklein-dev/codecraft
/plugin install codecraft@codecraft
```

Depois, abra uma sessão nova e peça normalmente: "cria essa tela", "tá dando erro", "refatora isso". Não precisa chamar a skill: no início de cada sessão, o plugin avisa o Claude para usá-la em tarefas de código.

| Comando | Quando usar |
|---|---|
| `/codecraft:codecraft` | se em algum pedido o método não for seguido |
| `/codecraft:revisar` | para ter uma segunda opinião sobre o código |
| `/codecraft:testar` | para conferir se o pedido funciona de verdade |

### Atualizar

O Claude Code não atualiza plugins de terceiros sozinho, a menos que você ligue essa opção. Para pegar a versão nova:

```
/plugin marketplace update codecraft
```

Depois abra `/plugin`, vá em **Installed**, escolha o codecraft e **Update now**. Rode `/reload-plugins` ou abra uma sessão nova.

### Voltar para a 1.3.0

Remova o marketplace em `/plugin` e adicione de novo, preso à versão:

```
/plugin marketplace add mklein-dev/codecraft#v1.3.0
/plugin install codecraft@codecraft
```

## Estrutura

```
.claude-plugin/          dados do plugin e do marketplace
skills/codecraft/
  SKILL.md               o método completo
  CREDITOS.md            licença
  references/            detalhes de cada etapa, lidos quando necessário
skills/revisar/          comando que chama o revisor
skills/testar/           comando que chama o qa
agents/                  revisor e qa
hooks/                   lembrete enviado no início de cada sessão
```

## Novidades

### 1.4.0

- Combina o comportamento por exemplos concretos antes de codar.
- Chama o `revisor` sempre que muda uma regra em área sensível, e uma vez no final de tarefa grande, em vez de a cada etapa.
- Repete os testes quando há servidor, rede, pedidos simultâneos ou tempo envolvidos.
- Traz os agentes `revisor` e `qa`, com os comandos `/codecraft:revisar` e `/codecraft:testar`.
- Propõe a ficha do projeto e, quando um bug escapa, diz por quê.
- Encurta as regras de comunicação.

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
