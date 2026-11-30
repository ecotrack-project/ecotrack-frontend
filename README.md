English | [Italiano](README.it.md)

# EcoTrack – Frontend

EcoTrack frontend: a web app for waste collectors to optimize collection routes.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white)
![Angular Material](https://img.shields.io/badge/Angular%20Material-757575?logo=angular&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google%20Maps-4285F4?logo=googlemaps&logoColor=white)
![SPA](https://img.shields.io/badge/SPA-555555)

**Authors:** Eglantin Jani ([@eglantinjani](https://github.com/eglantinjani)), Salvatore Gesualdo ([@salvatoregesualdo](https://github.com/salvatoregesualdo)), Gledjan Meta ([@GledianMeta](https://github.com/GledianMeta)), Pietro Pappalepore ([@Darkheart298](https://github.com/Darkheart298))

**Period:** November 2024 – January 2025

## Context

Web and Android app developed with my team for the **Software Architecture and Pattern Design** course. EcoTrack has a web app for waste collectors and an Android app for users.

## Features

- Waste collector login
- Map of bins with filling level
- Optimized route by waste type
- List of user reports
- Minimal interface with Angular Material

## Installation

Requirements: Node.js and the running [EcoTrack backend](https://github.com/ecotrack-project/ecotrack-backend).

```bash
git clone https://github.com/ecotrack-project/ecotrack-frontend.git
cd ecotrack-frontend
npm install
```

Fill in your Google Maps API key in `src/index.html`.

## Usage

```bash
npm start
```

The app runs on `http://localhost:4200`.

## Versions

| Branch | Content |
|---|---|
| [`main`](../../tree/main) | Final version |
| [`exam`](../../tree/exam) | Version presented at the exam |

## Structure

```
ecotrack-frontend/
└── src/app/
    ├── components/  # login, map, sidebar, dashboard
    ├── models/      # bins and reports
    ├── services/    # API, login and map
    └── utils/       # input validation
```

## License

MIT
