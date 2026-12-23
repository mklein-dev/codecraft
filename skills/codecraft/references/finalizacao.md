# Finalização

Para tarefa grande, quando a pessoa pedir para integrar, ou para atualizar a ficha do projeto.

1. **Rode a suíte inteira** no estado exato que será integrado. Se falhar, relate e pare aqui.
2. **Confira o `git status`.** Liste arquivos nunca commitados. Eles não existem em nenhum outro lugar, então não os apague por nenhum meio (`rm`, `git clean`, `git stash`, remoção forçada de worktree) sem a pessoa decidir sobre eles.
3. **Pergunte como integrar**, se ainda não estiver combinado:
   - juntar à branch de origem, localmente
   - enviar e abrir um PR
   - deixar a branch como está
4. **Execute só o que foi escolhido.**
   - Confirme qual é a branch de origem antes do merge, e rode os testes de novo depois dele.
   - Push recusado quer dizer que o remoto mudou: investigue. Nunca force sem pedido explícito.
   - No PR, siga o modelo do projeto e inclua o que ficou pendente.
   - Mantenha a branch e o worktree enquanto o PR estiver aberto.

Descartar o trabalho só a pedido. Antes, mostre exatamente o que será perdido e espere a confirmação.

**Relato final:** no formato da Parte 3 do `SKILL.md`. Das decisões que você tomou pela pessoa, diga o custo se estiverem erradas.

## Ficha do projeto

Uma seção curta no `CLAUDE.md`, lida em toda sessão e por todo agente:

```markdown
## Ficha do projeto
- Rodar: [comando]
- Testar: [comando, e quando repetir]
- Área sensível: [arquivos ou telas]
- Já deu errado: [o que aconteceu e como evitar]
```

- Até 10 linhas. Para entrar uma, tire a que venceu ou se repete.
- Só o que não está óbvio no projeto. Nada de senha, chave ou dado de cliente.
- Proponha a linha pronta, no relato final, e só quando houver algo novo.
