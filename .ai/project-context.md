# Contexto del proyecto

Fuente de verdad técnica. Cada skill indica qué secciones leer. Refrescar con `/scan` cuando exista código.
Última alineación con la spec: 2026-12-01 (`specs/001-recoleccion-manual/spec.md`).

## Resumen
Tablero que consulta precios de vuelos con SerpApi (engine `google_flights`), guarda el historial
y lo grafica. Lo usan dos personas con un límite de búsquedas compartido. Ruta inicial: EZE → MAD,
ida y vuelta, 1 adulto, USD. Los seguimientos admiten ida y vuelta o solo ida, con fechas fijas.

## Stack
- Backend: Python 3.12, FastAPI, SQLAlchemy 2, SQLite (solo etapa local), Pydantic, httpx, pytest.
- Frontend (etapa 002): React + TypeScript + Vite, Recharts.
- Despliegue (etapa 003): Cloud Run con autenticación Google y base persistente a elegir antes de
  desplegar. El filesystem de Cloud Run es efímero, así que SQLite no se usa en la nube.
- Config: variables de entorno en `.env` (con `.env.example` versionado).
- Gestión de paquetes: `uv` o `pip` en backend; `npm` en frontend.
- Sin scheduler en el MVP. Una automatización futura usaría Cloud Scheduler o Cloud Run Job y
  respetaría el mismo límite global.

## Arquitectura
Capas: Servicio → Provider → Repositorio. Frontend → API REST → Servicio → Repositorio.
Las actualizaciones son manuales, de un seguimiento por vez, sin reintentos automáticos.

```
backend/app/
  api/         # routers FastAPI (etapa 002)
  providers/   # FlightPriceProvider (interfaz) + SerpApiProvider
  services/    # orquestación: validar, controlar cuota, consultar, guardar
  models/      # SQLAlchemy + esquemas Pydantic
  core/        # config, logging
backend/tests/ # fixtures con respuestas simuladas en tests/fixtures/
frontend/src/{components,pages,api}
```

Patrones: puertos y adaptadores (el proveedor es intercambiable), repositorio para acceso a datos.
Nada fuera de `providers/` conoce SerpApi.

## Modelo de datos
Provisorio; el detalle se fija en `/plan`.
- routes(id, origin, destination, active): origen y destino como códigos IATA de aeropuerto.
- watches(id, route_id, trip_type, depart_date, return_date, passengers, cabin, currency):
  `return_date` es obligatoria solo en ida y vuelta.
- price_snapshots(id, watch_id, price, currency, airline, stops, price_level, provider, fetched_at):
  append-only, `fetched_at` en UTC. El precio usa decimal seguro, nunca `float`. Aerolínea, escalas
  y nivel de precio se guardan solo si el proveedor los devuelve. No se guarda JSON crudo.
- api_usage(id, provider, called_at, status): estados `ok`, `error` y `quota_exceeded`. El límite
  cuenta solo las búsquedas exitosas del período.

## Integraciones
- SerpApi `google_flights`: plan gratuito de 250 búsquedas exitosas al mes. Verificar parámetros en
  la documentación oficial antes de implementar. Las búsquedas idénticas reutilizan caché por una
  hora; no usar `no_cache=true`.
- Límite interno global de 200 búsquedas para ambos usuarios. El período se reinicia el día 1 de
  cada mes, según la renovación de la cuenta (`SERPAPI_RENEWAL_DAY`, por defecto 1).
- Solo ida: una búsqueda por actualización. Ida y vuelta: el precio guardado es el menor entre las
  opciones de la consulta inicial, más a lo sumo una consulta con `departure_token` sobre la opción
  más barata. Máximo de 2 búsquedas por actualización, y el presupuesto se verifica antes de empezar.
  Es el mínimo entre las opciones que devuelve el proveedor, no entre todas las combinaciones posibles.
- Pendiente: la documentación no aclara si el `price` de cada opción de la consulta inicial es el
  total de ida y vuelta; se resuelve con una búsqueda real autorizada (plan 001, tarea T0).
- Google no tiene API pública de vuelos; no se hace scraping propio.
- Variables de entorno: `SERPAPI_API_KEY`, `SERPAPI_MONTHLY_LIMIT` (por defecto 200),
  `SERPAPI_RENEWAL_DAY` (1 a 28, por defecto 1), `DATABASE_URL`. La clave nunca sale del backend.

## Estándares
- Tipado en Python (type hints) y TypeScript estricto.
- Nombres claros; comentarios solo para lo no obvio.
- Errores explícitos: registrar el fallo, no guardar datos falsos ni de relleno.
- Los tests usan fixtures y almacenamiento aislado, y fallan ante cualquier acceso de red.
- Cambios pequeños y verificables; tests antes de dar algo por terminado.
- Dependencias nuevas: justificar en una línea en `docs/decisions.md`.

## Endpoints previstos (etapa 002)
- GET /routes · POST /routes
- GET /routes/{id}/prices?from=&to=
- GET /usage
- Actualización manual de un seguimiento: endpoint a definir en la spec 002.

## Estado
Proyecto nuevo, sin código. Etapas del MVP: 001 recolección manual de precios (spec activa),
002 API y dashboard local, 003 acceso remoto. Alertas, automatización, multi-ciudad y cuentas con
datos separados quedan para versiones posteriores.
