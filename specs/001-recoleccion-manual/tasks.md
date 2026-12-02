# Tareas 001 — Recolección manual de precios

Spec: [spec.md](./spec.md) · Plan: [plan.md](./plan.md). Fecha: 2026-12-01.

Formato: `- [ ] Tn [dominio] descripción — cubre: AC-x — depende de: Tm`.
Todas las rutas son relativas a `backend/`, salvo que se indique otra cosa.

## Fase 1 — Base del proyecto

- [ ] T1 [backend] Crear la estructura `backend/app/{core,providers,services,models}`, `backend/tests/fixtures/` y `pyproject.toml` (sqlalchemy, pydantic, httpx, pytest); actualizar `.env.example` con `SERPAPI_MONTHLY_LIMIT=200` y `SERPAPI_RENEWAL_DAY=1` — cubre: AC-8 — depende de: —
- [ ] T2 [backend] `core/config.py`: leer `SERPAPI_API_KEY`, `SERPAPI_MONTHLY_LIMIT` (200), `SERPAPI_RENEWAL_DAY` (1–28, rechaza otros valores) y `DATABASE_URL` desde el entorno y `.env` — cubre: AC-4, AC-10 — depende de: T1
- [ ] T3 [testing] `tests/conftest.py`: fixture `autouse` que bloquea `socket`, base SQLite temporal por test y reloj inyectable; tests `test_ac8_red_bloqueada_falla` y `test_ac8_base_aislada_por_test` — cubre: AC-8 — depende de: T1
- [ ] T4 [testing] Tests de configuración: `test_ac10_renewal_day_invalido_rechazado` y valores por defecto — cubre: AC-10 — depende de: T2, T3

## Fase 2 — Búsqueda real autorizada (puerta de decisión)

- [ ] T5 [backend] Plan T0: una sola búsqueda real EZE → MAD, ida y vuelta, 1 adulto, USD, salida 2027-02-02 y regreso 2027-02-16 (fechas por defecto, cambiables). Script **fuera del repo** (carpeta temporal de la sesión) que lee la clave del `.env` sin imprimirla. Comprobar que la respuesta no contiene la clave. Informar si el `price` de cada opción es el total de ida y vuelta, el formato de error y los campos opcionales. La respuesta real **no se guarda en el repo**. — cubre: AC-3, AC-9 — depende de: T2
  - Autorización recibida el 2026-12-01 para **una** búsqueda. La consulta con `departure_token` requiere una autorización aparte.
  - Si el `price` fuera solo del tramo de ida, se detiene el trabajo y se corrigen primero la spec (AC-3 y AC-9) y el plan.

## Fase 3 — Datos

- [ ] T6 [data] `models/types.py`: tipo SQLAlchemy `Decimal` ↔ texto decimal — cubre: AC-5 — depende de: T1
- [ ] T7 [data] `models/orm.py`: `routes`, `watches`, `price_snapshots` (con `price_scope`, sin `raw_json`) y `api_usage` (estados `ok`, `error`, `quota_exceeded`) — cubre: AC-5, AC-6 — depende de: T6
- [ ] T8 [data] `models/schemas.py`: validación Pydantic de seguimientos (IATA, fechas, tipo de viaje, pasajeros, cabina, moneda; solo ida sin regreso) — cubre: AC-1 — depende de: T1
- [ ] T9 [testing] Tests de validación: `test_ac1_rechaza_iata_invalido`, `test_ac1_rechaza_regreso_anterior_o_igual`, `test_ac1_solo_ida_sin_regreso`, `test_ac1_ida_vuelta_exige_regreso`, `test_ac1_valida_pasajeros_cabina_moneda` — cubre: AC-1 — depende de: T8, T3
- [ ] T10 [data] `repositories.py`: alta de rutas y seguimientos, inserción de snapshots y de uso, consultas por período; sin actualización ni borrado de snapshots — cubre: AC-5, AC-6 — depende de: T7, T8
- [ ] T11 [testing] Tests de persistencia: `test_ac5_precio_es_decimal_sin_float`, `test_ac5_snapshots_append_only`, `test_ac5_no_guarda_json_crudo` — cubre: AC-5 — depende de: T10, T3

## Fase 4 — Proveedor

