---
description: Define una funcionalidad (qué, por qué, criterios de aceptación) y crea su spec
argument-hint: <nombre-de-la-funcionalidad>
---

Crea la especificación de: $ARGUMENTS

1. Lee `.ai/project-context.md`. Si no hay argumento, pregúntame qué funcionalidad especificar.
2. Calcula el siguiente número libre `NNN` mirando `specs/` y crea `specs/NNN-<slug>/spec.md`.
3. Escribe `.ai/current` con el nombre de la carpeta (ej. `001-recoleccion-precios`).
4. Usa esta plantilla:

```
# NNN — <título>

## Objetivo
Qué problema resuelve y para quién, en 2-3 líneas.

## Alcance
- Incluye: ...

## Fuera de alcance
- ...

## Casos de uso
1. ...

## Criterios de aceptación
- AC-1: ... (comprobable con un test)
- AC-2: ...

## Restricciones
Reglas de AGENTS.md que aplican (cuota, proveedor intercambiable, sin datos inventados, etc.).

## Preguntas abiertas
- [PREGUNTA] ...
```

5. Cada AC debe poder verificarse con un test automático. Todo lo ambiguo va como `[PREGUNTA]`, no como suposición.
6. No escribas plan ni código. Resume la spec en 3-5 líneas y detente para mi aprobación.
