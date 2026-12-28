# 🔦 ARA 5896 · Organizador · Noches de Observación

[![CI](https://github.com/allyxzs/ara5896/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5896/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5896/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5896/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5896/)

## Acerca de
Agente local-first y trilingüe de cielo nocturno para **Noches de Observación** en el rol de **Organizador**. **Función:** Lista de equipos y linterna roja. Organiza registros, equipos, listas y responsabilidades.

- 🔦 Lista de equipos y linterna roja
- 🔦 Noches de Observación: mantén registros ordenados por grupo y fecha
- 🔦 Prepara linterna roja, ropa abrigada y tu lista
- 🔦 Registra lo que viste y revisa la sesión después

## Captura
![ARA 5896 screenshot](docs/screenshot.png)

## Demostración
![ARA 5896 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad, seguridad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Seguridad del cielo: nunca mires directo al Sol; observación solar solo con filtro solar certificado. Herramienta educativa, sin sustituir pronósticos oficiales ni orientación de observatorios.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5896.cr` with specs in `spec/ara5896_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
