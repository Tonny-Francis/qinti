# Dificuldades

[← Voltar](../README.md)

O que deu trabalho até aqui. Tudo foi visto em cálculo ou simulação; nada foi testado em peça
real.

## Força com pouco dinheiro

Atuadores prontos para robô resolveriam a força, mas custam mais que o resto do projeto. O
caminho escolhido foi usar motores comuns com redutores impressos em 3D. O preço cai, e o
risco sobe: ainda não sabemos quanto tempo um redutor impresso aguenta. É a maior dúvida do
projeto.

## O ombro carrega tudo

Cada grama na ponta pesa muito mais no ombro. Aliviar as peças ajudou, e uma mola divide o
esforço com o motor. Mola forte demais também atrapalha, porque empurra o braço quando ele
está vazio.

## Ele treme se parar de repente

Na simulação, uma freada seca balança a ponta mais de vinte vezes o que balança uma parada
suave. A solução não foi mecânica, foi de movimento: partir e parar com calma.

## E se faltar energia?

Sem energia, os motores soltam e o braço cai em menos de um segundo. Foi o defeito mais
sério que a simulação mostrou. A ideia atual é fazer os próprios motores frearem a descida.
Falta provar na bancada.

## Movimentos que travam no meio

Um caminho pode começar bem e terminar com uma junta no limite ou o braço batendo nele mesmo.
Agora ele ensaia o movimento no computador antes de sair e procura outro jeito se for preciso.

![Comparação do movimento com e sem ensaio](../imagens/ensaio-do-movimento.jpg)

## Cabos

O corpo liso obriga os cabos a passar por fora nas juntas. Eles não podem esticar, prender
nem encostar no corpo. Incluir os cabos no ensaio resolveu isso na simulação, ao custo de
recusar alguns movimentos.

## Guardar uma ponta e pegar de volta

Parecia simples. No primeiro desenho, a ponta guardada ficava apoiada no próprio encaixe, e o
braço não conseguiria pegá-la. Havia um segundo problema: o encaixe segurava com mais força do
que o braço consegue puxar.

No desenho novo, um suporte aberto segura a ponta pelo pescoço, e a própria descida destrava o
encaixe. Na simulação, ele guarda uma ponta e pega a outra sem bater. Falta provar com peças de
verdade, que nunca encaixam tão certo quanto no computador.

![Troca do abajur pela garra](../imagens/troca-de-ponta.jpg)

## Desviar é mais difícil do que parece

A primeira ideia era tirar só o cotovelo do caminho e deixar o rosto parado. Com uma mão de
tamanho real, isso quase nunca deu tempo. Quando o rosto também sai do lugar, ele escapa em
cerca de metade das vezes que a mão vem devagar, e quase nunca quando ela vem rápido.

O teste também mostrou que ele enxerga mal o que vem da frente, justo onde a pessoa senta. A
posição dos sensores está sendo revista.

![A mão se aproxima e o Qinti sai do caminho](../imagens/desvio-da-mao.jpg)

## Fios demais

Quando o esquema elétrico ficou completo, apareceu uma lista longa de peças pequenas. Soltas
dentro do corpo, virariam bagunça e risco de curto. Por isso ele ganhou placas próprias, já
desenhadas para montar em casa, só com ferro de solda. Nenhuma foi fabricada ainda. [Veja como são](placas.md).

## Conversar sem se ouvir

Microfones e alto-falantes ficam perto um do outro e dos motores. Separar a voz da pessoa da
voz dele ainda está em aberto.
