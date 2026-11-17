# Contexto del proyecto

Fuente de verdad técnica. Cada skill indica qué secciones leer. Refrescar con `/scan`.

## Resumen
Tablero personal que consulta precios de vuelos con SerpApi (engine `google_flights`), guarda el
historial en SQLite y lo grafica. Ruta inicial: EZE → MAD, ida y vuelta, 1 adulto, USD.

## Stack
- Backend: Python 3.12, FastAPI, SQLAlchemy 2, SQLite, Pydantic, httpx, APScheduler, pytest.
- Frontend: React + TypeScript + Vite, Recharts.
- Config: variables de entorno en `.env` (con `.env.example` versionado).
- Gestión de paquetes: `uv` o `pip` en backend; `npm` en frontend.

## Arquitectura
Capas: Scheduler → Servicio → Provider → Repositorio. Frontend → API REST → Repositorio.

```
backend/app/
  api/         # routers FastAPI
  providers/   # FlightPriceProvider (interfaz) + SerpApiProvider
  services/    # orquestación: consultar, guardar, controlar cuota
  models/      # SQLAlchemy + esquemas Pydantic
  scheduler/   # tareas programadas
  core/        # config, logging
backend/tests/ # fixtures con respuestas simuladas en tests/fixtures/
frontend/src/{components,pages,api}
```

Patrones: puertos y adaptadores (el proveedor es intercambiable), repositorio para acceso a datos.

## Modelo de datos
- routes(id, origin, destination, trip_type, active)
- watches(id, route_id, depart_date, return_date)
- price_snapshots(id, watch_id, price, currency, airline, stops, price_level, provider, fetched_at, raw_json)
- api_usage(id, provider, called_at, status)

## Integraciones
- SerpApi `google_flights`: plan gratuito ~250 búsquedas/mes. Verificar parámetros en la documentación
  oficial antes de implementar. Cuota máxima configurable (`SERPAPI_MONTHLY_LIMIT`, por defecto 250).
- Google no tiene API pública de vuelos; no se hace scraping propio.
- Variables de entorno: `SERPAPI_API_KEY`, `SERPAPI_MONTHLY_LIMIT`, `DATABASE_URL`.

## Estándares
- Tipado en Python (type hints) y TypeScript estricto.
- Nombres claros; comentarios solo para lo no obvio.
- Errores explícitos: registrar el fallo, no guardar datos falsos.
- Cambios pequeños y verificables; tests antes de dar algo por terminado.
- Dependencias nuevas: justificar en una línea en `docs/decisions.md`.

## Endpoints previstos
- GET /routes · POST /routes
- GET /routes/{id}/prices?from=&to=
- GET /usage

## Estado
Proyecto nuevo, sin código. Etapas previstas: 001 recolección de precios, 002 API + scheduler,
003 dashboard, 004 alertas y más rutas.
