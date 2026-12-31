<h1 align="center">Portal</h1>

<p align="center">Um portal com efeitos visuais feitos com shaders, no Unity.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-392358?logo=unity&logoColor=03e9f4" alt="Unity">
  <img src="https://img.shields.io/badge/C%23-392358" alt="C#">
  <img src="https://img.shields.io/badge/HLSL-392358" alt="HLSL">
</p>

## Sobre o projeto

Uma cena em 3D em que uma personagem atravessa um portal. O portal, a bola de energia, o escudo e os efeitos de ecrã são feitos com shaders próprios.

| Ano | 2024 |
| :-- | :-- |
| **Motor** | Unity `2022.3.10f1` |
| **Contexto** | Projeto universitário |
| **Equipa** | Luís Pereira, Pedro Silva, Vânia Pereira |

## Efeitos

| Pasta | O que faz |
| :-- | :-- |
| [`Assets/Portal`](Assets/Portal) | Portal, com rotação, brilho nas bordas (Fresnel) e distorção |
| [`Assets/EnergyBall`](Assets/EnergyBall) | Bola de energia, com brilho, raios e rasto |
| [`Assets/Shield`](Assets/Shield) | Escudo e efeito de dissolver |
| [`Assets/PostProcessing`](Assets/PostProcessing) | Efeitos de ecrã ao atravessar o portal |

## Como executar

Precisas do [Unity Hub](https://unity.com/download) e do Unity `2022.3.10f1`, que está no [arquivo de versões](https://unity.com/releases/editor/archive).

1. Clona o repositório:

   ```sh
   git clone https://github.com/luispereira1999/portal-unitypackage.git
   ```

2. No Unity Hub, adiciona a pasta do projeto e abre-a com a versão indicada.
3. Abre a cena `Assets/Scenes/Main_Scene.unity` e carrega em **Play**.

> **Nota:** o repositório ocupa cerca de 1,3 GB. Para descarregares só a última versão, usa `git clone --depth 1`.

## Licença

Código disponível com a licença [MIT](LICENSE).
