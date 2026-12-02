# Plan 001 — Recolección manual de precios

Spec: [spec.md](./spec.md). Fecha del plan: 2026-12-01.

## Bloqueo a resolver antes de implementar ida y vuelta

La documentación oficial de SerpApi (consultada 2026-12-01) **no dice** si el `price` de cada opción
de la consulta inicial de ida y vuelta (`type=1`) es el total del viaje o solo el tramo de ida. El
único ejemplo publicado es de solo ida. Tampoco documenta qué devuelve la consulta con
`departure_token`, ni el formato de error ni qué campos pueden faltar.

Consecuencias para la spec:

- Si el `price` inicial es el total: el mínimo entre opciones es el precio de ida y vuelta (AC-9) y
  la consulta con `departure_token` solo aporta detalle del regreso. Se puede omitir para ahorrar
  cuota, y cada actualización usa una sola búsqueda.
- Si el `price` inicial es solo el tramo de ida: el mínimo entre opciones **no** es el menor precio
  de ida y vuelta, y con un máximo de 2 búsquedas no se cumple lo pedido. Habría que corregir la spec
  (AC-3 y AC-9) antes de seguir.

**Resolución propuesta (tarea T0):** una única búsqueda real EZE → MAD de ida y vuelta, con tu
autorización previa (AGENTS.md prohíbe llamadas reales sin avisar). Consume 1 de las 200 búsquedas
del presupuesto interno. Si hace falta ver la consulta con `departure_token`, serían 2 en total.
La respuesta real queda fuera del repo (AGENTS.md no admite datos reales de la API ahí) y solo sirve
para construir fixtures simuladas con la misma estructura. Mientras tanto se puede avanzar con todo
lo que no depende de esto.

## Enfoque técnico

Capas: servicio → provider → repositorio, con puertos y adaptadores. Código solo en `backend/`.
Esta etapa no incluye API, frontend ni scheduler.

- **Interfaz `FlightPriceProvider`** con dos operaciones: `max_searches(trip_type)` y
  `quote(query) -> FlightQuote`. La cotización incluye `searches_used`. Así el servicio verifica el
  presupuesto antes de empezar (AC-4) y registra el consumo real, sin conocer los detalles de SerpApi.
- **`SerpApiProvider`** (único módulo que nombra SerpApi): arma los parámetros, consulta con
  `httpx`, normaliza y elige el mínimo entre `best_flights` y `other_flights`, ignorando las opciones
  sin precio. El orden de la respuesta no importa (AC-9).
- **Errores tipados** del proveedor: clave ausente, timeout, HTTP no 2xx, JSON inválido, sin precio.
  El servicio los captura, registra `error` en `api_usage` y no guarda snapshot. Nunca hay reintentos
  (AC-7). Los mensajes de error no incluyen la URL con la clave (AC-2).
- **Servicio `refresh_watch(watch_id)`**: valida el seguimiento, calcula el período de cuota, verifica
  que alcance el presupuesto para el máximo de búsquedas de la operación, consulta, guarda el snapshot
  y registra el uso. Una sola actualización por llamada.
- **Cuota:** cada búsqueda ejecutada genera una fila en `api_usage`. Solo las `ok` cuentan contra el
  límite del período (SerpApi no cuenta las fallidas). El período empieza en el último día
  `SERPAPI_RENEWAL_DAY` a las 00:00 UTC (AC-10). Un `quota_exceeded` se registra una vez por intento.
- **Precio:** `Decimal` en memoria y texto decimal en SQLite mediante un tipo propio. El tipo `Numeric`
  de SQLAlchemy sobre SQLite devolvería `float`, que la spec prohíbe (AC-5).
- **Tests:** `conftest.py` con fixture `autouse` que bloquea `socket` (AC-8), base SQLite temporal por
  test y `httpx.MockTransport` con fixtures JSON.

### Alternativas descartadas

