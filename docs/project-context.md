# Contexto vigente del piloto Gym

Revisión documental: 2026-12-01. Base remota comprobada mediante fetch: `552c5da4d39572baef299359c9ff93ce7fd93dfd`. Rama de trabajo: `codex/product-cell-e01`. Esta revisión no valida producción.

## Producto y etapa

App para importar rutinas, seguir el progreso diario y registrar entrenamiento, con API Open Tracker y servidor MCP separado. Usuario objetivo observado: persona que sigue su rutina y puede crearla mediante Excel o un asistente. No hay investigación de ICP validada en esta revisión: esto es contexto de producto existente, no discovery nuevo.

Roadmap documentado: etapas 1–17 completadas, etapa 18 mobile como visión. Primer trabajo de la célula: mantenimiento de accesibilidad sobre la experiencia existente, no iniciar mobile ni repetir etapa 17. Modo del próximo cambio: tweak.

## Fuentes y entorno

- AGENTS.md, CONTRIBUTING_AI.md, handoff.md: reglas y antecedentes, corregidos en esta rama donde había evidencia suficiente.
- decisions.md: ADR #16 revierte login opcional; #2/#3 cubren almacenamiento/sync; #9 mantiene frontend directo a Supabase; #11 permite Zod; #20 define motion.
- App.jsx: gate `!user` muestra Landing/Login. Hooks: orquestan persistencia y sincronización. Dominio: validación y agregación. Functions: HTTP y auth.
- package.json: React + Vite, JS plano; Node local observado v24.18.0. Versiones de dependencias reproducibles en package-lock.json.
- Comandos disponibles: `npm test`, `npm run lint`, `npm run build`, `npm run dev`; `netlify dev` requiere CLI/entorno adicional.
- Dependencias no instaladas en esta copia. Tests, lint, build y smoke tests no ejecutados en E01, al tratarse de cambios documentales.
- netlify.toml identifica `netlify/functions`. Handoff indica despliegue por push a main. No se comprobó configuración remota, permisos, rollback ni salud de producción.

## Discrepancias y tratamiento

| ID | Hallazgo | Evidencia y resolución |
|---|---|---|
| X01 | Instrucciones dicen que no hay tests | package.json y routine.test.js: corregido; ejecución pendiente |
| X02 | Handoff dice login opcional | App.jsx y ADR #16: corregido a obligatorio; conservar ADR #1 como antecedente sustituido |
| X03 | Guía dice summary/validate futuros | Functions existentes y roadmap etapa 6: corregido |
| X04 | Dominio descrito sin dependencias externas | routine.js importa Zod: interpretar como sin UI/infraestructura, no sin librerías de validación |
| X05 | Carga automática de instrucciones de otro cliente | opencode.json no demuestra carga en Codex: lectura explícita cuando falte contexto |
| X06 | ADR #16 dice datos antiguos no leídos/migrados, pero useWorkoutData lee storage y puede subir datos si no hay rutina remota | Pendiente de decisión funcional y revisión auth/sync. No cambiar este comportamiento en el tweak ni afirmar aislamiento comprobado entre usuarios |
| X07 | Handoff dice tools MCP pendientes, roadmap las marca hechas | Estado del otro repo debe comprobarse en una tarea MCP. Fuera del alcance del primer piloto |
| X08 | Firma de commits específica de Anthropic para todos los agentes | Regla ajustada a atribución veraz, conservando subject inglés y cuerpo con motivos |

X06 queda como discrepancia registrada, no como bug reproducido ni autorización para cambiar persistencia. E01 permite cerrar con incógnitas explícitas que no afecten la tarea elegida.

## Próximo paso y continuidad

Completar E02 siguiendo la guía de product-cell: instalar Spec Kit fijado, integrar constraints sin duplicarlos y verificar continuidad. Luego ejecutar [CELL-001](tasks/CELL-001.md). No ejecutar etapas completas por un pedido genérico de continuación.

Reglas verificables: [constraints.md](constraints.md). Las conversaciones no aportadas y la configuración real de producción no se presuponen disponibles. Confirmar cinco customer questions cuando se haga discovery, sin bloquear este mantenimiento.
