---
description: Ejecuta las tareas pendientes de la spec activa
argument-hint: [dominio: backend | data | frontend | testing]
---

Implementa tareas de la spec activa. Dominio pedido: $ARGUMENTS (si está vacío, la siguiente tarea pendiente cuyas dependencias estén cumplidas).

1. Lee `.ai/current` y `specs/<activa>/tasks.md`. Si falta spec, plan o tareas aprobadas, detente y dime qué comando falta.
2. Carga solo la skill del dominio de la tarea (`.claude/skills/<dominio>/SKILL.md`).
3. Implementa tarea por tarea, en orden. Por cada una:
   - Escribe o actualiza los tests que cubren sus AC (nombre `test_ac<N>_...`).
   - Ejecuta los tests. No marques la tarea como hecha si fallan.
   - Marca la casilla `[x]` en `tasks.md`.
4. Respeta las reglas inamovibles de AGENTS.md. Nunca hagas llamadas reales a SerpApi.
5. Si la spec resulta incorrecta o incompleta, detente: corrige la spec primero, avísame y luego sigue.
6. Al terminar el lote, resume qué se hizo (2-3 líneas), qué falta, y detente.
