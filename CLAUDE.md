# AGENTS.md -Tablero de precios de vuelos

App web que registra y grafica en el tiempo el precio de vuelos (SerpApi → FastAPI + SQLite → React).
Metodología: Spec-Driven Development liviano. La spec es la fuente de verdad.

## Arranque (obligatorio)

1. Lee `.ai/project-context.md`. Si cambió el stack, la arquitectura, una integración o un estándar, actualízalo con `/scan`.
2. Lee `.ai/current`: contiene el nombre de la spec activa (carpeta dentro de `specs/`). Si no existe o está vacío, no hay trabajo en curso: usa `/spec`.
3. Antes de cualquier tarea, carga SOLO la skill de su dominio. Cada skill indica qué secciones de `project-context.md` leer; no cargues el resto.
4. Si falta información crítica, márcala `[PREGUNTA]` y pregúntame. Para detalles menores, usa un valor por defecto seguro y regístralo en la spec.

## Skills por dominio (carga solo la de tu tarea)

- `.claude/skills/backend/SKILL.md` — API, proveedores, servicios, scheduler
- `.claude/skills/data/SKILL.md` — modelos, base de datos, historial de precios
- `.claude/skills/frontend/SKILL.md` — interfaz React y gráficos
- `.claude/skills/testing/SKILL.md` — tests, mocks, criterios de aceptación

## Flujo de trabajo

Una puerta humana entre cada paso: al terminar un comando, detente y espera mi OK.

1. `/spec <nombre>` — define qué, por qué y criterios de aceptación (AC). Crea `specs/NNN-nombre/spec.md` y fija `.ai/current`.
2. `/plan` — decisiones técnicas, archivos a tocar, riesgos. Escribe `plan.md`.
3. `/tasks` — lista ordenada y verificable con dependencias. Escribe `tasks.md`.
4. `/implement [dominio]` — ejecuta tareas pendientes, con tests.
5. `/review` — valida el código contra los AC de la spec (solo lectura).

Utilidades:

- `/scan` — refresca `.ai/project-context.md` desde el código real.
- `/status` — etapa actual, tareas hechas/pendientes, próximo paso.
- `/switch <spec>` — cambia la spec activa sin rehacer `/spec`.
- `/fix <descripción>` — corrección mínima de un bug; con `--trace` deja registro en `specs/bugs/`.

## Reglas inamovibles

- El proveedor de vuelos siempre va detrás de la interfaz `FlightPriceProvider`. Nada fuera de `providers/` conoce SerpApi.
- Los tests nunca consumen cuota real: usan respuestas simuladas (fixtures).
- Nunca se guardan precios inventados, estimados o rellenados. Si el proveedor falla, se registra el error y no se guarda dato.
- Ninguna llamada real a SerpApi sin avisarme antes (consume cuota gratuita).
- Las claves viven solo en variables de entorno; nunca en código, logs ni commits.
- Si el código y la spec se contradicen, corrige primero la spec, avísame y luego el código.
- Decisiones técnicas relevantes: una línea en `docs/decisions.md` (fecha, decisión, motivo).

## Definición de terminado

- Tests pasan (`pytest` en backend; `npm test` en frontend si existe).
- Cada AC de la spec tiene al menos un test nombrado con su ID (ej. `test_ac1_guarda_precio`).
- Spec, plan y tareas reflejan lo que realmente se hizo.
- No quedan claves, datos reales de la API ni archivos `.env` en el repo.

## Mapa del repo

```
CLAUDE.md                  # este archivo
.ai/project-context.md     # stack, arquitectura, estándares (fuente de verdad técnica)
.ai/current                # spec activa
.claude/commands/          # comandos del flujo
.claude/skills/            # skills por dominio
specs/NNN-nombre/          # spec.md, plan.md, tasks.md por funcionalidad
specs/bugs/                # trazas de /fix --trace
docs/decisions.md          # registro de decisiones
backend/  frontend/        # código
```

## Resultado de análisis para el MVP (2026-12-01)

- SerpApi publica actualmente un plan gratuito de 250 búsquedas exitosas al mes. El proyecto
  aplicará un límite global interno de 200 búsquedas para ambos usuarios. Las búsquedas
  idénticas pueden reutilizar caché por una hora; no usar `no_cache=true`.
- Una búsqueda de ida y vuelta puede requerir una consulta inicial y otra con
  `departure_token`. El MVP guarda el menor precio entre todas las opciones de la consulta
  inicial y usa a lo sumo una consulta con `departure_token`, sobre la opción más barata; el
  precio es el mínimo entre las opciones que devuelve el proveedor, no entre todas las
  combinaciones posibles.
- MVP local: actualización manual de un seguimiento por vez, sin scheduler ni reintentos
  automáticos. Las pruebas usan fixtures y nunca llaman a SerpApi.
- Etapas: (1) proveedor, validación, cuota e historial normalizado; (2) API y dashboard local
  con botón e historial; (3) acceso remoto con Cloud Run, autenticación para las cuentas
  Google autorizadas y una base persistente seleccionada antes de desplegar.
- Cloud Run puede escalar a cero, pero su filesystem es efímero: SQLite es solo para la etapa
  local. La latencia incluirá el arranque en frío y la consulta externa; mantener visible el
  último snapshot y evaluar una cola solo si la latencia observada lo justifica.
- Cualquier automatización futura debe ejecutarse mediante Cloud Scheduler/Cloud Run Job y
  respetar el mismo límite global. La clave de SerpApi siempre permanece en el backend.

La spec activa y sus preguntas abiertas están en
[001-recoleccion-manual](./specs/001-recoleccion-manual/spec.md).

Referencias oficiales: [Google Flights API](https://serpapi.com/google-flights-api),
[precios SerpApi](https://serpapi.com/pricing), [autoscaling de Cloud Run](https://cloud.google.com/run/docs/about-instance-autoscaling),
[filesystem de Cloud Run](https://cloud.google.com/run/docs/container-contract#file_system),
[jobs programados](https://cloud.google.com/run/docs/execute/jobs-on-schedule).
