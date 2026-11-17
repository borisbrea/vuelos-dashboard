---
name: backend
description: Trabajo en el backend del tablero de vuelos: API FastAPI, proveedores de precios (SerpApi), servicios y scheduler. Usar para tareas de dominio backend.
---

# Skill: backend

## Qué leer de `.ai/project-context.md`
Solo las secciones: **Stack**, **Arquitectura**, **Integraciones**, **Estándares**.

## Reglas del dominio
- Capas: Scheduler → Servicio → Provider → Repositorio. La API no habla con el provider directamente.
- `FlightPriceProvider` es una interfaz (Protocol/ABC) con un método para buscar precios de una ruta y fechas, que devuelve un modelo propio (no el JSON crudo de SerpApi).
- `SerpApiProvider` es la única clase que conoce parámetros, URL y formato de SerpApi. Antes de implementarla, verifica los parámetros en la documentación oficial.
- Cada consulta real registra una fila en `api_usage`. El servicio frena si se alcanza `SERPAPI_MONTHLY_LIMIT` y lo registra.
- Si el provider falla (red, cuota, respuesta inválida): registra el error y no guardes nada. Nunca rellenes ni estimes precios.
- Configuración solo desde variables de entorno (`core/config.py`). Nunca imprimas la clave en logs.
- Los endpoints validan entrada con Pydantic y devuelven errores HTTP claros.
- Scheduler: una consulta diaria por `watch` activo, respetando la cuota.

## Antes de terminar una tarea
- Tests del dominio en verde (ver skill `testing`).
- Ninguna importación de SerpApi fuera de `providers/`.
