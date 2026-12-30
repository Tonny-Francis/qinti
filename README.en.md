![Qinti, a desktop robot arm](imagens/banner-en.jpg)

<h1 align="center">Qinti</h1>

<p align="center"><b>A desktop robot arm that lights, talks and helps.</b></p>

<p align="center">
  <img alt="Status: concept" src="https://img.shields.io/badge/status-concept-f0bd5c">
  <img alt="Axes: 7" src="https://img.shields.io/badge/axes-7-3fb8a9">
  <img alt="Licence: all rights reserved" src="https://img.shields.io/badge/licence-all%20rights%20reserved-555">
</p>

<p align="center"><a href="README.md">Português</a> · <b>English</b></p>

> [!IMPORTANT]
> **Qinti has not been built yet.** The images are renders of the 3D model, and the numbers
> come from calculation and simulation. Nothing here has been measured on a real part.

## What it is

Qinti means hummingbird in Quechua. It is a desktop arm with two swappable tips: a **lamp
with a face** and a **gripper**. It is a voice assistant with a
body of its own: it listens, answers and moves.

| Lamp | Gripper |
|---|---|
| ![Qinti lighting the desk](imagens/luz-de-mesa.jpg) | ![Qinti with the gripper](imagens/garra.jpg) |
| Lights the desk and shows its face on a screen inside the shade. | Two fingers to pick up light objects. |

- **Clean body.** Motors and screws are hidden; only the cables show, at the joints.
- **No drilling.** The base clamps to the desk.
- **Dodges your hand.** When someone reaches in slowly, it tries to move out of the way and comes
  back afterwards. Today this works in simulation only, and not in every case.
- **Swaps its own tip.** It parks the lamp on a stand and picks up the gripper, unaided. Also in
  simulation only.
- **Low budget.** Common motors and 3D-printed parts instead of ready-made actuators.

![Qinti's 7 axes](imagens/eixos-en.jpg)

## How the parts talk

```mermaid
flowchart LR
    P["Person"] <-->|voice| V["Qinti<br/>listens and answers"]
    V -->|asks| C["Arm control<br/>accepts or refuses"]
    C --> M["Motion"]
    C --> R["Face and light"]
    C --> G["Gripper"]
    S["Sensors"] --> C
```

Qinti itself does the talking. When it wants to move, the arm control accepts or refuses the
movement. The part that talks never drives a motor directly.

## Details

| Face | Base screen |
|---|---|
| ![Face on the screen, with the light ring](imagens/rosto.jpg) | ![Base screen showing the name](imagens/tela-da-base.jpg) |

![Four colours of the light ring](imagens/cores-da-luz.jpg)

Qinti has one foot in Argentina and the other in Peru, and shows it without a word: the heart
on the base screen and the light ring bring together the colours of both countries.

![Qinti with the heart and light in the colours of Argentina and Peru](imagens/argentina-peru.jpg)

The joint caps mix symbols from Peru and Argentina: a hummingbird on the shoulder, the sun of
Cusco on the elbow and sunrise over the Andes on the wrist.

![Reliefs on the shoulder, elbow and wrist](imagens/relevos.jpg)

Inside, each part of the body has its own [board](docs/placas.md), engraved with the same
hummingbird. None has been made yet.

![Boards for the base, joints, wrist and tips](imagens/placas-en.jpg)

## Read more

The detailed documents are in Portuguese: [ideas](docs/ideias.md),
[difficulties](docs/dificuldades.md), [motion](docs/movimento.md),
[boards](docs/placas.md),
[safety](docs/seguranca.md) and [roadmap](docs/roteiro.md).

## What is not here

This repository tells the story of the project: ideas, difficulties and images. Printable
models, dimensions, parts list, schematics and source code **are not public**.

## Licence

**All rights reserved.** The material is public for reading only. Building, using, selling,
copying or modifying Qinti is not allowed without written permission, not even for personal
use. Full terms in [LICENSE](LICENSE).

---

<p align="center">© 2026 <a href="https://github.com/Tonny-Francis">Tonny Francis</a></p>
