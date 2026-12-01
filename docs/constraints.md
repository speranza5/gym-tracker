# Restricciones del piloto

Fecha: 2026-12-01. Índice de trazabilidad E02. Las reglas canónicas G01–G12 están en [la constitución](../.specify/memory/constitution.md); esta tabla conserva fuentes y comprobaciones. Las fuentes se refieren a rutas de este repo.

| ID | Regla / tipo | Motivo y alcance | Fuente | Verificación |
|---|---|---|---|---|
| G01 | Regla canónica en constitución (G01) | Consistencia del frontend | AGENTS.md, package.json | Diff sin migración a TS ni librería nueva por ceremonia |
| G02 | Regla canónica en constitución (G02) | Consistencia visual y motion | AGENTS.md, src/index.css, ADR #20 | Diff reutiliza tokens y respeta reduced-motion |
| G03 | Regla canónica en constitución (G03) | Evitar reglas duplicadas | CONTRIBUTING_AI.md, src/domain/routine.js | UI sin Supabase; validación de rutina en dominio; Zod permitido |
| G04 | Regla canónica en constitución (G04) | Clientes externos | AGENTS.md, docs/api.md | Revisar DTO y semántica; cambio incompatible requiere nueva versión |
| G05 | Regla canónica en constitución (G05) | Autorización | AGENTS.md, netlify/functions/_lib | Sin secretos cliente/VITE; no publicar valores en docs/logs |
| G06 | Regla canónica en constitución (G06) | Experiencia acordada | ADR #16, src/App.jsx | Sin sesión solo Landing/Login; no reintroducir modo invitado |
| G07 | Regla canónica en constitución (G07) | Evitar cambio de datos incidental | ADR #2/#3, useWorkoutData.js | Sin cambios de persistencia en CELL-001; resolver X06 por separado antes de intervenir en migración/sesiones |
| G08 | Regla canónica en constitución (G08) | Identidad no devuelve API key; resolución requiere secreto | AGENTS.md, mcp-identity.js y mcp-api-key.js | Revisar respuesta/auth/CORS si se toca esa superficie |
| G09 | Regla canónica en constitución (G09) | Convención del proyecto | AGENTS.md | Texto visible y nombre accesible en español |
| G10 | Regla canónica en constitución (G10) | No confundir presencia de tests con éxito | package.json, routine.test.js | Registrar comandos/resultados y lo no ejecutado |
| G11 | Regla canónica en constitución (G11) | Evitar entrega accidental | docs/handoff.md | Confirmar dashboard antes de merge; usar rama/PR mientras tanto |
| G12 | Regla canónica en constitución (G12) | Preservar decisiones deliberadas | CONTRIBUTING_AI.md | Análisis previo; el tweak no habilita rediseño |

No adoptar del segundo tracker TypeScript, reglas FIFO/TIR ni su esquema de datos. No convertir recomendaciones de modelos o presupuestos en capacidades verificadas del cliente.
