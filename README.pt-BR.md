# 🤝 ARA 5296 · Organizador · Economia Compartilhada

[![CI](https://github.com/allyxzs/ara5296/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5296/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5296/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5296/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5296/)

## Sobre
Agent local-first e trilíngue para **Economia Compartilhada** no papel de **Organizador**. Organize convidados, confirmações, mesas e responsabilidades.

- 🤝 Mapa de economia compartilhada
- 🤝 Diário de economia compartilhada
- 🤝 Perguntas sobre economia compartilhada
- 🤝 Próximos passos em economia compartilhada

## Print
![ARA 5296 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5296 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Ferramenta educativa: orientações gerais, sem substituir normas e serviços oficiais.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5296.cr` with specs in `spec/ara5296_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
