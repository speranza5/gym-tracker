# CELL-001 — Exponer el progreso diario a tecnologías de asistencia

```yaml
id: CELL-001
mode: tweak
product_stage: mantenimiento de la experiencia existente (etapas 1–17)
roadmap_stage: null
status: ready
next_role: developer
risk: low
spec_version: 1
implementation_ref: null
blocked_by: []
```

## Problema y alcance

ProgressBar muestra un porcentaje visual y textual, pero el track no expone semántica de progressbar ni valor programático. Seleccionado como mejora local de accesibilidad, sin afirmar una incidencia reproducida con lector de pantalla. No inicia una etapa nueva del roadmap.

## Aceptación

1. La barra se identifica como `progressbar` con nombre accesible en español (por ejemplo, «Progreso de la rutina diaria»).
2. Expone mínimo 0, máximo 100 y valor actual coherente con el porcentaje mostrado para 0, un valor intermedio y 100.
3. Al marcar/desmarcar ejercicios se actualiza el valor; no agregar anuncios repetitivos ni mover foco automáticamente.
4. Texto, botones de reinicio/registro, ancho y animación conservan su comportamiento; controles quedan fuera del nodo progressbar.
5. Sin dependencias nuevas, cambios de datos, auth, API ni CSS salvo necesidad demostrada.

## Entrada mínima y plan

Leer este ticket, G01/G02/G03/G09/G10 y src/components/ProgressBar.jsx. Consultar el cálculo de percent en App.jsx solo para confirmar el contrato. No cargar todo el roadmap, MCP o historial de decisiones.

Implementar atributos semánticos en el track existente. No agregar una segunda barra ni duplicar el porcentaje en estado React. Si el contrato del porcentaje no cumple 0–100, registrar evidencia y revisar alcance antes de cambiar lógica.

## Verificación al ejecutar E03

- `npm test`, `npm run lint`, `npm run build` con dependencias del lockfile.
- Inspeccionar árbol de accesibilidad en 0/intermedio/100 y al cambiar progreso; contrastarlo con texto y ancho.
- Comprobar botones y reduced-motion, sin interacción con cuentas/datos productivos. Usar entorno local con datos sintéticos; si no puede montarse, registrar la verificación manual pendiente y no marcar aceptación completa.
- No exigir framework de tests de UI para un cambio de atributos; automatizar si el entorno existente ya permite una comprobación útil.

## Estado y evidencia

2026-12-01: preparado por inspección de ProgressBar.jsx en base 552c5da. No implementado ni probado. E02 pendiente. Sin tokens de ejecución disponibles: no inventar ceros en métricas. El coordinador puede ejecutar o delegar con este contrato; revisión proporcional, sin ronda PM/Tech Lead obligatoria.

2026-12-01, cierre E02: core y developer detectados en sesión nueva; listo para ejecución E03. El modelo Dev aún no fue ejecutado.
