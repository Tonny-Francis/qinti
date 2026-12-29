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
braço não conseguiria pegá-la. O suporte vai ser redesenhado.

## Conversar sem se ouvir

Microfones e alto-falantes ficam perto um do outro e dos motores. Separar a voz da pessoa da
voz dele ainda está em aberto.
