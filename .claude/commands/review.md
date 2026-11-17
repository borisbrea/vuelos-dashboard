---
description: Valida la implementación contra los criterios de aceptación (solo lectura)
---

Revisa la implementación de la spec activa. No modifiques código.

1. Lee `.ai/current`, `spec.md`, `plan.md` y `tasks.md`.
2. Ejecuta los tests y reporta el resultado.
3. Para cada AC, indica: test que lo cubre, estado (cumple / no cumple / sin test) y evidencia.
4. Revisa las reglas inamovibles de AGENTS.md:
   - ¿Algo fuera de `providers/` conoce SerpApi?
   - ¿Algún test podría gastar cuota real?
   - ¿Se guarda algún dato inventado o estimado?
   - ¿Hay claves en código, logs o archivos versionados?
   - ¿Cuota controlada y fallos del proveedor registrados?
5. Verifica que spec, plan y tareas coincidan con lo implementado.
6. Entrega una tabla de AC y una lista de hallazgos por severidad (alta / media / baja). Si todo cumple, dilo claramente.
