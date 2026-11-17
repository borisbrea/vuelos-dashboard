---
name: testing
description: Tests del tablero de vuelos con pytest: fixtures de respuestas simuladas, trazabilidad con criterios de aceptación y cero gasto de cuota. Usar para tareas de dominio testing.
---

# Skill: testing

## Qué leer de `.ai/project-context.md`
Solo las secciones: **Stack**, **Arquitectura**, **Estándares**.

## Reglas del dominio
- pytest en `backend/tests/`. Cada AC de la spec activa tiene al menos un test nombrado `test_ac<N>_<descripcion>`.
- Los tests NUNCA llaman a SerpApi real. Usa fixtures JSON en `backend/tests/fixtures/` con respuestas simuladas, y un provider falso que implemente `FlightPriceProvider`.
- Si un test intenta acceso a red, debe fallar: bloquea las conexiones salientes en los tests (por ejemplo con un fixture autouse).
- Base de datos de tests: SQLite en memoria, aislada por test.
- Cubre siempre los caminos de fallo: proveedor caído, respuesta inválida, cuota agotada → no se guarda ningún dato.
- Tests pequeños y deterministas: fija la hora (`fetched_at`) en lugar de depender del reloj.
- Frontend: tests de componentes solo si la tarea lo pide; la verificación mínima es que compile y renderice con datos de ejemplo.

## Comandos
- Backend: `pytest` desde `backend/`.
- Frontend (si existe): `npm test` desde `frontend/`.

## Antes de terminar una tarea
- Toda la suite en verde, sin red y sin claves reales.
