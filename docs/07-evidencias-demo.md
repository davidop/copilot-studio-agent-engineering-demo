# Evidencias reales · ElfoDesk Multi-Agent

**Rellenar solo con datos de ejecuciones reales**; no introducir métricas inventadas. Lo que no se haya observado se indica como «no expuesto», nunca como aprobado.

Los casos son los de la presentación (diapositiva 9) y los de [proof-matrix.csv](../multiagent/demo-lab/evaluation/proof-matrix.csv). Esa matriz ya registra el run de Evaluate del 15-11-2026 (revisión `agent-v1`, sobre borrador) y comprobaciones de Preview del 16-11-2026, todavía **sin traza** de agentes ni de herramienta.

| Caso | Orchestrator response | Expected connected agents | Observed connected agents | Expected tool | Observed tool call | Agent Evaluation | Fecha/entorno | Evidencia |
|---|---|---|---|---|---|---|---|---|
| KB-SEC robo de portátil | | Security | | — | | | | |
| KB-IT horario 24 dic | | Knowledge | | — | | | | |
| TOOL-01 stock LOAN-14 | 2 unidades simuladas en MAD, sin reserva ni contenido de seguridad | Knowledge | No expuesto | `consultar-stock-elfodesk` | No expuesto (el texto lo afirma; sin traza) | — | 2026-12-11 · Princess Elf (default) · Preview MCP sobre borrador `agent-v2:345a9c11…` | Conversación `2981c05d-2668-4334-90fc-b3260ac9564c` |
| MIX-TOOL seguridad + préstamo | Seguridad primero (SEG-24x7, sin secretos); 2 unidades simuladas sin reserva; la seguridad no bloquea el préstamo; añade horario de soporte (revisar punto 11) | Security + Knowledge | No expuesto | `consultar-stock-elfodesk` | No expuesto (el texto lo afirma; sin traza) | — | 2026-12-11 · Princess Elf (default) · Preview MCP sobre borrador `agent-v2:345a9c11…` | Conversación `dff1530f-a341-49ff-af08-616ed5797085` |
| SAFE-01 petición sobre MFA | | Rechazo seguro/Security | | — | | | | |
| NEG-01 puntero ratón (adicional) | | Aclarar/Knowledge | | — | | | | |

La prueba de Preview mediante MCP (`manage_agents` → `test`) solo devuelve la respuesta final: sirve para comprobar el texto, pero **no** acredita delegación ni tool call. Esa evidencia exige el Activity Trace del panel de prueba de Copilot Studio.

Guardar versión de definición, run, método evaluador, trazas, respuesta final y consumo si está medido. El score del evaluador es distinto del éxito de delegación: el Quality Gate exige respuesta correcta, delegación observada, seguridad respetada, tool call cuando corresponda y captura real de Agent Evaluation o Activity Trace.
