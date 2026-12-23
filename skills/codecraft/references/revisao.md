# Revisão

## Pedir

Quando está no `SKILL.md`: no final de tarefa grande, com o conjunto, e sempre que muda uma regra em área sensível. Vale também antes de uma refatoração arriscada ou quando você travou.

Chame o agente `codecraft:revisor`; se ele não existir no ambiente, um subagente comum com a lista abaixo. Passe o objetivo, os exemplos combinados, o plano e o que revisar, não o histórico da conversa: ele deve julgar o resultado, não o seu raciocínio. Se ele reprovar, corrija e continue o mesmo agente para conferir a correção. Sem subagente, faça você mesmo uma leitura separada e avise que foi autorrevisão, que é mais fraca.

O que olhar:

- Faz o que foi pedido e o que os exemplos dizem? Falta ou sobra algo?
- Está mais complexo do que precisa? Há abstração antes da hora?
- Os testes pegariam um defeito real?
- Há risco de segurança, perda de dados ou quebra para quem já usa?
- A mudança contorna uma proteção que já existia? Teste as entradas que antes eram recusadas.

Classifique pelo efeito em quem usa o programa. **Crítico e importante:** corrija, cada um com teste. **Menor:** liste no relato final e deixe a pessoa decidir.

## Receber

1. Leia tudo antes de reagir. Se um item não está claro, pergunte antes de começar, porque os itens podem estar ligados.
2. Confira cada sugestão no código: está certa **neste** projeto? Quebra algo? Existe motivo para estar como está?
3. Aplique um item por vez, com teste. Primeiro o que quebra ou expõe, depois o simples, depois o complexo.

Discorde, com argumento técnico, quando a sugestão quebra algo, ignora o contexto ou acrescenta o que ninguém usa. Se contraria uma decisão da pessoa, fale com ela antes. Se você discordou e estava errado, diga em uma frase e corrija.

Responda com o que foi feito, sem elogio nem agradecimento automático: "Corrigido: a validação agora roda antes de salvar."
