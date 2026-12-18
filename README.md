# Comunidad de Vecinos

> 🇬🇧 [English](README.en.md) · 🇪🇸 Español

[![CI](https://github.com/JorgeMantinan/comunidad-vecinos/actions/workflows/ci.yml/badge.svg)](https://github.com/JorgeMantinan/comunidad-vecinos/actions/workflows/ci.yml)
[![Vitest](https://img.shields.io/badge/Vitest-5-BADA55?logo=vitest&logoColor=black)](https://vitest.dev)
[![Playwright](https://img.shields.io/badge/Playwright-E2E-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev)
[![Vercel](https://img.shields.io/badge/Vercel-Desplegada-000000?logo=vercel&logoColor=white)](https://mantivecinos.vercel.app)

SaaS multi-comunidad para que vecinos, presidentes y administradores de
fincas gestionen información, economía, reuniones, incidencias,
documentación y profesionales desde una única plataforma.

> Estado: **Fase 6 — preparación para producción (en curso)**:
> copias de seguridad con restauración probada, purga por retención,
> métricas de cuota y procedimiento de respuesta a incidentes.
> Pendientes: revisión de seguridad independiente, revisión jurídica
> y pruebas de carga.
>
> Fases 0-5 completadas: infraestructura y aislamiento, MVP de gestión,
> mantenimiento y participación, administración de fincas y
> monetización **sin IA** (ADR 006: sin chatbots, resúmenes automáticos
> ni llamadas a proveedores de modelos; el coste de uso no recae en los
> vecinos).

## Enlaces

-  Web (producción): <https://mantivecinos.vercel.app>
-  Roadmap técnico: [docs/roadmap.md](docs/roadmap.md)
-  Arquitectura: [docs/architecture.md](docs/architecture.md)
-  Despliegue en Vercel: [docs/deploy-vercel.md](docs/deploy-vercel.md)
-  Respuesta a incidentes: [docs/incident-response.md](docs/incident-response.md)
-  Decisiones (ADRs): [docs/decisions/](docs/decisions/)
-  Documentación legal (plantillas para revisión del asesor):
   [docs/legal/](docs/legal/)
-  Datos de demostración para revisar los paneles:
   [docs/demo-data.md](docs/demo-data.md)

## Stack

| Área        | Tecnología                                                     |
| ----------- | -------------------------------------------------------------- |
| Frontend    | React + TypeScript + Vite + Tailwind                           |
| API         | TypeScript + Hono                                              |
| Base datos  | PostgreSQL (Neon) + Drizzle ORM                                |
| Auth        | Better Auth (correo/contraseña, Google Sign-In y sesiones)      |
| Email       | Resend                                                         |
| Archivos    | @vercel/blob                                                   |
| Formularios | React Hook Form + Zod                                          |
| Datos       | TanStack Query                                                 |
| Testing     | Vitest + Playwright                                            |
| Calidad     | TypeScript estricto + ESLint + Prettier                        |
| CI/CD       | GitHub Actions + Vercel                                        |

## Estructura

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

## Desarrollo

Requisitos: Node.js 22+ y pnpm (ver el campo `packageManager` de
`package.json`, ahora mismo 11.8.0).

```bash
pnpm install
cp apps/api/.env.example apps/api/.env     # configura AUTH_SECRET (DATABASE_URL opcional)
pnpm db:migrate                            # aplica migraciones (PGlite local si no hay DATABASE_URL)
pnpm dev                                   # api (:3001) + web (:5173)
```

En local no hace falta configurar el frontend: Vite reenvía `/api` a la API
(`localhost:3001`). En producción, `apps/web/vercel.json` reenvía `/api` al
proyecto de la API, así que web y API comparten dominio.

Comandos de calidad (se ejecutan en CI y antes de cada PR):

```bash
pnpm lint
pnpm typecheck
pnpm test
```

## Tests

- **Unitarios — Vitest**: ~46 ficheros de tests en `apps/api` (módulos,
  permisos, base de datos, cron…) y `apps/web` (páginas, componentes,
  cliente API). Ejecutar con `pnpm test`.
- **E2E — Playwright**: `apps/web/e2e/smoke.spec.ts` arranca el flujo
  básico de la SPA. Ejecutar con `pnpm --filter @comunidad/web e2e`.

```bash
pnpm test                          # Vitest en todos los paquetes
pnpm --filter @comunidad/web e2e   # Playwright E2E
```

## Scripts útiles de base de datos

Se ejecutan desde la raíz (los de `apps/api` también con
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

## Contribuir

1.  Lee [AGENTS.md](AGENTS.md) y [docs/architecture.md](docs/architecture.md).
2.  Crea una rama (`feat/…`, `fix/…`, `docs/…`) desde `main`.
3.  Abre un pull request: la CI debe pasar y requiere revisión humana.
4.  `main` está protegida: no se fusiona directamente.

## Diseño

Paleta corporativa (ver [docs/design-system.md](docs/design-system.md)):
`#A30B37` (primario), `#BD6B73`, `#BBB6DF` (acento), `#C6C8EE`, `#FCFCFF` (fondo).

## Licencia

Licencia por definir. Todo el código es propiedad de sus autores.