- `pytest-socket` para bloquear la red: dependencia nueva para algo que resuelve una fixture de pocas líneas.
- `Numeric`/`Float` para el precio: SQLite los trata como `float`.
- Guardar el precio en centavos enteros: las monedas no comparten exponente (JPY, USD).
- Llamar siempre a `departure_token` en ida y vuelta: gasta cuota sin garantía de aportar precio (ver bloqueo).
- Entrada por línea de comandos (`python -m app.collect`): no está en la spec; el disparo manual llega con la API de la etapa 002.
- Lock distribuido para la cuota: innecesario en local con SQLite de un proceso; se revisa en la etapa 003.

## Archivos por dominio

**Backend** (`backend/`)
- `pyproject.toml` — dependencias: `sqlalchemy`, `pydantic`, `httpx`, `pytest`.
- `app/core/config.py` — lee `SERPAPI_API_KEY`, `SERPAPI_MONTHLY_LIMIT` (200), `SERPAPI_RENEWAL_DAY`
  (1–28, rechaza otros valores) y `DATABASE_URL`.
- `app/providers/base.py` — `FlightPriceProvider`, `FlightQuery`, `FlightQuote`, errores tipados.
- `app/providers/serpapi.py` — `SerpApiProvider`.
- `app/services/quota.py` — período, conteo y verificación de presupuesto.
- `app/services/collection.py` — `refresh_watch`.
- `.env.example` — variables sin valores reales.

**Data** (`backend/app/models/`)
- `types.py` — tipo `Decimal` ↔ texto.
- `orm.py` — modelos SQLAlchemy.
- `schemas.py` — validación Pydantic de seguimientos (AC-1).
- `app/repositories.py` — repositorio de rutas, seguimientos, snapshots y uso.

**Frontend:** ninguno en esta etapa.

**Testing** (`backend/tests/`)
- `conftest.py` — bloqueo de red, base temporal, reloj inyectable.
- `fixtures/` — respuestas simuladas de solo ida, de ida y vuelta (opciones desordenadas, algunas sin
  precio), vacía, sin campos opcionales y con error.
- Un archivo de tests por dominio: validación, proveedor, cuota, servicio, arquitectura.

## Cambios al modelo de datos

Parten de lo provisorio de `project-context.md`:

- `routes(id, origin, destination, active)` — IATA de 3 letras en mayúscula.
- `watches(id, route_id, trip_type, depart_date, return_date, passengers, cabin, currency)` —
  `return_date` obligatoria solo en ida y vuelta, y posterior a la salida.
- `price_snapshots(id, watch_id, price, currency, airline, stops, price_level, provider, fetched_at,
  price_scope)` — sin `raw_json`. `price_scope` etiqueta el precio (`one_way` o `min_of_options`) para AC-9.
  `price_level` se guarda como texto tal cual lo devuelve el proveedor, porque la documentación no
  enumera sus valores. Append-only: el repositorio no expone actualización ni borrado.
- `api_usage(id, provider, watch_id, called_at, status, error_type)` — `status` ∈ `ok`, `error`,
  `quota_exceeded`. `error_type` es un código corto, sin texto libre del proveedor.

## Cobertura de AC

