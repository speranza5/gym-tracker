# Restricciones del piloto

Fecha: 2026-12-01. Inventario E01; al adoptar Spec Kit, enlazar las reglas canónicas de su constitución evitando duplicarlas. Las fuentes se refieren a rutas de este repo.

| ID | Regla / tipo | Motivo y alcance | Fuente | Verificación |
|---|---|---|---|---|
| G01 | JS plano + JSDoc; obligatoria | Consistencia del frontend | AGENTS.md, package.json | Diff sin migración a TS ni librería nueva por ceremonia |
| G02 | CSS plano y tokens existentes; obligatoria | Consistencia visual y motion | AGENTS.md, src/index.css, ADR #20 | Diff reutiliza tokens y respeta reduced-motion |
| G03 | Separar UI, hooks, dominio y transporte; obligatoria | Evitar reglas duplicadas | CONTRIBUTING_AI.md, src/domain/routine.js | UI sin Supabase; validación de rutina en dominio; Zod permitido |
| G04 | Mantener contrato público v1; obligatoria | Clientes externos | AGENTS.md, docs/api.md | Revisar DTO y semántica; cambio incompatible requiere nueva versión |
| G05 | No exponer service role ni secreto MCP; obligatoria | Autorización | AGENTS.md, netlify/functions/_lib | Sin secretos cliente/VITE; no publicar valores en docs/logs |
| G06 | Login requerido; obligatoria | Experiencia acordada | ADR #16, src/App.jsx | Sin sesión solo Landing/Login; no reintroducir modo invitado |
| G07 | Preservar cache local/sync existente en este piloto; obligatoria de alcance | Evitar cambio de datos incidental | ADR #2/#3, useWorkoutData.js | Sin cambios de persistencia en CELL-001; resolver X06 por separado antes de intervenir en migración/sesiones |
| G08 | Mantener aislamiento de endpoints internos; obligatoria | Identidad no devuelve API key; resolución requiere secreto | AGENTS.md, mcp-identity.js y mcp-api-key.js | Revisar respuesta/auth/CORS si se toca esa superficie |
| G09 | Español en UI/docs; obligatoria | Convención del proyecto | AGENTS.md | Texto visible y nombre accesible en español |
| G10 | Validación proporcional con evidencia; obligatoria | No confundir presencia de tests con éxito | package.json, routine.test.js | Registrar comandos/resultados y lo no ejecutado |
| G11 | Push a main despliega; supuesto operativo conservador | Evitar entrega accidental | docs/handoff.md | Confirmar dashboard antes de merge; usar rama/PR mientras tanto |
| G12 | Cambios estructurales requieren alternativas; obligatoria | Preservar decisiones deliberadas | CONTRIBUTING_AI.md | Análisis previo; el tweak no habilita rediseño |

No adoptar del segundo tracker TypeScript, reglas FIFO/TIR ni su esquema de datos. No convertir recomendaciones de modelos o presupuestos en capacidades verificadas del cliente.
