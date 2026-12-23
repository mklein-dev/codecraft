# Codecraft

Plugin para o Claude Code com um método de trabalho para código. O processo acompanha o tamanho da tarefa: direto nas pequenas, com desenho, plano e aprovação nas grandes.

- **Princípios:** pensar antes, manter simples, mexer só no necessário e verificar o resultado.
- **Fluxo:** desenhar, planejar, implementar com testes, depurar, revisar, verificar e finalizar.
- **Comunicação:** sem narração durante o trabalho; no final, a resposta primeiro.
- **Autorizações:** o que o Claude precisa perguntar antes de fazer.

## Instalar

No Claude Code:

```
/plugin marketplace add mklein-dev/codecraft
/plugin install codecraft@codecraft
```

O Claude usa a skill sozinho em pedidos de código. Para garantir, comece com `/codecraft:codecraft`.

## Créditos

Adapta karpathy-guidelines, Superpowers e ponytail, todos sob licença MIT. Os detalhes e a licença estão em [CREDITOS.md](skills/codecraft/CREDITOS.md).
