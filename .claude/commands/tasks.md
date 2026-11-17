---
description: Lista de tareas ordenada y verificable a partir del plan
---

Descompón el plan de la spec activa en tareas.

1. Lee `.ai/current`, `specs/<activa>/spec.md` y `plan.md`.
2. Escribe `specs/<activa>/tasks.md` con este formato por tarea:

```
- [ ] T1 [data] Crear modelos y migración inicial — cubre: AC-1 — depende de: —
- [ ] T2 [backend] Implementar interfaz FlightPriceProvider — cubre: AC-1 — depende de: T1
```

3. Dominio entre corchetes: `backend`, `data`, `frontend` o `testing`.
4. Cada tarea es pequeña (revisable en un solo cambio) e indica qué AC cubre y de qué depende.
5. Ordena por dependencias. Cada AC debe aparecer en al menos una tarea de tests.
6. No escribas código. Muestra la lista y detente para mi aprobación.
