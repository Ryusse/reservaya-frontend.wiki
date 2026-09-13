# QA — Pruebas unitarias (APF1 §9.1.7.1)

## Objetivo

Verificar, de forma aislada y automatizada, que las unidades de código más pequeñas del
sistema —funciones puras, adaptadores y las validaciones de negocio de los modelos—
se comportan según lo especificado, sin depender de una base de datos real ni de la
red. Esta prueba aplica a **ambos repositorios**, cada uno con su propio framework:

| Repo | Framework | Qué cubre |
|---|---|---|
| [`reservaya`](https://github.com/Ryusse/reservaya) (backend) | RSpec + Shoulda Matchers + FactoryBot | Validaciones de negocio de los modelos `User`, `Space` y `Reservation` |
| [`reservaya-frontend`](https://github.com/Ryusse/reservaya-frontend) | Vitest + Testing Library | Adaptadores (API → modelo), esquemas Zod y helpers de navegación |

## Metodología

Ambas suites se ejecutaron de verdad —no se documentan resultados hipotéticos—:
la del backend contra un contenedor Docker con la misma imagen de producción que se
despliega en Railway y una base de datos Postgres real (las validaciones de
`Reservation` consultan la base para detectar solapamientos); la del frontend en el
pipeline de CI de GitHub Actions.

---

## Backend (`reservaya`) — modelos

### Contexto

Los archivos `test/models/{user,space,reservation}_test.rb` existían pero estaban
vacíos (esqueleto por defecto de Rails Minitest, sin una sola aserción real), y el
fixture `test/fixtures/users.yml` referenciaba una columna `password` que no existe en
la tabla (`has_secure_password` solo persiste `password_digest`) — con `fixtures :all`
en `test_helper.rb`, ese error rompía la carga de fixtures para toda la suite, no solo
para los tests de usuario. El equipo ya había incorporado `rspec-rails`,
`shoulda-matchers` y `factory_bot_rails` al `Gemfile` con esa intención, así que se
completó el *bootstrap* de RSpec y se escribieron specs reales sobre esas herramientas
en vez de reparar el esqueleto de Minitest.

### Cobertura

| Modelo | Casos cubiertos |
|---|---|
| [`User`](https://github.com/Ryusse/reservaya/blob/feature/backend-unit-tests/app/models/user.rb) | Presencia y formato de `email`, unicidad (sin distinguir mayúsculas), longitud mínima de `password` (solo al crear o al cambiarla explícitamente), autenticación correcta e incorrecta con `has_secure_password` |
| [`Space`](https://github.com/Ryusse/reservaya/blob/feature/backend-unit-tests/app/models/space.rb) | Presencia de campos obligatorios, `capacity > 0`, `end_time` posterior a `start_time`, enums `status`/`space_type` |
| [`Reservation`](https://github.com/Ryusse/reservaya/blob/feature/backend-unit-tests/app/models/reservation.rb) | Rango de fechas permitido (no en el pasado, máximo 7 días de anticipación), espacio activo, horario dentro del rango del espacio, cupos dentro de la capacidad, máximo de 3 reservas activas por usuario, solapamiento del mismo usuario, y disponibilidad por tipo de espacio (bloqueo total en `private_space`, cupos compartidos en `shared_space`) |

Specs: [`spec/models/user_spec.rb`](https://github.com/Ryusse/reservaya/blob/feature/backend-unit-tests/spec/models/user_spec.rb),
[`spec/models/space_spec.rb`](https://github.com/Ryusse/reservaya/blob/feature/backend-unit-tests/spec/models/space_spec.rb),
[`spec/models/reservation_spec.rb`](https://github.com/Ryusse/reservaya/blob/feature/backend-unit-tests/spec/models/reservation_spec.rb).

### Evidencia — ejecución real

Contenedor con la imagen de producción (`Dockerfile`) + Postgres local, `RAILS_ENV=test`:

```
$ bundle exec rspec
................................................

Finished in 0.25796 seconds (files took 1.19 seconds to load)
48 examples, 0 failures
```

También en verde sobre los mismos archivos: `bin/rubocop spec` (0 *offenses*) y
`bin/brakeman` (0 *warnings* nuevos). El job `test` del CI corre
`bin/rails db:test:prepare && bundle exec rspec` en cada Pull Request; corrida real:
[`reservaya` — Actions #34734680694](https://github.com/Ryusse/reservaya/actions/runs/34734680694).

### Hallazgo documentado (no bloqueante)

Al ejercitar la validación de presencia de `seats_reserved` con un valor `nil` en
memoria, `Reservation#validate_shared_space_capacity` intentaba sumarlo a la capacidad
ya usada y lanzaba `TypeError` en vez de agregar un error de validación. En la práctica
no ocurre con datos persistidos porque la columna es `NOT NULL DEFAULT 1`; se dejó
señalado en el PR para decidir si conviene un *guard* adicional, sin corregirlo junto
con las pruebas para no mezclar cambios de comportamiento con cobertura.

---

## Frontend (`reservaya-frontend`) — adaptadores y modelos

### Cobertura

| Archivo | Qué prueba |
|---|---|
| [`src/adapters/session.adapter.test.ts`](https://github.com/Ryusse/reservaya-frontend/blob/dev/src/adapters/session.adapter.test.ts) | Mapeo de la respuesta cruda de sesión de la API al modelo `Session` del cliente |
| [`src/adapters/space.adapter.test.ts`](https://github.com/Ryusse/reservaya-frontend/blob/dev/src/adapters/space.adapter.test.ts) | Mapeo de espacios (fechas, enums `snake_case` → `camelCase`) |
| [`src/models/registration.test.ts`](https://github.com/Ryusse/reservaya-frontend/blob/dev/src/models/registration.test.ts) | Validación del esquema Zod de registro (HU03) |
| [`src/models/role.test.ts`](https://github.com/Ryusse/reservaya-frontend/blob/dev/src/models/role.test.ts) | Guard de rol usado por el router (HT-01) |
| [`src/models/space.test.ts`](https://github.com/Ryusse/reservaya-frontend/blob/dev/src/models/space.test.ts) | Validación del esquema Zod de espacio (HU01/HU02) |
| [`src/lib/nav.test.ts`](https://github.com/Ryusse/reservaya-frontend/blob/dev/src/lib/nav.test.ts) | Helper de navegación del shell/sidebar |

### Evidencia — ejecución real

Salida real de Vitest en CI (no local, para que refleje el mismo entorno que evalúa
cada Pull Request):

```
 Test Files  6 passed (6)
      Tests  20 passed (20)
   Duration  7.78s
```

Corrida completa: [`reservaya-frontend` — Actions #34732145875](https://github.com/Ryusse/reservaya-frontend/actions/runs/34732145875).
El job `Frontend (types · lint)` del CI corre `pnpm check && pnpm test && pnpm build`
en cada Pull Request contra `dev`/`main`; estas pruebas se agregaron y mergearon en
[PR #25](https://github.com/Ryusse/reservaya-frontend/pull/25).

---

## Conclusión

Ambos repositorios cuentan con una suite de pruebas unitarias real y automatizada que
corre en CI en cada Pull Request: 48 ejemplos en el backend (RSpec) y 20 en el frontend
(Vitest), los 68 en verde. El único hallazgo (`TypeError` en un caso límite de
`Reservation`) es de bajo riesgo y quedó documentado para una mejora futura, sin
bloquear la funcionalidad actual.

## Relación con GitHub

| Qué | Dónde |
|---|---|
| Issue (backend) | [`reservaya#68`](https://github.com/Ryusse/reservaya/issues/68) — Sprint 2 |
| Pull Request (backend, pendiente de merge) | [`reservaya#69`](https://github.com/Ryusse/reservaya/pull/69) |
| Pull Request (frontend, mergeado) | [`reservaya-frontend#25`](https://github.com/Ryusse/reservaya-frontend/pull/25) |