- [ ] T12 [backend] `providers/base.py`: `FlightPriceProvider` (`max_searches`, `quote`), `FlightQuery`, `FlightQuote` (con `searches_used`) y errores tipados (clave ausente, timeout, HTTP, JSON inválido, sin precio) — cubre: AC-2, AC-3 — depende de: T1, T5
- [ ] T13 [testing] Fixtures simuladas en `tests/fixtures/`, hechas a mano con la estructura confirmada en T5: solo ida, ida y vuelta con opciones desordenadas y algunas sin precio, respuesta vacía, sin campos opcionales y con error — cubre: AC-2, AC-9 — depende de: T5
- [ ] T14 [backend] `providers/serpapi.py`: parámetros, `httpx`, normalización, mínimo entre `best_flights` y `other_flights`, falla ante clave ausente antes de la llamada HTTP, mensajes sin la clave — cubre: AC-2, AC-6, AC-9 — depende de: T12, T13
- [ ] T15 [testing] Tests del proveedor: `test_ac2_normaliza_fixture_valida`, `test_ac2_sin_clave_falla_antes_de_http`, `test_ac2_clave_ausente_de_errores_y_logs`, `test_ac6_timeout`, `test_ac6_http_error`, `test_ac6_json_invalido`, `test_ac6_respuesta_sin_precio`, `test_ac9_minimo_independiente_del_orden`, `test_ac9_ignora_opciones_sin_precio`, `test_ac9_etiqueta_precio_minimo_entre_opciones` — cubre: AC-2, AC-6, AC-9 — depende de: T14, T3

## Fase 5 — Cuota y servicio

- [ ] T16 [backend] `services/quota.py`: inicio del período según `SERPAPI_RENEWAL_DAY` (UTC), conteo de búsquedas `ok` y verificación de presupuesto para el máximo de la operación — cubre: AC-4, AC-10 — depende de: T2, T10
- [ ] T17 [testing] Tests de cuota: `test_ac10_periodo_inicia_en_dia_de_renovacion`, `test_ac10_busquedas_previas_no_cuentan`, `test_ac4_exige_presupuesto_para_el_maximo_de_la_operacion`, `test_ac4_bloquea_al_llegar_al_limite` — cubre: AC-4, AC-10 — depende de: T16, T3
- [ ] T18 [backend] `services/collection.py`: `refresh_watch(watch_id)` con lock del proceso; verifica presupuesto, consulta, guarda el snapshot, registra cada búsqueda en `api_usage`, sin reintentos — cubre: AC-3, AC-4, AC-5, AC-6, AC-7 — depende de: T12, T16, T10
- [ ] T19 [testing] Tests del servicio con proveedor falso: `test_ac2_servicio_usa_proveedor_falso`, `test_ac3_solo_ida_una_busqueda`, `test_ac3_ida_vuelta_maximo_dos_busquedas`, `test_ac4_registra_quota_exceeded`, `test_ac5_snapshot_con_campos_requeridos`, `test_ac5_campos_opcionales_none_si_faltan`, `test_ac6_cuota_agotada`, `test_ac7_una_actualizacion_un_seguimiento`, `test_ac7_sin_reintentos_automaticos` — cubre: AC-2, AC-3, AC-4, AC-5, AC-6, AC-7 — depende de: T18, T3

## Fase 6 — Cierre

- [ ] T20 [testing] Tests de arquitectura: `test_ac2_no_importa_serpapi_fuera_de_providers` (inspecciona imports y nombres) y `test_ac7_sin_scheduler` — cubre: AC-2, AC-7 — depende de: T14, T18
- [ ] T21 [testing] Ejecutar la suite completa con `pytest`, verificar que no quedan claves, datos reales de la API ni `.env` en el repo, y alinear spec, plan y tareas con lo realmente hecho — cubre: AC-8 — depende de: T19, T20

## Cobertura de AC en tareas de tests

| AC | Tareas de tests |
|---|---|
| AC-1 | T9 |
| AC-2 | T15, T19, T20 |
| AC-3 | T19 |
| AC-4 | T17, T19 |
| AC-5 | T11, T19 |
| AC-6 | T15, T19 |
| AC-7 | T19, T20 |
| AC-8 | T3, T21 |
| AC-9 | T15 |
| AC-10 | T4, T17 |
