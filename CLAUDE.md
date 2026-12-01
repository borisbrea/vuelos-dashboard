@AGENTS.md

## Resultado de análisis para el MVP (2026-12-01)

- SerpApi publica actualmente un plan gratuito de 250 búsquedas exitosas al mes. El proyecto
  aplicará un límite global interno de 200 búsquedas para ambos usuarios. Las búsquedas
  idénticas pueden reutilizar caché por una hora; no usar `no_cache=true`.
- Una búsqueda de ida y vuelta puede requerir una consulta inicial y otra con
  `departure_token`. El MVP limitará el seguimiento a un solo candidato por actualización;
  no debe presentar ese precio como el mínimo garantizado de todas las combinaciones.
- MVP local: actualización manual de un seguimiento por vez, sin scheduler ni reintentos
  automáticos. Las pruebas usan fixtures y nunca llaman a SerpApi.
- Etapas: (1) proveedor, validación, cuota e historial normalizado; (2) API y dashboard local
  con botón e historial; (3) acceso remoto con Cloud Run, autenticación para las cuentas
  Google autorizadas y una base persistente seleccionada antes de desplegar.
- Cloud Run puede escalar a cero, pero su filesystem es efímero: SQLite es solo para la etapa
  local. La latencia incluirá el arranque en frío y la consulta externa; mantener visible el
  último snapshot y evaluar una cola solo si la latencia observada lo justifica.
- Cualquier automatización futura debe ejecutarse mediante Cloud Scheduler/Cloud Run Job y
  respetar el mismo límite global. La clave de SerpApi siempre permanece en el backend.

La spec activa y sus preguntas abiertas están en
[001-recoleccion-manual](./specs/001-recoleccion-manual/spec.md).

Referencias oficiales: [Google Flights API](https://serpapi.com/google-flights-api),
[precios SerpApi](https://serpapi.com/pricing), [autoscaling de Cloud Run](https://cloud.google.com/run/docs/about-instance-autoscaling),
[filesystem de Cloud Run](https://cloud.google.com/run/docs/container-contract#file_system),
[jobs programados](https://cloud.google.com/run/docs/execute/jobs-on-schedule).
