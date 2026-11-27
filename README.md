<div align="center">

# FootieHub

**Match tracking and player analytics for pickup and recreational soccer.**

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=flat&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.4-FF6384?style=flat&logo=chart.js&logoColor=white)](https://www.chartjs.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)

![FootieHub Homepage](_assets/Home.PNG)

</div>

## Overview

In casual pickup games, captains pick new teams every session, making it hard to track individual impact beyond basic win/loss records. **FootieHub** is a full-stack web application built to track stats across rotating, mixed rosters and surface which players perform best together.

Because pickup games aren't recorded with full event-by-event match logs, the app is designed around minimal match input: you log **team lineups, goals, and assists**, and FootieHub automatically derives final scores, goal differentials, clean sheets, and cross-team teammate synergy.

---

## Key Features

- **Match & Roster Management:** Create, view, and update match records with custom team assignments, goal scorers, and assisters, plus browse historical match logs filtered by year.
- **Player Profiles & Leaderboards:** Track goals, assists, G/A per game, win percentage, and clean sheets across "All-Time" or seasonal views with Chart.js breakdowns.
- **Teammate Synergy Analysis:** Identify top assister-scorer pairs, assist distributions, and scatter-plot correlations showing how players perform when paired on the same side.
- **Side-by-Side Player Comparison:** Compare up to 3 players simultaneously with automatic best-stat highlighting and historical market value trend lines.

---

## Screenshots

| Players Directory | Individual Player Profile |
| :---: | :---: |
| ![Players Table](_assets/Players.PNG) | ![Individual Player Profile](_assets/Individual%20Player.png) |

| Player Comparison | Teammate Synergy |
| :---: | :---: |
| ![Player Comparison Tool](_assets/Compare.PNG) | ![Teammate Performance Page](_assets/Teammate%20Dynamics.PNG) |

---

## Technical Highlights

- **Relational Schema for Rotating Lineups:** Modeled many-to-many player-match relationships in MySQL so individual stats, clean sheets, and scorer-assister connections stay accurate even when players switch teams every game.
- **Data Access Layer & Server Actions:** Built with Next.js 15 App Router and React 19, decoupling SQL queries into modular `src/db` files backed by a `mysql2` connection pool and transactional match inserts.
- **SQL Aggregations & Custom Valuation Formula:** Wrote multi-table SQL `JOIN` aggregations for seasonal filtering and implemented a weighted "Market Value" metric to track player form over time:

```text
Value Change =
  (Goals × $1,000,000)
+ (Assists × $500,000)
+ (Win × $4,000,000)
- (Loss × $4,000,000)
+ (Draw × $750,000)
+ (Goal Difference × $500,000)
+ (Clean Sheet × $2,500,000)
```

---

## Project Structure

```text
FootieHub/
├── README.md
├── Dockerfile
├── compose.yml
│
├── src/app/
│   ├── addMatch/            # Add match to db
│   ├── addPlayer/           # Add player to db
│   ├── compare/             # Compare player stats
│   ├── teammate/            # Synergy & contribution analysis
│   ├── matches/             # View all matches or by year
│   │   └── [id]/            # View individual match details
│   ├── players/             # View all players and stats
│   │   └── [id]/            # View individual player details
│   └── components/          # Reusable UI cards and charts
│
├── src/lib/
│   ├── actions/             # Server Actions for adding/updating matches and players
│   └── data/                # Server-side data fetching & processing
│
├── src/db/
│   ├── matches.js           # Transactional match logging
│   ├── mysql.js             # Core database connection pool with Promises
│   ├── players.js           # Transactional player logging
│   ├── stats.js             # Aggregations for Win% and G/A
│   ├── teammates.js         # Relational mapping for assister-scorer pairs
│   └── transferValues.js    # Historical market value trend queries
│
├── public/                  # Static assets (match event icons)
└── _assets/                 # Documentation screenshots
```

---

## Getting Started

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) running locally
- Ports `3000` and `3306` available

### Setup and Launch

```bash
# 1. Clone the repository
git clone https://github.com/Chazz236/FootieHub.git
cd FootieHub

# 2. Copy the environment example file (use `copy` instead of `cp` on Windows CMD)
cp .env.example .env

# 3. Start all services
docker compose up --build
```

### Services

| Service | URL | Description |
| :--- | :--- | :--- |
| **Frontend** | http://localhost:3000 | Next.js web application |
| **Database** | `localhost:3306` | MySQL 8.0 database |
