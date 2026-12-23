# Codecraft

Plugin para o [Claude Code](https://claude.com/claude-code) com um método de trabalho para programação. A ideia central: **o processo deve custar menos do que o erro que ele evita**. Uma mudança pequena é feita direto; uma funcionalidade grande passa por desenho, plano e aprovação antes do código.

## De onde veio

O Codecraft une três trabalhos, sem repetições nem regras que se contradizem:

| Origem | O que foi aproveitado |
|---|---|
| karpathy-guidelines (observações de Andrej Karpathy) | Os quatro princípios: pensar antes, simplicidade, mudanças cirúrgicas e objetivo verificável |
| [Superpowers](https://github.com/obra/superpowers), de Jesse Vincent | O fluxo: desenho, plano, testes primeiro, depuração pela causa, revisão e verificação |
| [ponytail](https://github.com/DietrichGebert/ponytail), de DietrichGebert | Regras contra código desnecessário |

## Como funciona

O método tem quatro partes.

### 1. Princípios (valem em toda tarefa)

- **Pense antes de codar:** ler o código, dizer as suposições e perguntar quando a resposta muda o que será feito.
- **Simplicidade primeiro:** usar o que o projeto, a linguagem ou uma dependência instalada já oferecem antes de escrever código novo. Nunca cortar validação de entrada, proteção contra perda de dados, segurança ou acessibilidade.
- **Mudanças cirúrgicas:** mexer só no necessário e, antes de alterar algo compartilhado, procurar quem usa.
- **Objetivo verificável:** transformar o pedido em algo que dá para conferir e só parar depois de conferir.

### 2. Fluxo (proporcional ao tamanho)

| Etapa | Pequena | Média | Grande |
|---|---|---|---|
| Desenhar | não | se houver decisão em aberto | sim, com aprovação |
| Planejar | não | 2 a 5 passos na conversa | arquivo de plano, com aprovação |
| Implementar com testes | sim | sim | sim |
| Depurar | se falhar | se falhar | se falhar |
| Revisar | reler o diff | reler o diff | revisor independente |
| Verificar | sim | sim | sim |
| Finalizar | relatar | relatar | relatar e perguntar como integrar |

Tarefas com dinheiro, login, permissões, migração ou exclusão de dados sobem um nível.

### 3. Comunicação

Sem narração durante o trabalho. No final vem o resultado, depois o que a pessoa precisa saber (riscos, o que não foi verificado) e, se houver, uma pergunta. O tamanho da resposta vem do conteúdo, não de um limite fixo.

### 4. Autorizações

O Claude pergunta antes de apagar o que não criou, fazer commit, push ou PR, instalar dependências, mudar configuração ou mudar o escopo.

## Instalar

No Claude Code:

```
/plugin marketplace add mklein-dev/codecraft
/plugin install codecraft@codecraft
```

Depois, abra uma sessão nova.

## Usar

Peça normalmente: "cria essa tela", "tá dando erro", "refatora isso". A skill foi descrita para ser acionada sozinha em pedidos de código, mas esse acionamento ainda não foi testado. Para garantir, comece com `/codecraft:codecraft`.

Para pular a aprovação em uma tarefa grande, diga algo como "decide você".

## Testes

Comparação em 54 execuções (6 tarefas, 3 cenários, 3 rodadas), com correção por script. Médias por execução:

| | Sem skill | Superpowers | Codecraft |
|---|---|---|---|
| Critérios atendidos | 97% | 100% | 100% |
| Tokens processados | 277 mil | 495 mil | 275 mil |
| Tempo | 49 s | 77 s | 49 s |

Limites do teste:

- Quem escreveu a skill (o Claude) também escreveu as tarefas e os critérios.
- As tarefas eram pequenas; a maior tinha cerca de 180 linhas. Quase tudo bateu no teto da nota.
- Revisão por outro agente e acionamento automático não foram testados.
- O teste foi feito antes do ajuste que reforça a aprovação em tarefas grandes. Com ele, o gasto nessas tarefas deve aumentar.

## Estrutura

```
.claude-plugin/          dados do plugin e do marketplace
skills/codecraft/
  SKILL.md               o método completo
  CREDITOS.md            créditos e licença
  references/            detalhes de cada etapa, lidos quando necessário
```

## Créditos e licença

As obras de origem usam licença MIT. O aviso está em [CREDITOS.md](skills/codecraft/CREDITOS.md).
