# Estructura del Proyecto (APF1 §9.1.3)

ReservaYa está dividido en dos repositorios independientes (RNF07: API y frontend como
capas independientes, comunicadas solo por HTTP), que comparten el mismo tablero de
trabajo — [Project #10](https://github.com/users/Ryusse/projects/10):

| Repositorio | Rol | Stack |
|---|---|---|
| [`reservaya`](https://github.com/Ryusse/reservaya) | Backend — API REST | Ruby on Rails 8.1 (API-only), PostgreSQL, JWT |
| [`reservaya-frontend`](https://github.com/Ryusse/reservaya-frontend) | Frontend — SPA/SSR | TanStack Start (Router + Query + Form + Store), Chakra UI v3 |

`reservaya-frontend` reemplaza al código que antes vivía en `reservaya/app/javascript/`
(un monorepo Rails + React inicial); ese código viejo se conserva congelado en la rama
`old` de `reservaya` solo como referencia histórica.

---

## 9.1.3.1 Proyecto (Rama)

### Modelo de ramas

Ambos repos siguen el mismo modelo de ramas de larga vida, con una diferencia de
proceso explicada más abajo:

| Rama | Rol |
|---|---|
| `main` | Código en producción (desplegado en Railway) |
| `dev` | Integración de features en curso |
| `feature/<ID>-<slug>` | Una por issue del tablero, creada con `gh issue develop <N> --base <dev\|main> --name feature/<ID>-<slug>` |
| `bugfix/<slug>` | Corrección puntual encontrada durante QA |

Flujo estándar por tarea: **branch desde el issue → commits (Conventional Commits) →
Pull Request con checklist de Definition of Done (APF1 §5.1) y labels `type:*` /
`area:*` / `sprint:*` → revisión → squash merge → cerrar el issue y mover la tarjeta a
Done en el Project**.

### Diferencia de proceso entre repos

- **`reservaya-frontend`**: flujo estándar de arriba, features nuevas parten de `dev`.
  `main` y `dev` tienen **branch protection** real (verificado vía API de GitHub):
  requieren Pull Request con el check de CI (`Frontend (types · lint)`) en verde,
  no admiten *force-push* ni borrado directo, con 0 aprobaciones requeridas (equipo de
  una sola persona).
- **`reservaya`**: a partir de que el backend pasó a desplegarse de forma independiente
  (HT-04), las features nuevas de infraestructura/QA parten de **`main`** en vez de
  `dev` — `dev` quedó congelada a propósito porque sigue sirviendo la demo anterior del
  monorepo y no debe tocarse. `main` y `dev` de este repo **no tienen branch protection
  configurada todavía** (pendiente, no bloqueante para el proyecto actual).

### Ramas activas (estado real al momento de este reporte)

**`reservaya`**

| Rama | Origen | Estado |
|---|---|---|
| `main` | — | Producción, desplegada en Railway |
| `dev` | — | Congelada (demo del monorepo viejo) |
| `old` | `dev` | Snapshot del monorepo antes de separar el frontend |
| `feature/HT04-dockerfile-backend` | `main` | [PR #67](https://github.com/Ryusse/reservaya/pull/67) — CI/CD, Dockerfile, lint — en revisión |
| `feature/backend-unit-tests` | `main` | [PR #69](https://github.com/Ryusse/reservaya/pull/69) — pruebas unitarias de modelos — en revisión |
| `feature/56-ruby-4`, `feature/58-fix-dev-integration`, `feature/61-fix-horario-espacios`, `feature/auth-cookie-httponly` | `dev`/`main` | Historial de features ya mergeadas |

**`reservaya-frontend`**

| Rama | Origen | Estado |
|---|---|---|
| `main` | — | Producción, desplegada en Railway |
| `dev` | — | Integración activa |
| `feature/HT04-{chakra-ui,store-http,services,forms,ci,deploy,vitest}` | `dev` | Historial de la migración HT-04, todas mergeadas |
| `docs/HT04-pruebas-integrales` | `dev` | Documentación de QA (contenido migrado a esta Wiki) |

### Diagrama de flujo

```mermaid
gitGraph
    commit id: "main"
    branch dev
    commit id: "dev"
    branch feature/HT04-x
    commit id: "feat: x"
    commit id: "test: x"
    checkout dev
    merge feature/HT04-x id: "PR squash merge"
    checkout main
    merge dev id: "release"
```

---

## 9.1.3.2 Fuentes

### Backend — `reservaya/`

Rails API-only, organización estándar MVC + una capa de `services` para lógica que no
encaja en un modelo (ej. firma de JWT):

```
app/
├── controllers/         # 1 por recurso: sessions, users, spaces, reservations, dashboard
├── models/               # User, Space, Reservation — reglas de negocio como validations
├── services/             # JsonWebToken (firmar/verificar JWT)
├── jobs/, mailers/       # Scaffolding de Rails, sin uso actual
└── views/                # Jbuilder — serialización JSON de las respuestas

config/
├── routes.rb
├── database.yml          # Stack "Solid" de Rails 8 (primary/cache/queue/cable)
├── initializers/cors.rb  # Pendiente de habilitar (reservaya#63)
└── environments/

db/
├── migrate/               # Historial de migraciones
└── schema.rb

spec/                      # RSpec — pruebas unitarias de modelos (este reporte, §9.1.7.1)
├── factories/
└── models/

test/                      # Minitest — scaffolding de Rails sin uso (reemplazado por spec/)
```

Detalle de convenciones y comandos: [`reservaya/CLAUDE.md`](https://github.com/Ryusse/reservaya/blob/dev/CLAUDE.md).

### Frontend — `reservaya-frontend/src/`

TanStack Start, en capas donde las dependencias apuntan hacia adentro:
`routes → pages → hooks → services → adapters → lib/http → API`:

```
src/
├── models/          # Tipos de dominio — Zod como fuente de verdad (User, Space, Credentials, Registration, Role)
├── adapters/        # API cruda <-> modelo (fechas, enums snake_case -> camelCase)
├── lib/             # http (axios), api-error, nav, env (Zod + @t3-oss/env-core)
├── services/        # auth.service.ts, spaces.service.ts — lógica + llamadas a la API
├── hooks/           # use-session, use-spaces, use-login, use-register, use-logout,
│                    # use-create-space, use-update-space, use-deactivate-space,
│                    # use-api-errors, form.ts / form-context.ts (TanStack Form)
├── stores/          # session.store.ts — TanStack Store (estado global de sesión)
├── components/
│   ├── ui/          # Snippets de Chakra UI (provider, color-mode, toaster, tooltip, campos de formulario)
│   ├── layout/      # app-shell, sidebar
│   └── spaces/      # space-form, space-form-dialog, deactivate-space-dialog
├── pages/           # Contenedores de ruta: auth/login, auth/register, admin/spaces, user/home
├── routes/          # Árbol de TanStack Router (file-based) + guard de rol (_authed.tsx)
├── integrations/    # Wiring de TanStack Query (devtools, root-provider)
├── router.tsx
└── styles.css
```

Detalle de convenciones y comandos: [`reservaya-frontend/CLAUDE.md`](https://github.com/Ryusse/reservaya-frontend/blob/dev/CLAUDE.md).

## Relación con GitHub

| Qué | Dónde |
|---|---|
| Tablero (issues + historias de ambos repos) | [Project #10](https://github.com/users/Ryusse/projects/10) |
| Gitflow del backend | [`reservaya/docs/gitflow.md`](https://github.com/Ryusse/reservaya/blob/dev/docs/gitflow.md) |
| Gitflow del frontend | [`reservaya-frontend/docs/gitflow.md`](https://github.com/Ryusse/reservaya-frontend/blob/dev/docs/gitflow.md) |
