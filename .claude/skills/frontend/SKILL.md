---
name: frontend
description: Interfaz React + TypeScript del tablero de vuelos: selector de ruta y gráficos de precio con Recharts. Usar para tareas de dominio frontend.
---

# Skill: frontend

## Qué leer de `.ai/project-context.md`
Solo las secciones: **Stack**, **Endpoints previstos**, **Estándares**.

## Reglas del dominio
- React + TypeScript estricto + Vite. Gráficos con Recharts.
- Toda llamada al backend pasa por `src/api/` (un cliente tipado); los componentes no usan `fetch` directo.
- Pantalla base: selector de ruta, gráfico de precio vs. tiempo, precio mínimo histórico, último precio y nivel (bajo / normal / alto).
- Muestra siempre estados de carga, error y "sin datos todavía". Nunca muestres datos de relleno como si fueran reales.
- Indica la fecha de la última actualización y la moneda en cada precio.
- Accesible y legible: etiquetas en ejes, no depender solo del color para distinguir series.
- Para decisiones de diseño visual, apóyate en la skill `frontend-design`; para gráficos, en `dataviz` si está disponible.
- Sin claves ni URLs de SerpApi en el frontend.

## Antes de terminar una tarea
- La app compila sin errores de tipos.
- Probada con datos simulados del backend o con una respuesta de ejemplo.
