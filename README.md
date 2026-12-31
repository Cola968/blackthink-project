# Blackthink

**A chess engine research project for modern consumer hardware.**

Blackthink is an experimental C++20 chess engine that combines efficient CPU search with a neural network evaluation trained through self-play. It is developed with a focus on playing strength, reproducible testing, and resource-efficient training.

## Engine

| Area | Approach |
| --- | --- |
| Interface | Universal Chess Interface (UCI) |
| Search | Iterative deepening, alpha-beta/PVS, quiescence search and transposition tables |
| Evaluation | Efficiently updatable neural networks (NNUE) |
| Training | Self-play, controlled training runs and independent validation |
| Performance | Optimized CPU inference and experimental neural architectures |

## Development status

Blackthink is in active research and development. The current playing net, search and training pipeline are tested through controlled engine matches. The project is working toward a **3600 Elo CCRL Blitz** rating. This is a development target, not an official rating.

## Releases

There is no public engine download yet. This repository is the public project overview; approved engine releases and benchmark summaries will be added when ready.

Source code, unreleased model weights and training datasets are maintained separately. The distribution license has not yet been finalized.

## Development approach

Playing-strength improvements are evaluated against frozen reference builds and, when possible, independent engines. Research includes AI-assisted software development and testing. An experimental result is not treated as an official rating.

For updates, follow the repository or watch the [Releases](https://github.com/Cola968/blackthink-project/releases) page.
