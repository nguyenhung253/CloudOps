<p align="center">
  <img src="apps/web/public/logo.png" alt="CloudOps Logo" width="120" />
</p>

<h1 align="center">CloudOps Platform</h1>

<p align="center">
  <img src="[https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=fff](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=fff)" alt="TypeScript" />
  <img src="[https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=fff](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=fff)" alt="NestJS" />
  <img src="[https://img.shields.io/badge/Prisma-7.8-2D3748?logo=prisma&logoColor=fff](https://img.shields.io/badge/Prisma-7.8-2D3748?logo=prisma&logoColor=fff)" alt="Prisma" />
  <img src="[https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=fff](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=fff)" alt="PostgreSQL" />
  <img src="[https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=fff](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=fff)" alt="Redis" />
  <img src="[https://img.shields.io/badge/license-MIT-green](https://img.shields.io/badge/license-MIT-green)" alt="License" />
</p>

<p align="center">
  <b>Cloud Infrastructure Monitoring & Operations Platform</b><br/>
  AWS Integration · Resource Discovery · Metrics Collection · Alerting · Incident Management
</p>

---

## Features

- **Cloud Integration** — Connect AWS accounts via IAM Role with automated connectivity checks
- **Resource Discovery** — Auto-discover EC2, ALB, and EBS resources and track configuration changes
- **Metrics & Monitoring** — Collect CloudWatch metrics (CPU, Memory, Disk, Network) with time-series visualization
- **Alerting** — Threshold-based alert rules supporting cooldowns, deduplication, and recovery thresholds
- **Incident Management** — SEV1–SEV4 incident tracking with timelines, evidence, root cause analysis, and auto-creation from alerts
- **Multi-Channel Notifications** — In-app, Email, Slack, and Webhook delivery configurable by source and channel
- **Jobs & Scheduling** — Background jobs powered by BullMQ with cron-based scheduling for resource sync and metric collection
- **Audit Logs** — Comprehensive tracking of all user actions
- **Grafana Dashboard** — Pre-built dashboards backed by Prometheus metrics
- **Dark Theme** — Sleek dark UI featuring a glassmorphism header and macOS-style sidebar

## System Architecture

```mermaid
graph TB
    subgraph Browser["🖥 Browser"]
        UI["CloudOps Dashboard<br/>UmiJS + React 18 + Ant Design 5<br/>Port 8000"]
    end

    subgraph API["API Server · NestJS :3000"]
        direction LR
        Auth["Auth"]
        Users["Users"]
        Cloud["Cloud Accounts"]
        Res["Resources"]
        Job["Jobs"]
        Alert["Alerts"]
        Inc["Incidents"]
        Notif["Notifications"]
        Dash["Dashboard"]
    end

    subgraph Worker["Background Worker · NestJS"]
        direction LR
        Sync["Resource Sync"]
        Health["Health Check"]
        Metrics["Metric Collection"]
        Dispatch["Notification Dispatch"]
        AutoInc["Auto Incident"]
    end

    subgraph Data["Data Layer"]
        PG[("PostgreSQL 15<br/>Prisma ORM")]
        Redis[("Redis 7<br/>BullMQ Queues")]
    end

    subgraph AWS["AWS Cloud"]
        EC2["EC2"]
        CW["CloudWatch"]
        ELB["ELBv2"]
        STS["STS"]
    end

    UI -->|"REST · JWT"| API
    API --> PG
    API -->|"Enqueue"| Redis
    Redis -->|"Consume"| Worker
    Worker --> PG
    Worker -->|"AWS SDK v3"| AWS

    style Browser fill:#1a1a2e,stroke:#e26f54,color:#fff
    style API fill:#16213e,stroke:#e26f54,color:#fff
    style Worker fill:#16213e,stroke:#e26f54,color:#fff
    style Data fill:#0f3460,stroke:#e26f54,color:#fff
    style AWS fill:#533483,stroke:#e26f54,color:#fff
```

## Monorepo Structure

