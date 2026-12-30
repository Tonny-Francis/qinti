![Qinti, braço robótico de mesa](imagens/banner.jpg)

<h1 align="center">Qinti</h1>

<p align="center"><b>Um braço robótico de mesa que ilumina, conversa e ajuda.</b></p>

<p align="center">
  <img alt="Estado: conceito" src="https://img.shields.io/badge/estado-conceito-f0bd5c">
  <img alt="Eixos: 7" src="https://img.shields.io/badge/eixos-7-3fb8a9">
  <img alt="Licença: todos os direitos reservados" src="https://img.shields.io/badge/licen%C3%A7a-todos%20os%20direitos%20reservados-555">
</p>

<p align="center"><b>Português</b> · <a href="README.en.md">English</a></p>

> [!IMPORTANT]
> **O Qinti ainda não foi construído.** As imagens são renders do modelo 3D, e os números
> vêm de cálculo e simulação. Nada aqui foi medido em peça real.

## O que é

Qinti quer dizer colibri em quéchua. É um braço de mesa com duas pontas que se trocam:
um **abajur com rosto** e uma **garra**. Ele é um assistente por voz com
corpo próprio: escuta, responde e se mexe.

| Abajur | Garra |
|---|---|
| ![Qinti iluminando a mesa](imagens/luz-de-mesa.jpg) | ![Qinti com a garra na ponta](imagens/garra.jpg) |
| Ilumina a mesa e mostra o rosto numa tela dentro da cúpula. | Dois dedos para pegar objetos leves. |

- **Corpo liso.** Motores e parafusos ficam escondidos; só os cabos aparecem, nas juntas.
- **Sem furar a mesa.** A base prende com um grampo.
- **Desvia da mão.** Se alguém se aproxima devagar, ele tenta sair do caminho e depois volta.
  Hoje isso funciona só em simulação, e não em todos os casos.
- **Troca a própria ponta.** Guarda o abajur num suporte e pega a garra, sem ajuda. Também só
  em simulação.
- **Baixo orçamento.** Motores comuns e peças impressas em 3D no lugar de atuadores prontos.

![Os 7 eixos do Qinti](imagens/eixos-pt.jpg)

## Como as partes conversam

```mermaid
flowchart LR
    P["Pessoa"] <-->|voz| V["Qinti<br/>escuta e responde"]
    V -->|pede| C["Controle do braço<br/>aceita ou recusa"]
    C --> M["Movimento"]
    C --> R["Rosto e luz"]
    C --> G["Garra"]
    S["Sensores"] --> C
```

Quem conversa é o próprio Qinti. Quando ele quer se mexer, o controle do braço aceita ou recusa
o movimento. A parte que conversa nunca comanda um motor diretamente.

## Detalhes

| Rosto | Tela da base |
|---|---|
| ![Rosto na tela, com anel de luz](imagens/rosto.jpg) | ![Tela da base com o nome](imagens/tela-da-base.jpg) |

![Quatro cores do anel de luz](imagens/cores-da-luz.jpg)

O Qinti tem um pé na Argentina e outro no Peru, e mostra isso sem dizer nada: o coração na
tela da base e o anel de luz juntam as cores dos dois países.

![Qinti com o coração e a luz nas cores da Argentina e do Peru](imagens/argentina-peru.jpg)

As tampas das juntas misturam símbolos do Peru e da Argentina: um colibri no ombro, o sol
de Cusco no cotovelo e o amanhecer nos Andes no punho.

![Relevos do ombro, do cotovelo e do punho](imagens/relevos.jpg)

Por dentro, cada parte do corpo tem a sua [placa](docs/placas.md), com o mesmo colibri gravado.

![Placas da base, das juntas, do punho e das pontas](imagens/placas.jpg)

## Leia mais

| Documento | Conteúdo |
|---|---|
| [Ideias](docs/ideias.md) | O que guia o desenho, e por quê |
| [Dificuldades](docs/dificuldades.md) | Os problemas encontrados e como estão sendo tratados |
| [Movimento](docs/movimento.md) | Desvio, ensaio e posições a evitar |
| [Placas](docs/placas.md) | A eletrônica de cada parte do corpo |
| [Segurança](docs/seguranca.md) | Queda de energia, contato e riscos em aberto |
| [Roteiro](docs/roteiro.md) | Etapas do projeto e situação de cada uma |

## O que não está aqui

Este repositório conta a história do projeto: ideias, dificuldades e imagens. Modelos para
imprimir, medidas, lista de peças, esquema elétrico e código-fonte **não são públicos**.

## Licença

**Todos os direitos reservados.** O material é público só para leitura. Não é permitido
fabricar, usar, vender, copiar ou modificar o Qinti sem autorização por escrito, nem para uso
pessoal. Os termos completos estão em [LICENSE](LICENSE).

Tem uma dúvida ou sugestão? Veja [como participar](CONTRIBUTING.md).

---

<p align="center">© 2026 <a href="https://github.com/Tonny-Francis">Tonny Francis</a></p>
