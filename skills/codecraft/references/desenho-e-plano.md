# Desenho e plano

Para tarefa grande, ou média com decisão em aberto. Desenho e plano ficam em **um só documento**, para não manter dois textos que dizem a mesma coisa.

## Conversa

1. **Investigue primeiro.** Leia o que a pessoa citou e o código ligado a isso, até conseguir explicar como funciona hoje e o que a mudança tocaria.
2. **Devolva o que entendeu** com suas palavras: o que ela quer, para quem e por quê. Separe o que ela disse do que você está propondo.
3. **Pergunte uma coisa por vez**, sobre o projeto dela, na linguagem dela. Enquanto o porquê não estiver claro, faça pergunta aberta. Depois, ofereça opções com a sua escolha.
4. **Avise o que ela pode não ter visto:** uma limitação, um conflito, um caminho mais barato. Uma linha, sem aumentar o escopo.
5. **Combine os exemplos**, como na etapa 1 do `SKILL.md`. Procure o que o pedido não diz: limites exatos, repetição, ordem trocada, quem pode, o que acontece com o que já existe. Mostre só os que mudariam algo para a pessoa.
6. **Mostre em vez de descrever** quando for algo visual ou uma sequência: um esboço em texto já ajuda.
7. **Apresente as abordagens** e recomende uma.

Aprovação vale para o que foi mostrado. "Gostei da ideia" não aprova um documento que ela ainda não viu.

Se forem vários projetos independentes, diga isso, combinem a ordem e trate um por vez.

**Protótipo:** se construir algo rápido e descartável responderia melhor do que conversar, ofereça. Ele dispensa testes e plano. Para virar código definitivo, volta ao fluxo.

## Documento

Salve onde o projeto já guarda esse tipo de texto. Se não houver lugar, use `docs/planos/AAAA-MM-DD-tema.md` e avise. Não faça commit dele sem autorização.

```markdown
# [Funcionalidade]

**Objetivo e motivo:** [uma ou duas frases]
**Fora do escopo:** [o que não será feito]
**Restrições:** [versões, limites, regras, com os valores exatos]
**Abordagens:** [as consideradas, a escolhida e por quê]
**Git:** [branch proposto e um commit por etapa; aprovar o plano autoriza]
**Execução:** [nesta conversa, ou um subagente por etapa; aprovar o plano autoriza]
**Revisão:** [`revisor` no final, e nas etapas de área sensível; quantas chamadas e que isso aumenta o gasto de tokens; aprovar o plano autoriza]

## Exemplos combinados
[A lista aprovada, numerada: situação → resultado. Marque os que o pedido não
definia. Acrescente até cinco falhas técnicas que mais provavelmente atingiriam
quem usa. Cada item vira um teste na etapa dona do código.]

## Etapas
### 1. [Nome]
- Arquivos: [caminhos exatos]
- Usa / entrega: [nomes e assinaturas que outras etapas dependem]
- [ ] Teste: [números dos exemplos cobertos e o que mais verifica]
- [ ] Implementação: [assinatura; o corpo só se não for óbvio]
- [ ] Verificação: [comando e resultado esperado]
```

- Cada etapa entrega algo que funciona e pode ser testado sozinho.
- Um passo está bom quando só há um jeito razoável de executá-lo. "Tratar casos extremos" não decide nada; o corpo inteiro da função já é o código.
- Antes de mostrar, confira: todo requisito e todo exemplo têm etapa? Os nomes batem entre etapas? O plano está mais longo que o código?

## Execução

- Antes de começar, veja se os testes atuais passam, para não confundir falha antiga com nova. Se falharem, avise.
- Não trabalhe direto na `main` sem a pessoa pedir. Se ela autorizou branch, crie antes da primeira edição. Só use worktree se ela quiser ou se o ambiente já oferecer.
- Feche cada etapa antes de abrir a próxima: suíte inteira passando, diff relido e, em área sensível, revisão (`revisao.md`) com os problemas críticos e importantes corrigidos. Um erro na etapa 2 custa pouco na etapa 2 e muito na 6.
- Marque as caixas do plano ao concluir cada etapa. Se a conversa for resumida, o arquivo e o `git log` dizem onde você parou.
- Se o plano estiver errado, faça a menor mudança que atenda ao objetivo, anote no documento o que decidiu e por quê, e relate no final.
- Com cinco etapas ou mais, proponha no plano um subagente novo por etapa, se o ambiente permitir: a conversa longa faz perder detalhes. Passe a cada um a etapa, as restrições e as assinaturas de que ela depende. Rode em sequência; em paralelo, só etapas independentes que não mexem nos mesmos arquivos. Confira o resultado de cada um no diff e nos testes.
