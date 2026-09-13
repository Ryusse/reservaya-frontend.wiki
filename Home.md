# ReservaYa — Documentación del sistema

Hub central de documentación que cruza **ambos repos** —
[`reservaya`](https://github.com/Ryusse/reservaya) (backend, Rails) y
[`reservaya-frontend`](https://github.com/Ryusse/reservaya-frontend) (frontend,
TanStack Start). Vive en esta Wiki para no favorecer a ninguno de los dos repos ni
duplicar contenido entre ellos.

## Páginas

- [Estructura del proyecto](Estructura-del-Proyecto) — ramas, flujo de trabajo y organización del código fuente de ambos repos
- [QA — Pruebas unitarias](QA-Pruebas-Unitarias) — backend (RSpec, 48 tests) + frontend (Vitest, 20 tests)
- [QA — Pruebas integrales](QA-Pruebas-Integrales) — front + API juntos, HT-01/HU01/HU02/HU03
- [QA — Pruebas de estrés](QA-Pruebas-de-Estres) — carga concurrente sobre la API (APF1 §9.1.7.3)
- [QA — Pruebas de configuración](QA-Pruebas-de-Configuracion) — entornos y variables, backend + frontend (APF1 §9.1.7.4)
- [QA — Pruebas de rendimiento](QA-Pruebas-de-Rendimiento) — tiempos de respuesta, backend + frontend (APF1 §9.1.7.5)
- [Arquitectura del sistema](Arquitectura) — diagramas de despliegue, clases y componentes

## Documentación que sigue viviendo en cada repo (no aquí)

Todo lo que es **específico de un solo repo** (convenciones de código, gitflow, setup
local, backlog, skills de Claude Code) sigue en `docs/` y `CLAUDE.md` de cada repo,
versionado junto al código y revisado en PRs:

| Qué | Dónde |
|---|---|
| Backlog de producto, PRD, gitflow, sprint-1 | [`reservaya/docs/`](https://github.com/Ryusse/reservaya/tree/dev/docs) |
| Convenciones de arquitectura y despliegue del backend | [`reservaya/CLAUDE.md`](https://github.com/Ryusse/reservaya/blob/dev/CLAUDE.md) |
| Convenciones de arquitectura y despliegue del frontend | [`reservaya-frontend/CLAUDE.md`](https://github.com/Ryusse/reservaya-frontend/blob/dev/CLAUDE.md) |
| Tablero (issues + historias de ambos repos) | [Project #10](https://github.com/users/Ryusse/projects/10) |

**Regla simple**: si el doc describe cómo probar/documentar el **sistema completo**
(front + back juntos), va en esta Wiki. Si describe solo un repo, va en el `docs/` de
ese repo.
