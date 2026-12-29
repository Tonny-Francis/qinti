# Segurança

[← Voltar](../README.md)

> [!WARNING]
> O Qinti é um conceito e **não passou por avaliação de segurança**. Não use este material
> para construir um braço que trabalhe perto de pessoas. As medidas abaixo são intenções de
> projeto, testadas no máximo em simulação.

## Princípios

- A conversa pede, e o controle do braço decide. Nenhum comando de voz passa por cima dos limites.
- Parada de emergência física, além da parada por programa.
- Sem sinal, com erro ou com motor quente, o braço para.

## Queda de energia

Sem proteção, a simulação mostra o braço caindo na mesa em menos de um segundo. A ideia
escolhida é fazer os próprios motores frearem a descida quando a energia acaba. Na simulação,
ele passa a descer devagar. Falta testar com motor de verdade.

## Contato com pessoas

São duas camadas previstas:

1. **Ver antes:** os sensores de distância percebem a aproximação, e ele sai do caminho ou para.
2. **Sentir depois:** se encostar em algo, o esforço do motor sobe, e o braço para e recua.

O desvio foi simulado com mão e braço de tamanho real, sempre com o robô parado no começo. Ele
escapou em cerca de metade das vezes com a mão devagar e quase nunca com a mão rápida. Em
poucos casos, encostou ainda andando. Por isso o desvio conta como conforto, não como proteção:
o que deve proteger é andar devagar perto de gente e parar ao encostar.

Falta simular com ele em movimento e medir a força do toque.

## Riscos em aberto

| Risco | Situação |
|---|---|
| Quebra do redutor impresso | sem teste real |
| Dedo preso nas juntas ou na garra | falta testar |
| Aquecimento dos motores no plástico | falta medir |
| Grampo soltar com a mesa em movimento | falta testar |
| Pontos cegos dos sensores | mapeados em simulação; posição dos sensores em revisão |
| Curto em fios que dobram nas juntas | em desenho |
