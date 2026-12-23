# Depuração

Corrigir o sintoma costuma esconder o defeito e criar outro. Bug simples também tem causa; só leva menos tempo para achar.

## 1. Investigar

- Leia a mensagem e o rastro inteiros, com linhas e códigos.
- Reproduza. Se não reproduz sempre, junte mais dados em vez de chutar.
- Veja o que mudou: diff, commits, dependências, configuração, ambiente.
- **Siga o valor errado para trás** até onde ele nasce. Quem chamou com esse valor? E quem chamou antes?
- Com várias partes envolvidas (tela → API → banco), registre o que entra e sai de cada uma, rode uma vez e descubra em qual quebra. Remova esses registros depois.

## 2. Comparar

Ache um trecho parecido que funciona e liste as diferenças, inclusive as que parecem não importar.

## 3. Hipótese

"Acho que a causa é X, porque Y." Teste com a menor mudança possível, uma variável por vez. Não funcionou? Desfaça e formule outra. Se não entende algo, diga.

## 4. Corrigir

1. Escreva o teste que reproduz o bug, pelo ciclo de `testes.md`.
2. Veja quem mais usa o trecho: outros lugares podem ter o mesmo bug ou depender do comportamento atual.
3. Corrija na origem, uma mudança só, sem aproveitar para melhorar o resto. Avise o que mudou nesses outros lugares.

**Por que escapou?** Se o bug já tinha passado por testes ou revisão, diga em uma frase o que faltou e proponha a linha "Já deu errado" da ficha do projeto (`finalizacao.md`).

**Proteção extra:** corrigir na origem basta na maioria dos casos. Acrescente uma segunda checagem perto da operação só quando o erro for caro ou irreversível: dinheiro, permissões, exclusão de dados.

**Esperas em teste:** troque tempo fixo por espera de uma condição.

## Quando parar

Depois de três correções sem sucesso, ou se cada uma revela um problema novo em outro lugar, o defeito provavelmente está no desenho. Conte o que tentou, o que aprendeu e discuta antes da quarta.

Se a causa for mesmo externa ou de tempo, documente o que investigou e trate o caso com repetição, limite de tempo ou mensagem clara.
