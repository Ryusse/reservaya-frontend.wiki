# QA — Pruebas de configuración (APF1 §9.1.7.4)

## Objetivo

Verificar que ambos sistemas —el backend [`reservaya`](https://github.com/Ryusse/reservaya)
y el frontend [`reservaya-frontend`](https://github.com/Ryusse/reservaya-frontend)—
arrancan y se comportan correctamente bajo las distintas configuraciones de entorno con
las que se despliegan (variables de entorno, credenciales, bases de datos, CI), y que
detectan y reportan con claridad una configuración inválida o incompleta.

Esta prueba aplica a **ambos repositorios**, porque cada uno gestiona su propia
configuración de forma independiente (RNF07): el backend no conoce la configuración del
frontend y viceversa; solo se comunican por HTTP a través de una URL configurable.

## Metodología

Se ejecutaron los casos de prueba contra un entorno de contenedores real (Docker), usando
la misma imagen de producción que se despliega en Railway, para que los resultados
reflejen el comportamiento real del sistema y no una simulación. Cada caso documenta el
resultado esperado, el comando ejecutado y la evidencia obtenida.

---

## Backend (`reservaya`)

| ID | Caso | Comando / acción | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|
| CB-01 | Arranque en modo `production` con configuración completa | Contenedor Docker con la imagen de producción (`Dockerfile`), `RAILS_MASTER_KEY` y `DATABASE_URL` correctos | La aplicación arranca, prepara la base de datos y queda escuchando peticiones | ✅ Arranque exitoso — Puma inicia y responde en el puerto configurado (evidencia abajo) |
| CB-02 | Arranque con configuración incompleta (falta `RAILS_MASTER_KEY`) | Mismo contenedor, sin la variable `RAILS_MASTER_KEY` | La aplicación **no** debe arrancar en silencio ni con datos corruptos; debe fallar con un mensaje explícito | ✅ Falla de forma clara y explícita (evidencia abajo) |
| CB-03 | Configuración de las cuatro bases de datos del stack "Solid" de Rails (`primary`, `cache`, `queue`, `cable`) mediante variables de entorno | `DATABASE_URL`, `CACHE_DATABASE_URL`, `QUEUE_DATABASE_URL` y `CABLE_DATABASE_URL` apuntando a la misma instancia de Postgres | Las cuatro conexiones se resuelven sin error y las migraciones de cada una se aplican | ✅ `bin/rails db:prepare` crea y migra las cuatro sin error |
| CB-04 | Configuración del entorno de integración continua (CI) | GitHub Actions, `RAILS_ENV=test`, Postgres como servicio | Los pasos de análisis estático, lint, pruebas y build de la imagen terminan en verde | ✅ Corrida exitosa: [`reservaya` — Actions #34730646089](https://github.com/Ryusse/reservaya/actions/runs/34730646089) |

### Evidencia CB-01 — Arranque correcto

```
=> Booting Puma
=> Rails 8.1.3.1 application starting in production
Puma starting in single mode...
* Puma version: 8.0.2 ("Into the Arena")
* Ruby version: ruby 4.0.6 (2026-07-14 revision 03b6d3f889) +YJIT +PRISM [aarch64-linux]
* Environment: production
* Listening on http://0.0.0.0:3000
```

Configuración usada, definida en
[`Dockerfile`](https://github.com/Ryusse/reservaya/blob/main/Dockerfile) y
[`railway.json`](https://github.com/Ryusse/reservaya/blob/feature/HT04-dockerfile-backend/railway.json)
(healthcheck en `/up`, política de reinicio ante fallos; agregado en
[PR #67](https://github.com/Ryusse/reservaya/pull/67), pendiente de merge a `main`).

### Evidencia CB-02 — Falla clara ante configuración incompleta

```
Rails::Application::Configuration#secret_key_base=:
Missing `secret_key_base` for 'production' environment,
set this string with `bin/rails credentials:edit` (ArgumentError)
```

Este mismo error es el que se observó en el primer intento de despliegue en Railway,
antes de configurar la variable `RAILS_MASTER_KEY` en el servicio — confirma que el
comportamiento es consistente entre el entorno de prueba local y el entorno real de
producción.

### Evidencia CB-04 — CI en verde

Workflow: [`reservaya/.github/workflows/ci.yml`](https://github.com/Ryusse/reservaya/blob/feature/HT04-dockerfile-backend/.github/workflows/ci.yml)
(jobs: `scan_ruby`, `lint`, `test`, `docker_build`; el job `docker_build` se agregó en
[PR #67](https://github.com/Ryusse/reservaya/pull/67)).

---

## Frontend (`reservaya-frontend`)

| ID | Caso | Comando / acción | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|
| CF-01 | Variable de entorno `VITE_API_URL` con valor por defecto en desarrollo | `pnpm dev` sin archivo `.env` | La aplicación usa el valor por defecto documentado en [`src/env.ts`](https://github.com/Ryusse/reservaya-frontend/blob/dev/src/env.ts) (`http://localhost:3100`) | ✅ Arranca sin error, valida con Zod (`@t3-oss/env-core`) |
| CF-02 | Inyección de `VITE_API_URL` en el build de producción | Build de producción (`pnpm build`) con `VITE_API_URL` configurada para el backend desplegado | El cliente debe llamar a la URL configurada, no a un valor fijo | ⚠️ Detectado y corregido durante este mismo trabajo: ver nota abajo |
| CF-03 | Configuración de CI (tipos, lint, tests, build) | GitHub Actions en cada Pull Request | Todos los pasos terminan en verde | ✅ Corrida exitosa: [`reservaya-frontend` — Actions #34732652003](https://github.com/Ryusse/reservaya-frontend/actions/runs/34732652003) |

### Nota sobre CF-02 (caso real detectado en este proyecto)

Al desplegar por primera vez, la aplicación en producción intentaba conectarse a
`http://localhost:3100` (el valor de desarrollo) en lugar del backend real, porque la
variable de entorno `VITE_API_URL` de Railway aún no estaba configurada al momento de
generar el build. Esto es evidencia real de por qué esta prueba de configuración importa:
**las variables de Vite se incorporan al código en el momento del build, no en tiempo de
ejecución** — si se cambia la variable después de desplegar, hay que volver a construir
el proyecto para que tenga efecto. Una vez configurada la variable y regenerado el build,
el síntoma desapareció (confirmado con una nueva medición en
[Pruebas de rendimiento](QA-Pruebas-de-Rendimiento)).

---

## Conclusión

Ambos sistemas manejan su configuración de forma explícita y, ante un valor faltante o
incorrecto, fallan con mensajes claros en lugar de comportarse de forma silenciosa o
inconsistente — cumpliendo el objetivo de esta prueba. El único hallazgo (CF-02) fue
real, documentado y corregido como parte de este mismo ciclo de trabajo.

## Relación con GitHub

| Qué | Dónde |
|---|---|
| Issue | [`reservaya-frontend#23`](https://github.com/Ryusse/reservaya-frontend/issues/23) — Sprint 1 |
| Configuración de despliegue backend | [`reservaya#64`](https://github.com/Ryusse/reservaya/issues/64) |