```text
cloudops/
├── apps/
│   ├── api/              # NestJS REST API — 17 modules, modular monolith
│   ├── web/              # UmiJS + Ant Design — 18 page sections, dark theme
│   └── worker/           # NestJS + BullMQ — 3 job handlers, 5 background services
├── libs/
│   ├── database/         # PrismaService — connection pooling via pg
│   ├── queue/            # QueueService — BullMQ + Redis abstraction
│   ├── cloud-provider/   # AWS adapters — EC2, CloudWatch, ELBv2, STS
│   ├── observability/    # Structured logging — Pino
│   └── common/           # Email, error handling, filters, interceptors
├── packages/
│   └── shared-contracts/ # Shared TypeScript interfaces (UserDto, ApiResponse)
├── prisma/               # Schema (26 models, 17 enums) + migrations
├── grafana/              # Pre-built Grafana dashboard JSON
├── docs/                 # Detailed documentation
└── scripts/              # Demo seed script
```

## Quick Start

### Prerequisites

- **Node.js** ≥ 18 & **pnpm** ≥ 8
- **Docker** (PostgreSQL 15 + Redis 7)

### Installation

```bash
git clone <repo-url> cloudops && cd cloudops

# Install dependencies
pnpm install

# Start PostgreSQL & Redis
docker-compose up -d

# Create .env file
cp .env.example .env

# Push database schema
pnpm db:push

# Start all dev servers
pnpm dev
```

| Server            | Port   | URL                            |
| ----------------- | ------ | ------------------------------ |
| **API**           | `3000` | http://localhost:3000          |
| **Swagger**       | `3000` | http://localhost:3000/api/docs |
| **Web Dashboard** | `8000` | http://localhost:8000          |

## Scripts

| Script                                    | Description                            |
| ----------------------------------------- | -------------------------------------- |
| `pnpm dev`                                | Run API + Web + Worker concurrently    |
| `pnpm dev:api` / `dev:web` / `dev:worker` | Run individual apps separately         |
| `pnpm build`                              | Build all packages                     |
| `pnpm test`                               | Run tests (Jest + Supertest)           |
| `pnpm lint`                               | Run ESLint + Prettier                  |
| `pnpm db:generate`                        | Generate Prisma client                 |
| `pnpm db:push`                            | Push schema to database                |
| `pnpm seed:demo`                          | Seed sample data                       |

## Tech Stack

| Layer          | Technology                                            |
| -------------- | ----------------------------------------------------- |
| **Runtime**    | Node.js + TypeScript 5.7                              |
| **Backend**    | NestJS 11 (modular monolith)                          |
| **Frontend**   | UmiJS 4 + React 18 + Ant Design 5 + Ant Design Charts |
| **Database**   | PostgreSQL 15 + Prisma ORM 7.8                        |
| **Queue**      | BullMQ 5 + Redis 7                                    |
| **Cloud SDK**  | AWS SDK v3 (EC2, CloudWatch, ELBv2, STS)              |
| **Auth**       | JWT + Passport.js + Argon2                            |
| **Logging**    | Pino (nestjs-pino)                                    |
| **Metrics**    | prom-client (Prometheus endpoint)                     |
| **API Docs**   | Swagger / OpenAPI                                     |
| **Validation** | class-validator + class-transformer + Joi             |
| **Email**      | Nodemailer (SMTP)                                     |
| **Testing**    | Jest + Supertest                                      |

## Documentation

| Document                                                       | Contents                                                    |
| -------------------------------------------------------------- | ----------------------------------------------------------- |
| [System Architecture](./docs/architecture/overview.md)         | Architecture overview, data flow, and directory structure   |
| [Getting Started](./docs/getting-started.md)                   | Detailed setup, Docker configuration, and troubleshooting   |
| [API Endpoints](./docs/api/overview.md)                        | Complete REST API reference with auth & roles               |
| [Database Schema](./docs/database-schema.md)                   | 26 tables + 17 enums, column definitions, and relationships |
| [Architecture Diagrams](./docs/diagrams/architecture.mermaid.md) | Mermaid diagrams: overview, workflows, and ERD              |

---

<p align="center">
  <sub>Built with ❤️ by <a href="mailto:friday13th.25@gmail.com">nguyenhung253</a></sub>
</p>
