A rede hopfield criada teve por objetivo reconhecer os números de 0 a 9. Como entrada, é fornecida um conjunto de matrizes sendo que, cada matriz representa um número. A partir do tamanho dos dados de entrada é construída uma matriz de pesos que
armazena as características e é utilizada no teste. A figura um mostra o exemplo da saída.

![](https://github.com/alef123vinicius/TesteRedeHopfield/blob/master/numeros.PNG)

Pode-se notar no exemplo utilizando entradas 5x5 que a matriz resultante tinha
dimensões 25x25 e armazenava até 5 números, porém para alguns casos começa a trazer
resultados estranhos e muitos ruídos. A conclusão foi que se a entrada tivesse proporção
maior em termos de tamanho da matriz, a resposta gerada poderia armazenar mais
números, o que leva a pensar que para armazenar muitos dados é preciso uma matriz de
dimensão muito elevada, podendo se tornar inviável para alguns casos.