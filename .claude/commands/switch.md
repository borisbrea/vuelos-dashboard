---
description: Cambia la spec activa
argument-hint: <carpeta-de-spec>
---

Cambia la spec activa a: $ARGUMENTS

1. Verifica que exista `specs/$ARGUMENTS/`. Si no existe, lista las carpetas disponibles en `specs/` y pregunta cuál.
2. Escribe el nombre de la carpeta en `.ai/current`.
3. Ejecuta el equivalente de `/status` para la nueva spec activa.
