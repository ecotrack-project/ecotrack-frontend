[English](README.md) | Italiano

# EcoTrack – Frontend

Frontend EcoTrack, la web app per gli operatori della raccolta che ottimizza i percorsi verso i cassonetti.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white)
![Angular Material](https://img.shields.io/badge/Angular%20Material-757575?logo=angular&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google%20Maps-4285F4?logo=googlemaps&logoColor=white)
![SPA](https://img.shields.io/badge/SPA-555555)

**Autori:** Eglantin Jani ([@eglantinjani](https://github.com/eglantinjani)), Salvatore Gesualdo ([@salvatoregesualdo](https://github.com/salvatoregesualdo)), Gledjan Meta ([@GledianMeta](https://github.com/GledianMeta)), Pietro Pappalepore ([@Darkheart298](https://github.com/Darkheart298))

**Periodo:** novembre 2024 – gennaio 2025

## Contesto

Progetto sviluppato in team per il corso **Software Architecture and Pattern Design**. EcoTrack è formato da una web app per gli operatori della raccolta e da un'app Android per gli utenti.

## Funzionalità

- Login degli operatori
- Mappa dei cassonetti con livello di riempimento
- Percorso ottimizzato per tipo di rifiuto
- Elenco delle segnalazioni degli utenti
- Interfaccia minimale con Angular Material

## Installazione

Requisiti: Node.js e il [backend di EcoTrack](https://github.com/ecotrack-project/ecotrack-backend) avviato.

```bash
git clone https://github.com/ecotrack-project/ecotrack-frontend.git
cd ecotrack-frontend
npm install
```

Inserisci la tua chiave API di Google Maps in `src/index.html`.

## Uso

```bash
npm start
```

L'app parte su `http://localhost:4200`.

## Versioni

| Branch | Contenuto |
|---|---|
| [`main`](../../tree/main) | Versione finale |
| [`exam`](../../tree/exam) | Versione presentata all'esame |

## Struttura

```
ecotrack-frontend/
└── src/app/
    ├── components/  # login, mappa, barra laterale, dashboard
    ├── models/      # cassonetti e segnalazioni
    ├── services/    # API, login e mappa
    └── utils/       # controlli sui dati
```

## Licenza

MIT
