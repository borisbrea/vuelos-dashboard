---
description: Estado del flujo: etapa, tareas y próximo paso
---

Muestra un resumen corto del estado del proyecto. No modifiques archivos.

1. Lee `.ai/current`. Si no existe, indica que no hay spec activa y sugiere `/spec`.
2. En `specs/<activa>/` detecta qué existe: spec.md, plan.md, tasks.md.
3. Si hay tasks.md, cuenta tareas hechas y pendientes, y nombra la siguiente ejecutable.
4. Lista las `[PREGUNTA]` abiertas en la spec.
5. Responde en este formato:

```
Spec activa: <nombre>
Etapa: spec | plan | tasks | implement | review
Tareas: X/Y hechas — siguiente: T<n> <título>
Preguntas abiertas: <n>
Próximo paso: <comando sugerido>
```
