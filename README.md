# Tarık Çetintürk

I'm a mid-level .NET backend and mobile app developer in Edremit, Balıkesir, Turkey, and the founder of [Takosware](https://takosware.com/en/). From 2024 to 2026 I worked on the backend of Kamyoon, a transport management platform. I also build my own products, including Makasio and Roomora.

## Selected work

### [Makasio](https://makasio.com)

A booking app for barbers and hair salons, with a calendar, customer list and daily cash tracking. I built the multi-tenant .NET API on SQL Server and Redis, the Next.js web panel, and the Expo mobile app.

### Roomora

Splits expenses for households and travel groups. I work on the .NET API and ledger behind balances and settlements, the receipt OCR service, and the Expo app that brings them together.

```mermaid
flowchart LR
    App["Mobile app · Expo"] -->|"JWT"| Api["ASP.NET Core API"]
    Api --> Ledger["Expenses, shares, balances"]
    Ledger --> Sql[("SQL Server")]
    Api -->|"receipt photo"| Ocr["OCR service · FastAPI"]
    Ocr -->|"line items"| Api
```

[Backend](https://github.com/taopato/RoomoraBackend) · [Receipt OCR](https://github.com/taopato/RoomoraOCR) · [Mobile app](https://github.com/taopato/RoomoraMobile)

### [DryClip](https://github.com/taopato/DryClip)

A clothes peg that measures whether laundry is dry from the fabric itself. A three-person school project: an ESP32-C3 board, a .NET 8 API that decides the drying state, and a React Native app. The repository includes the wiring, the measurements and what went wrong along the way.

```mermaid
flowchart LR
    Fabric["Fabric · two electrodes"] --> Board["ESP32-C3"]
    Board -->|"HTTPS"| Api["ASP.NET Core API"]
    Api --> Rule["Drying state"]
    Rule --> App["React Native app"]
```

### Games

- [Dragon Kebab](https://github.com/taopato/dragon-kebab): hunt dragons, run a kebab shop and defend the village. Unity, C#.
- [Repair Town](https://github.com/taopato/repair-town-tycoon): grow a small repair shop into a chain across the city. Unity, C#. [Game page](https://takosware.com/repairtown/)

### Other work

- **BuiltWhys** is my Python workflow for producing short explainer videos, from research notes to animation rendering and review. [YouTube channel](https://www.youtube.com/channel/UC_owbRSmCX1dtpXXN5VX3MQ)
- [Gezzenti](https://gezzenti.com/) is a social travel platform. I worked on its .NET backend.

## What I work with

| Area | Tools |
| --- | --- |
| Backend and data | C#, ASP.NET Core, Entity Framework Core, SQL Server, Redis |
| Mobile and web | React Native, Expo, React, Next.js |
| Games | Unity, C# |
| Automation and deployment | Python, FastAPI, Docker, GitHub Actions |

[Portfolio in English](https://takosware.com/en/) · [Türkçe portfolyo](https://takosware.com/) · [destek@takosware.com](mailto:destek@takosware.com)
