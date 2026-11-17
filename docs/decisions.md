# Decisiones técnicas

Formato: `AAAA-MM-DD — decisión — motivo`

- 2026-11-17 — Usar SerpApi (google_flights) como primer proveedor — Amadeus Self-Service cerró el 17/07/2026 y Kiwi Tequila es solo por invitación; SerpApi tiene plan gratuito y no requiere aprobación.
- 2026-11-17 — Proveedor detrás de la interfaz FlightPriceProvider — es un servicio de extracción de datos y puede cambiar o fallar; debe poder reemplazarse.
