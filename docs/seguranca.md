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
- Uma pessoa com experiência em robótica deve revisar o projeto antes do uso diário.

## Queda de energia

Sem proteção, a simulação mostra o braço caindo na mesa em menos de um segundo. A ideia
escolhida é fazer os próprios motores frearem a descida quando a energia acaba. Na simulação,
ele passa a descer devagar. Falta testar com motor de verdade.

## Contato com pessoas

São duas camadas previstas:

1. **Ver antes:** os sensores de distância percebem a aproximação e o cotovelo sai do caminho.
2. **Sentir depois:** se encostar em algo, o esforço do motor sobe, e o braço para e recua.

Até agora o desvio só foi simulado com um objeto simples. Falta testar com mão e braço, medir
a força do toque e achar os pontos cegos.

## Riscos em aberto

| Risco | Situação |
|---|---|
| Quebra do redutor impresso | sem teste real |
| Dedo preso nas juntas ou na garra | falta revisão |
| Aquecimento dos motores no plástico | falta medir |
| Grampo soltar com a mesa em movimento | falta testar |
| Pontos cegos dos sensores | falta mapear |
