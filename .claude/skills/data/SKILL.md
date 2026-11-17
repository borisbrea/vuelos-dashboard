---
name: data
description: Modelos, base de datos SQLite, repositorios e historial de precios del tablero de vuelos. Usar para tareas de dominio data.
---

# Skill: data

## Qué leer de `.ai/project-context.md`
Solo las secciones: **Modelo de datos**, **Stack**, **Estándares**.

## Reglas del dominio
- SQLAlchemy 2 con modelos tipados; acceso a datos solo a través de repositorios (nada de consultas sueltas en la API o los servicios).
- Tablas base: `routes`, `watches`, `price_snapshots`, `api_usage`. Cambios al esquema se anotan en `plan.md` y en `docs/decisions.md`.
- `price_snapshots` es de solo agregar: no se actualizan ni se borran filas de historial. Cada fila guarda `fetched_at` en UTC.
- Guarda `provider` y `raw_json` en cada snapshot para poder auditar y migrar de proveedor.
- Precio como decimal/entero en centavos, nunca float. Moneda explícita en cada fila.
- Índices en `(watch_id, fetched_at)` para consultar el historial de un gráfico.
- Los tests de datos usan SQLite en memoria; nunca el archivo real.
- No se guardan datos de prueba o inventados en la base real.

## Antes de terminar una tarea
- El esquema se crea desde cero sin errores.
- Los repositorios tienen tests de lectura y escritura.
