# Task Queue Platform — NestJS Zero to Hero

A personal learning project to go from Express.js to production-grade NestJS, built entirely on a free local stack. Each part of the [roadmap](./ROADMAP.md) adds one capability to the same capstone application until the full system runs on local Kubernetes with CI/CD.

## Goals

- Migrate mental model from Express.js to NestJS (DI, modules, decorators, lifecycle).
- Build one cohesive product end-to-end instead of disconnected demos.
- Stay 100% local — no paid cloud, no managed services.
- Practice real-world ops: containers, Kubernetes, CI/CD, observability.

## Tech Stack

| Layer | Tool |
|---|---|
| Runtime / package manager | [Bun](https://bun.sh) 1.1+ |
| Backend framework | [NestJS](https://nestjs.com) (TypeScript) |
| Database | PostgreSQL 16 |
| ORM | Prisma |
| Cache / sessions / rate limit | Redis |
| Background jobs | BullMQ |
| Frontend | Next.js 15 (App Router) + Tailwind + shadcn/ui |
| Local mail capture | MailHog |
| Containers | Docker + Docker Compose |
| Local Kubernetes | Minikube + Helm |
| CI/CD | GitHub Actions (+ `act` for local runs) |

## Capstone: Task Queue Platform

A small task-management product used as a vehicle for learning. Features grow part by part:

- Auth (JWT + refresh + RBAC).
- CRUD tasks with validation and error handling.
- Cached reads, rate-limited writes.
- Email notifications dispatched through a BullMQ queue.
- Real-time updates over WebSockets (bonus part).
- Next.js frontend that consumes the API.
- Containerized and deployed on a local Minikube cluster.

## Repository Layout (target)

```
nestjs-curl/
├── api/                  # NestJS application
├── web/                  # Next.js application
├── prisma/               # Prisma schema, migrations, seed
├── docker/               # Dockerfiles per service
├── k8s/                  # Kubernetes manifests / Helm values
├── .github/workflows/    # CI/CD pipelines
├── docker-compose.yml    # Local dev stack
├── ROADMAP.md            # Day-by-day learning plan
└── README.md
```

The structure is created incrementally — early parts only need `api/`.

## Prerequisites

Install once:

- Bun 1.1+ — `curl -fsSL https://bun.sh/install | bash`
- Docker Desktop (or OrbStack / Colima) — daemon must be running before any compose command.
- Minikube + kubectl + Helm — only needed from Part 10 onward.
- Git configured with a personal identity (see "Personal vs Work Git" below).

Verify:

```bash
bun --version
docker ps
minikube version
```

## Getting Started

```bash
# Clone
git clone git@github.com:<your-username>/nestjs-curl.git
cd nestjs-curl

# Install deps (after Part 1 scaffolds the api project)
bun install

# Start local infra (postgres, redis, mailhog) — added in Part 2/5/6
docker compose up -d

# Run migrations and seed
bunx prisma migrate dev
bunx prisma db seed

# Start the API in watch mode
bun run start:dev

# Start the web app (after Part 8)
cd web && bun run dev
```

Default local URLs:

- API: http://localhost:3000
- Web: http://localhost:3001
- MailHog UI: http://localhost:8025
- BullBoard UI: http://localhost:3000/queues

## Roadmap & Daily Checklist

The full plan with checkboxes per day lives in [ROADMAP.md](./ROADMAP.md). Each part ends with a clear "Daily Goal" so you know when to stop and commit.

| Phase | Parts | Days |
|---|---|---|
| Backend core | 0–4 | 1–14 |
| In-app infra (cache, jobs, tests) | 5–7 | 15–22 |
| Full-stack | 8–9 | 23–28 |
| DevOps (Minikube, CI/CD) | 10–11 | 29–35 |
| Bonus / Hero level | 12 | optional |

Approximate effort: ~5 weeks at 2–3 hours per day.

## Useful Commands

```bash
# NestJS scaffolding (do not install the CLI globally with npm)
bunx nest g resource tasks
bunx nest g module auth
bunx nest g service tasks --no-spec

# Prisma
bunx prisma migrate dev --name <change>
bunx prisma studio

# Tests
bun run test
bun run test:e2e
bun run test:cov

# Docker
docker compose up -d
docker compose logs -f api
docker compose down -v

# Minikube
minikube start --cpus=4 --memory=6g --driver=docker
minikube addons enable ingress
kubectl apply -f k8s/
minikube dashboard
```

## Personal Git

This repository is a personal learning project. To keep it separate from the other git account:

```bash
# Per-repo identity (simplest)
git config --local user.name "<your name>"
git config --local user.email "<personal email>"
```

For multiple personal projects, prefer directory-based `includeIf` rules in `~/.gitconfig` and a dedicated SSH key for GitHub (see `ROADMAP.md` for the full setup).

## Notes on Bun + NestJS

- NestJS officially targets Node.js. Bun runs the framework, but a few edge cases exist:
  - Native modules (`bcrypt`, etc.) may need rebuild — prefer `Bun.password` when possible.
  - Always invoke the NestJS CLI through `bunx @nestjs/cli` instead of installing globally with npm.
  - Prisma works on Bun 1.1+; run generators via `bunx prisma ...`.
- Production Docker images use `oven/bun:1-alpine` for a smaller footprint than `node:20-alpine`.

## License

Personal learning project — no license. Use at your own risk.
