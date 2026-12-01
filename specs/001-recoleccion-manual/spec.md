# 001 — Recolección manual de precios

## Objetivo

Permitir registrar seguimientos de vuelos y consultar manualmente un precio con SerpApi,
guardando snapshots verificables en el historial. El servicio debe limitar el consumo
compartido de cuota y no generar ni conservar precios cuando el proveedor falla.

## Alcance

- Seguimientos con origen y destino, fechas fijas, tipo de viaje, pasajeros, cabina y moneda.
- Origen y destino seleccionados como códigos IATA de aeropuerto.
- Viajes de ida y vuelta y solo ida. Sin búsquedas de fechas flexibles.
- Proveedor detrás de `FlightPriceProvider`; SerpApi solo se implementa en `providers/`.
- Actualización manual de un seguimiento por operación. No hay scheduler en esta etapa.
- Límite interno compartido de 200 búsquedas exitosas por período mensual para la aplicación.
- Un máximo de una consulta de regreso mediante `departure_token` por actualización de ida y vuelta.
- Snapshots normalizados, append-only y con fecha UTC; no guardar la respuesta JSON cruda.
- Tests con fixtures simuladas, sin llamadas de red ni consumo de cuota real.

## Fuera de alcance

- Despliegue en Cloud Run y acceso desde computadoras distintas.
- Autenticación con cuentas Google y selección de base de datos persistente para la nube.
- Actualizaciones automáticas, Cloud Scheduler, alertas y notificaciones.
- Multi-ciudad, fechas flexibles, múltiples candidatos de ida y filtros avanzados.
- Inicio de sesión propio, datos separados por usuario y administración multiusuario.

## Casos de uso

1. Una persona registra un seguimiento de vuelo con ruta, fechas y preferencias básicas.
2. La persona solicita actualizar un seguimiento; el sistema verifica el presupuesto antes
   de consultar al proveedor.
3. Para ida y vuelta, el sistema obtiene opciones de ida y consulta el regreso de un único
   candidato; registra el precio y los datos normalizados disponibles.
4. Si el proveedor falla, la respuesta es inválida o no queda presupuesto suficiente, el
   sistema informa el error y conserva intacto el historial existente.

## Criterios de aceptación

- **AC-1:** Los seguimientos validan códigos IATA, fechas coherentes, tipo de viaje,
  pasajeros, cabina y moneda. Solo ida no requiere fecha de regreso; ida y vuelta sí.
- **AC-2:** Las consultas al proveedor se realizan mediante `FlightPriceProvider`; solo el
  adaptador en `providers/` conoce parámetros, respuestas y credenciales de SerpApi.
- **AC-3:** Una actualización de solo ida realiza como máximo una búsqueda. Una actualización
  de ida y vuelta realiza como máximo una búsqueda inicial y una búsqueda con el token de
  un único candidato de ida.
- **AC-4:** Antes de iniciar la actualización, el sistema confirma que el presupuesto interno
  compartido permite cubrir el máximo de búsquedas de esa operación. Al alcanzar 200 búsquedas
  exitosas en el período configurado, bloquea nuevas consultas y reporta que se agotó el límite.
- **AC-5:** Cada respuesta válida guarda un snapshot append-only con precio en unidades
  decimales seguras (sin `float`), moneda, proveedor y `fetched_at` UTC; guarda aerolínea,
  escalas y nivel de precio cuando el proveedor los devuelve. No guarda JSON crudo.
- **AC-6:** Ante fallo de red, cuota agotada, respuesta inválida o ausencia de precio, no se
  guarda snapshot ni se altera el historial previo; el error queda registrado explícitamente.
- **AC-7:** La actualización es manual y afecta a un solo seguimiento; no se ejecutan
  consultas programadas ni reintentos automáticos.
- **AC-8:** Los tests cubren los criterios de aceptación con nombres que referencian su AC,
  usan almacenamiento aislado y fixtures simuladas, y fallan ante cualquier acceso de red.

## Restricciones

- La primera entrega corre localmente y no permite acceso remoto desde otra computadora.
- El límite de 200 es global para la aplicación y sus dos usuarios; no es una cuota por usuario.
- Las actualizaciones fallidas no se consideran precios y nunca crean datos de relleno.
- La clave de SerpApi solo se obtiene de variables de entorno; no se expone en respuestas,
  frontend ni logs.
- Ninguna llamada real a SerpApi se ejecuta sin autorización explícita.
- La implementación local usa SQLite; antes del despliegue en Cloud Run se debe elegir una
  base persistente y migrar los datos. El filesystem de Cloud Run no se considera persistente.

## Preguntas abiertas

- [PREGUNTA] Para ida y vuelta se propone ordenar la respuesta inicial por precio, seguir
  un único candidato y etiquetar el snapshot como el precio de ese candidato, no como el
  mínimo garantizado de todas las combinaciones posibles. ¿Confirmas esta interpretación?
- [PREGUNTA] ¿El límite de 200 debe reiniciarse por mes calendario UTC o alinearse con la
  fecha de renovación real de la cuenta SerpApi?

## Etapas previstas del MVP

1. **001 — Recolección manual de precios:** inputs validados, proveedor, control de cuota
   y persistencia de snapshots.
2. **002 — API y dashboard local:** gestión de seguimientos, botón manual, estado de carga
   y error, historial y gráfico.
3. **003 — Acceso remoto:** elegir base de datos persistente, migrar SQLite, desplegar en
   Cloud Run y restringir acceso a las cuentas Google autorizadas.

Automatización, alertas, multi-ciudad y cuentas con datos separados quedan para versiones
posteriores. La decisión de usar una cola de trabajos se tomará según la latencia observada
antes de añadir infraestructura adicional.
