# microgpt anime

> Visualiseur pédagogique GPT — apprendre les transformers en les voyant fonctionner.

Application web interactive pour visualiser et comprendre le fonctionnement des modèles GPT pas à pas. Chaque couche du réseau (embedding, attention, feedforward, softmax) est décomposée visuellement.

## Features

- **Heatmap attention** — visualisation des poids d'attention entre tokens
- **Neuron cells** — activations couche par couche
- **Loss chart** — courbe de perte pendant l'entraînement
- **Probability bars** — distribution des prédictions next-token
- **Terme interactif** — exploration du vocabulaire et des embeddings

## Origine

Ce projet combine :

- **[microgpt-rs](https://github.com/mon-atelier-ia/microgpt-rs)** — moteur ML en Rust pur (port fidèle de [Karpathy's microgpt.py](https://gist.github.com/karpathy/8627fe009c40f57531cb18360106ce95))
- **[microgpt-visualizer-fr](https://github.com/mon-atelier-ia/microgpt-visualizer-fr)** — UI pédagogique en français (fork de [enescang/microgpt-visualizer](https://github.com/enescang/microgpt-visualizer))

Ce n'est ni un fork ni une localisation — c'est un projet original qui assemble le meilleur des deux.

## Part of the mon-atelier-ia ecosystem

| Project                                                                            | Role                                 |
| ---------------------------------------------------------------------------------- | ------------------------------------ |
| [microgpt-rs](https://github.com/mon-atelier-ia/microgpt-rs)                       | Core Rust engine (zero deps)         |
| [microgpt-lab](https://github.com/mon-atelier-ia/microgpt-lab)                     | Parameter experimentation            |
| [microgpt-xray](https://github.com/mon-atelier-ia/microgpt-xray)                   | Scrollytelling visualizer            |
| [microgpt-visualizer-fr](https://github.com/mon-atelier-ia/microgpt-visualizer-fr) | Pedagogical visualizer               |
| [microgpt-ts-fr](https://github.com/mon-atelier-ia/microgpt-ts-fr)                 | TypeScript playground                |
| **microgpt-anime**                                                                 | **Animated step-by-step visualizer** |

## Tech stack

| Layer     | Technology                              |
| --------- | --------------------------------------- |
| Frontend  | React 19, TypeScript (strict), Vite 7   |
| ML engine | Rust/WASM via microgpt-rs (in progress) |
| Quality   | ESLint, Prettier, Husky + lint-staged   |
| Tests     | Vitest                                  |

## Quick start

```bash
git clone https://github.com/mon-atelier-ia/microgpt-anime.git
cd microgpt-anime
pnpm install
pnpm dev
```

## Scripts

```bash
pnpm dev          # Dev server (localhost:5173)
pnpm build        # Production build
pnpm lint         # ESLint
pnpm lint:fix     # Auto-fix
pnpm test         # Vitest
pnpm check        # Full validation: lint + build + tests
```

## Status

In development — transition from JavaScript engine to Rust/WASM in progress.

## License

MIT

---

<p align="center">
  Par <a href="https://github.com/mon-atelier-ia">mon-atelier-ia</a>
</p>
