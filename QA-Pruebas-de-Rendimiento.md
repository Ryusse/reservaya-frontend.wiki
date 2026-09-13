# QA — Pruebas de rendimiento (APF1 §9.1.7.5)

## Objetivo

Medir los tiempos de respuesta del sistema en condiciones normales de uso —**un usuario
a la vez**— para verificar que la experiencia es aceptable y para dejar una línea base
con la que comparar futuras versiones. Cubre de forma directa **RNF02** (consulta de
disponibilidad en menos de 2 segundos).

### Diferencia con las pruebas de estrés

Es un error común confundir estas dos pruebas, así que se aclara explícitamente:

| | Pruebas de rendimiento (esta página) | [Pruebas de estrés](QA-Pruebas-de-Estres) |
|---|---|---|
| Pregunta que responde | ¿Qué tan rápido responde el sistema a **un** usuario? | ¿Qué tan bien aguanta el sistema **muchos** usuarios al mismo tiempo? |
| Concurrencia | 1 (secuencial) | 20–100 simultáneos |
| Qué se mide | Latencia por request | Peticiones por segundo, tasa de fallos bajo carga |

## Metodología y herramientas

- **Backend**: `ab` (Apache Bench), concurrencia 1, contra un contenedor local con la
  imagen de producción real (mismo `Dockerfile` que se despliega en Railway) y una base
  de datos con datos de prueba (5 espacios).
- **Frontend**: `curl` con métricas de tiempo (`time_starttransfer`, `time_total`) contra
  el sitio ya desplegado en Railway (https://reservaya.up.railway.app), y el reporte de
  tamaño de bundle que genera Vite en el build de producción.

---

## Backend — tiempo de respuesta por endpoint (1 usuario)

| Endpoint | Método | Requiere sesión | Tiempo de respuesta |
|---|---|---|---|
| `/up` (healthcheck) | GET | No | **2.3 ms** |
| `/spaces` (listado) | GET | Sí | **4.1 ms** |
| `/session` (login) | POST | No | **187.4 ms** |

**Lectura**: los endpoints de lectura (`/up`, `/spaces`) responden en pocos milisegundos.
El login es notablemente más lento — no es un problema de rendimiento sino una decisión
de seguridad: `has_secure_password` usa `bcrypt`, un algoritmo de hash **diseñado para
ser lento** y así dificultar ataques de fuerza bruta contra contraseñas (RNF04). Aun así,
187 ms está muy por debajo de cualquier umbral perceptible por un usuario humano
(~1 segundo).

Todos los tiempos cumplen holgadamente el umbral de **2 segundos** de RNF02.

## Frontend — carga de página y tamaño del bundle

### Tiempo de carga (contra el sitio desplegado en Railway)

| Métrica | Valor (promedio de 3 mediciones, tras la primera petición) |
|---|---|
| Tiempo hasta el primer byte (TTFB) | **~0.39 s** |
| Tiempo total de la respuesta HTML | **~0.55 s** |
| Tamaño del documento HTML inicial | 54.5 KB |

La primera petición después de un período sin tráfico tomó 0.71 s (arranque en frío del
contenedor en Railway) — comportamiento normal en plataformas serverless/autoscaling y no
representativo del uso continuo.

### Tamaño del bundle de JavaScript (build de producción)

| Archivo | Tamaño |
|---|---|
| `index-*.js` (código principal de la aplicación) | 588 KB |
| `http-*.js` (cliente HTTP, axios) | 156 KB |
| `form-*.js` (TanStack Form) | 72 KB |
| `session.store-*.js` | 48 KB |
| Resto de chunks (por ruta: login, registro, admin, etc.) | < 20 KB cada uno |
| **Total servido al navegador** | **984 KB** |

**Lectura**: el bundle principal (588 KB) concentra la mayor parte del peso. Vite lo
señala como advertencia en el build (`Some chunks are larger than 500 kB`) — es una
oportunidad de mejora futura (code-splitting más agresivo por ruta), pero no bloquea
ningún requisito no funcional actual del proyecto.

## Conclusión

El sistema cumple RNF02 con margen amplio: la operación más lenta medida (login, 187 ms)
está dos órdenes de magnitud por debajo del umbral de 2 segundos, y el resto de
operaciones responde en milisegundos de un dígito. La carga inicial del frontend (~0.5 s
en caliente) es aceptable para una aplicación institucional de uso interno.

## Relación con GitHub

| Qué | Dónde |
|---|---|
| Issue | [`reservaya-frontend#24`](https://github.com/Ryusse/reservaya-frontend/issues/24) — Sprint 1 |
| RNF02 (consulta < 2s) | [`reservaya/docs/backlog.md`](https://github.com/Ryusse/reservaya/blob/dev/docs/backlog.md) |
| Pruebas de estrés (carga concurrente) | [QA — Pruebas de estrés](QA-Pruebas-de-Estres) |