| AC | Tests (nombre con ID) |
|---|---|
| AC-1 | `test_ac1_rechaza_iata_invalido`, `test_ac1_rechaza_regreso_anterior_o_igual`, `test_ac1_solo_ida_sin_regreso`, `test_ac1_ida_vuelta_exige_regreso`, `test_ac1_valida_pasajeros_cabina_moneda` |
| AC-2 | `test_ac2_no_importa_serpapi_fuera_de_providers`, `test_ac2_servicio_usa_proveedor_falso`, `test_ac2_sin_clave_falla_antes_de_http`, `test_ac2_clave_ausente_de_errores_y_logs`, `test_ac2_normaliza_fixture_valida` |
| AC-3 | `test_ac3_solo_ida_una_busqueda`, `test_ac3_ida_vuelta_maximo_dos_busquedas` |
| AC-4 | `test_ac4_exige_presupuesto_para_el_maximo_de_la_operacion`, `test_ac4_bloquea_al_llegar_al_limite`, `test_ac4_registra_quota_exceeded` |
| AC-5 | `test_ac5_snapshot_con_campos_requeridos`, `test_ac5_precio_es_decimal_sin_float`, `test_ac5_snapshots_append_only`, `test_ac5_campos_opcionales_none_si_faltan`, `test_ac5_no_guarda_json_crudo` |
| AC-6 | `test_ac6_timeout`, `test_ac6_http_error`, `test_ac6_json_invalido`, `test_ac6_respuesta_sin_precio`, `test_ac6_cuota_agotada`: en todos, sin snapshot, historial intacto y error registrado |
| AC-7 | `test_ac7_una_actualizacion_un_seguimiento`, `test_ac7_sin_reintentos_automaticos`, `test_ac7_sin_scheduler` |
| AC-8 | `test_ac8_red_bloqueada_falla`, `test_ac8_base_aislada_por_test` |
| AC-9 | `test_ac9_minimo_independiente_del_orden`, `test_ac9_ignora_opciones_sin_precio`, `test_ac9_etiqueta_precio_minimo_entre_opciones` |
| AC-10 | `test_ac10_periodo_inicia_en_dia_de_renovacion`, `test_ac10_busquedas_previas_no_cuentan`, `test_ac10_renewal_day_invalido_rechazado` |

## Riesgos

- **Semántica del precio de ida y vuelta sin confirmar:** puede invalidar AC-3 y AC-9. Mitigación: T0.
- **Fixtures hechas a mano:** hasta T0 se construyen desde la estructura documentada y pueden no
  reflejar la respuesta real. Mitigación: reemplazar o contrastar con la respuesta real de T0.
- **Formato de error y opcionalidad de campos no documentados:** se asume que un error trae la clave
  `error` y que `price` puede faltar. Ante cualquier respuesta sin precio utilizable se registra
  `error`. Se confirma con T0.
- **Cuota:** la caché de SerpApi no cuenta, pero el servicio no puede distinguir un acierto de caché;
  el contador interno puede sobrestimar, lo que es del lado seguro. Dos actualizaciones simultáneas
  podrían pasar el chequeo a la vez; en local se mitiga serializando las actualizaciones con un lock
  del proceso. Se revisa en la etapa 003.
- **Fallos del proveedor:** timeout y errores HTTP no deben dejar snapshots ni consumir presupuesto
  contado; cubierto por AC-5 y AC-6.
- **Acoplamiento:** el único punto que conoce SerpApi es `providers/`, y un test lo verifica (AC-2).
  `max_searches` y `searches_used` evitan filtrar el detalle de las 2 consultas al servicio.
- **Migración a la nube (etapa 003):** el tipo `Decimal` ↔ texto y las consultas por período deben
  portarse a la base persistente que se elija.

## Chequeo contra reglas inamovibles de AGENTS.md

- Proveedor detrás de `FlightPriceProvider`; nada fuera de `providers/` conoce SerpApi: se respeta.
- Tests sin cuota real: se respeta. T0 es la única llamada real, queda fuera de `pytest` y requiere tu OK.
- Sin precios inventados ni rellenados: se respeta; los fallos no guardan datos.
- Claves solo en variables de entorno: se respeta; los errores y logs no las incluyen.
- Spec y código contradictorios: la spec tenía una verificación pendiente que la documentación no
  resuelve; queda reflejada en el bloqueo de arriba. No hay choques con las reglas.

## Tareas previstas (para `/tasks`)

T0 llamada real autorizada → contratos y fixtures; config y modelos; validación; proveedor; cuota;
servicio; tests de arquitectura y red. Las dependencias exactas se definen en `/tasks`.
