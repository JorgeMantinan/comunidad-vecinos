> 🇬🇧 English · 🇪🇸 [Español](README.md)

# Neighbours' Community (Comunidad de Vecinos)

[![CI](https://github.com/JorgeMantinan/comunidad-vecinos/actions/workflows/ci.yml/badge.svg)](https://github.com/JorgeMantinan/comunidad-vecinos/actions/workflows/ci.yml)
[![Vitest](https://img.shields.io/badge/Vitest-5-BADA55?logo=vitest&logoColor=black)](https://vitest.dev)
[![Playwright](https://img.shields.io/badge/Playwright-E2E-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev)
[![Vercel](https://img.shields.io/badge/Vercel-Desplegada-000000?logo=vercel&logoColor=white)](https://mantivecinos.vercel.app)

Multi-community SaaS for neighbours, presidents and property managers
(`administradores de fincas`) to manage information, finances, meetings,
incidents, documentation and service providers from a single platform.

> Status: **Phase 6 — production preparation (in progress)**: backups with
> tested restoration, retention-based purging, quota metrics and an incident
> response procedure. Pending: independent security review, legal review and
> load testing.
>
> Phases 0-5 completed: infrastructure and isolation, management MVP,
> maintenance and participation, property management and monetisation
> **without AI** (ADR 006: no chatbots, no automatic summaries and no calls to
> model providers; the cost of usage does not fall on the residents).

## Links

-  Web (production): <https://mantivecinos.vercel.app>
-  Technical roadmap: [docs/roadmap.md](docs/roadmap.md)
-  Architecture: [docs/architecture.md](docs/architecture.md)
-  Vercel deployment: [docs/deploy-vercel.md](docs/deploy-vercel.md)
-  Incident response: [docs/incident-response.md](docs/incident-response.md)
-  Decisions (ADRs): [docs/decisions/](docs/decisions/)
-  Legal documentation (templates for the adviser's review):
   [docs/legal/](docs/legal/)
-  Demo data for reviewing the dashboards:
   [docs/demo-data.md](docs/demo-data.md)

## Stack

| Area        | Technology                                                   |
| ----------- | ------------------------------------------------------------ |
| Frontend    | React + TypeScript + Vite + Tailwind                           |
| API         | TypeScript + Hono                                              |
| Database    | PostgreSQL (Neon) + Drizzle ORM                                |
| Auth        | Better Auth (email/password, Google Sign-In and sessions)      |
| Email       | Resend                                                         |
| Files       | @vercel/blob                                                   |
| Forms       | React Hook Form + Zod                                          |
| Data        | TanStack Query                                                 |
| Testing     | Vitest + Playwright                                            |
| Quality     | Strict TypeScript + ESLint + Prettier                          |
| CI/CD       | GitHub Actions + Vercel                                        |

## Structure

```text
comunidad-vecinos/
├── apps/
│   ├── web/          # SPA React
│   └── api/          # API Hono + Drizzle + Better Auth
├── packages/
│   └── shared/       # Contratos Zod y tipos compartidos
├── docs/             # Roadmap, arquitectura, modelo de datos, ADRs
└── .agents/skills/   # Instrucciones de agentes de IA versionadas
```

## Development

Requirements: Node.js 22+ and pnpm (see the `packageManager` field of
`package.json`, currently 11.8.0).

```bash
pnpm install
cp apps/api/.env.example apps/api/.env     # configura AUTH_SECRET (DATABASE_URL opcional)
pnpm db:migrate                            # aplica migraciones (PGlite local si no hay DATABASE_URL)
pnpm dev                                   # api (:3001) + web (:5173)
```

Locally the frontend needs no configuration: Vite proxies `/api` to the API
(`localhost:3001`). In production, `apps/web/vercel.json` proxies `/api` to the
API project, so web and API share a domain.

Quality commands (run in CI and before every PR):

```bash
pnpm lint
pnpm typecheck
pnpm test
```

## Tests

- **Unit tests — Vitest**: ~46 test files in `apps/api` (modules,
  permissions, database, cron…) and `apps/web` (pages, components, API
  client). Run with `pnpm test`.
- **E2E — Playwright**: `apps/web/e2e/smoke.spec.ts` runs the SPA's basic
  flow. Run with `pnpm --filter @comunidad/web e2e`.

```bash
pnpm test                          # Vitest en todos los paquetes
pnpm --filter @comunidad/web e2e   # Playwright E2E
```

## Useful database scripts

Run from the root (those in `apps/api` also with
`pnpm --filter @comunidad/api <script>`):

```bash
pnpm db:generate                          # genera migraciones (Drizzle Kit)
pnpm db:migrate                           # aplica migraciones
pnpm db:seed                              # datos base de prueba
pnpm --filter @comunidad/api db:seed:demo # datos de demostración para revisar los paneles
pnpm --filter @comunidad/api db:backup    # copia de seguridad
pnpm --filter @comunidad/api db:restore   # restaura una copia
pnpm --filter @comunidad/api db:purge     # purga por retención de datos
pnpm --filter @comunidad/api load-test    # prueba de carga
```

## Contributing

1.  Read [AGENTS.md](AGENTS.md) and [docs/architecture.md](docs/architecture.md).
2.  Create a branch (`feat/…`, `fix/…`, `docs/…`) from `main`.
3.  Open a pull request: CI must pass and human review is required.
4.  `main` is protected: it cannot be merged into directly.

## Design

Corporate palette (see [docs/design-system.md](docs/design-system.md)):
`#A30B37` (primary), `#BD6B73`, `#BBB6DF` (accent), `#C6C8EE`, `#FCFCFF`
(background).

## License

License to be defined. All code is owned by its authors.
