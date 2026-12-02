# Decisiones técnicas

Formato: `AAAA-MM-DD — decisión — motivo`

- 2026-11-17 — Usar SerpApi (google_flights) como primer proveedor — Amadeus Self-Service cerró el 17/07/2026 y Kiwi Tequila es solo por invitación; SerpApi tiene plan gratuito y no requiere aprobación.
- 2026-11-17 — Proveedor detrás de la interfaz FlightPriceProvider — es un servicio de extracción de datos y puede cambiar o fallar; debe poder reemplazarse.
- 2026-12-01 — Dependencias del backend para la spec 001: sqlalchemy, pydantic, httpx, pytest — ya previstas en el stack; sin librerías extra.
- 2026-12-01 — Bloquear la red en tests con una fixture autouse propia, sin pytest-socket — evita una dependencia para algo de pocas líneas (AC-8).
- 2026-12-01 — Precio como Decimal guardado como texto en SQLite — el tipo Numeric devolvería float sobre SQLite (AC-5).
- 2026-12-01 — api_usage registra cada búsqueda y solo las `ok` cuentan para el límite — SerpApi no cuenta las búsquedas fallidas ni las de caché.
- 2026-12-01 — El proveedor expone max_searches() y la cotización informa searches_used — el servicio verifica presupuesto sin conocer SerpApi (AC-2, AC-4).
- 2026-12-01 — Una búsqueda real autorizada (T0) para confirmar si el price inicial de ida y vuelta es el total — la documentación de SerpApi no lo especifica.
