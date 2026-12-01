# Gym Tracker Constitution

## Core Principles

### I. Stack y experiencia consistentes (G01, G02, G09)

Usar JavaScript plano y JSDoc cuando aporte claridad. Mantener CSS plano y tokens existentes,
incluidos motion y reduced-motion. UI y documentación en español. No agregar dependencias
ni migrar a TypeScript para resolver cambios locales. Fuentes: AGENTS y ADR #20.

### II. Dominio separado del transporte (G03)

La UI no accede a Supabase ni define validación de rutina. Hooks orquestan, dominio valida
con funciones puras y utils/Functions transportan. Zod está permitido; pureza no significa
ausencia de librerías. routine.js es la definición compartida de rutina válida. Fuentes: ADR #10/#11.

### III. Contratos y secretos protegidos (G04, G05, G08)

Preservar DTO y semántica pública v1; cambios incompatibles requieren nueva versión.
No exponer service role ni secreto MCP en cliente, prefijos VITE, documentación o logs.
La identidad MCP no entrega API keys; mantener la autorización y CORS de endpoints internos.
Fuentes: docs/api.md y ADR #13.

### IV. Sesión y persistencia con alcance explícito (G06, G07)

El acceso a la app requiere login; Landing/Login son públicos (ADR #16 sustituye #1).
Mantener cache local y sync existentes en tareas que no cambien persistencia. No reintroducir
modo invitado. X06 describe una discrepancia real entre ADR y hook: resolverla en una tarea
específica antes de intervenir en migración o sesiones; no asumir aislamiento verificado.

### V. Evidencia y simplicidad (G10, G12)

Definir aceptación antes de implementar; no modificarla para acomodar código. Ejecutar las
verificaciones relevantes y distinguir resultados aprobados, fallidos y no ejecutados.
Cambios estructurales requieren alternativas y motivos. No exigir tests redundantes ni
el ciclo completo de agentes para un tweak inequívoco. Fuentes: CONTRIBUTING_AI y package.json.

## Restricciones operativas

G11: el handoff documenta deploy por push a main; tratarlo como supuesto conservador hasta
comprobar configuración. Usar rama/PR y confirmar entorno antes de mergear/desplegar.
Las instrucciones de roles no conceden permisos técnicos. No copiar reglas financieras de CEDEAR.

## Flujo proporcional

El índice docs/cell-status.md indica modo, etapa y siguiente tarea. Fundacional: preguntas,
ICP y evidencia; roadmap: spec, plan y tareas; tweak: ticket breve; bug: reproducción,
corrección y prevención. Extensiones opt-in, solo cuando aporten. Cada pase incluye tarea,
versión, archivos, constraints aplicables, aceptación y evidencia esperada. Tras dos intentos
equivalentes fallidos, escalar con diagnóstico; evitar bucles y lectura completa del historial.

## Governance

Primera adopción en esta rama: 2026-12-01, versión 1.0.0. Cambios a reglas requieren motivo,
fuentes, revisión del impacto y actualización de referencias. Usar MAJOR para incompatibilidades,
MINOR para reglas nuevas y PATCH para aclaraciones. Revisar cumplimiento de las reglas aplicables
en cada entrega. Instrucciones de sistema/usuario prevalecen. Ante contradicción con ADR/código,
registrar evidencia y decidir explícitamente; no resolver por antigüedad del documento.
Conservar docs/constraints.md como índice de fuentes y verificaciones, sin repetir reglas.

**Version**: 1.0.0 | **Ratified**: 2026-12-01 | **Last Amended**: 2026-12-01
