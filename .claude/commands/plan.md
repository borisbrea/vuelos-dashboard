---
description: Plan técnico de la spec activa (decisiones, archivos, riesgos)
---

Genera el plan técnico de la spec activa.

1. Lee `.ai/current` y `specs/<activa>/spec.md`. Si hay `[PREGUNTA]` sin resolver, pregúntamelas antes de seguir.
2. Lee `.ai/project-context.md` (Stack, Arquitectura, Modelo de datos, Integraciones).
3. Escribe `specs/<activa>/plan.md` con:
   - Enfoque técnico y alternativas descartadas (una línea cada una).
   - Archivos a crear o modificar, por dominio (backend, data, frontend, testing).
   - Cambios al modelo de datos, si los hay.
   - Cómo se cubre cada AC (qué test lo verifica).
   - Riesgos: cuota de API, fallos del proveedor, acoplamiento.
4. Verifica que el plan respete las reglas inamovibles de AGENTS.md; si alguna choca, dilo explícitamente.
5. Registra en `docs/decisions.md` las decisiones relevantes.
6. No escribas código. Resume y detente para mi aprobación.
