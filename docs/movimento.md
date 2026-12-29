# Movimento

[← Voltar](../README.md)

> Tudo aqui foi testado em simulação. O programa do braço real ainda não foi escrito.

## Um eixo a mais

Para pôr a tela em qualquer posição e ângulo bastam 6 eixos. O Qinti tem 7. Com o que sobra,
quase sempre dá para mudar o cotovelo de lugar **sem mexer a tela**.

## Desviar de uma mão

Mexer só o cotovelo não basta para desviar. O programa procura uma pose fora do caminho da mão,
confere se dá tempo de chegar lá e só então sai. Depois que a mão vai embora, ele volta. Se não
dá tempo, fica parado.

![A mão se aproxima e o Qinti sai do caminho](../imagens/desvio-da-mao.jpg)

## Ensaio antes de sair

Antes de mover, o programa repete o movimento no computador e confere fim de curso, corpo,
mesa e cabos. Se algo for bater, ele tenta mudar o cotovelo ou recolher o braço primeiro. Se
não houver saída, recusa o movimento.

![Comparação do movimento com e sem ensaio](../imagens/ensaio-do-movimento.jpg)

## Posições a evitar

Em três posições, um movimento pequeno da ponta pede um giro muito rápido das juntas.

![Cotovelo reto, punho reto e ombro em pé](../imagens/posicoes-a-evitar.jpg)

O programa segue cinco regras:

1. Preferir ficar fora dessas faixas.
2. Usar o eixo que sobra para se afastar delas.
3. Deixar o movimento inteiro mais lento se uma junta for girar rápido demais.
4. Frear antes do fim de curso.
5. Parar quando o alvo estiver fora do alcance.

## Suavidade

Todo movimento tem partida e parada suaves. Com peso na garra, ele se move mais devagar.
