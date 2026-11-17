---
description: Corrección mínima de un bug (con --trace deja registro en specs/bugs/)
argument-hint: <descripción del bug> [--trace]
---

Corrige este bug con el cambio más pequeño posible: $ARGUMENTS

1. Reproduce o localiza la causa antes de cambiar nada. Si no puedes reproducirlo, dilo.
2. Escribe primero un test que falle y demuestre el bug (sin llamadas reales a SerpApi).
3. Aplica el arreglo mínimo. No refactorices ni cambies comportamiento no relacionado.
4. Ejecuta toda la suite de tests.
5. Si los argumentos incluyen `--trace`, crea `specs/bugs/<slug>.md` con: síntoma, causa, arreglo, test que lo cubre y AC afectado (si aplica).
6. Si el bug revela que la spec estaba mal, corrige la spec primero y avísame.
7. Resume en 2-3 líneas y detente.
