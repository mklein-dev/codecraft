# Testes

## O ciclo

1. **Falhar.** Um teste, um comportamento, nome que diz o que se espera. Rode e confirme que falha porque o comportamento falta, não por erro de digitação ou importação.
2. **Passar.** O código mais simples que faz o teste passar. Nada além do que ele pede.
3. **Limpar.** Com tudo verde, melhore nomes e remova duplicação **do código que você escreveu**. Sem comportamento novo.

Se o teste passa de primeira, ele testa algo que já existia: corrija o teste.

**Código escrito antes do teste:** mantenha. Escreva o teste, desfaça só o seu trecho por um momento, veja falhar, restaure e veja passar.

**Área sem testes:** cubra o comportamento que você vai mexer, não o arquivo inteiro.

**Projeto sem testes:** não instale um framework sem perguntar. Use o que a linguagem já traz ou um script temporário, e diga isso.

## Um bom teste

- **Aponta um defeito.** Antes de escrever, responda: que mudança errada no código faria este teste falhar? Se não há resposta, ele não protege nada.
- **Tem o valor esperado escrito à mão.** Se o esperado é calculado pelo próprio código testado, ele passa sempre.
- **Verifica comportamento, não texto nem estrutura interna.** Em vez de `MAX_TENTATIVAS == 5`, teste que a sexta tentativa não acontece.
- **Testa o seu código, não a biblioteca.** Construtor, getter e repasse simples não precisam de teste próprio.
- **Usa o código real.** Simule só o que é lento ou externo, com a estrutura completa da resposta verdadeira, e nunca verifique a própria simulação.
- **Não deixa rastro na produção.** Método que só o teste usa fica nos utilitários de teste.

Se o teste está difícil de escrever, o desenho costuma estar complicado: simplifique a interface antes de encher de simulações.

## Antes de encerrar

Imagine estes defeitos no código. Algum teste pegaria cada um dos que são realistas aqui?

- valor ou argumento errado
- ramo errado do `if`
- efeito que deixou de acontecer
- retorno vazio
- entrada vazia, zero, malformada ou sem permissão

Quando um teste antigo falhar, corrija o código. Só mude o teste se o comportamento esperado mudou de propósito, e diga isso.
