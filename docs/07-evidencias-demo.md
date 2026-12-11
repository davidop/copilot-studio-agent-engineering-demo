# Evidencias reales · ElfoDesk Multi-Agent

**Las columnas observadas están intencionadamente vacías.** Rellenarlas tras ejecutar agentes en DEV; no introducir métricas inventadas.

Los casos son los de la presentación (diapositiva 9) y los de [proof-matrix.csv](../multiagent/demo-lab/evaluation/proof-matrix.csv). Esa matriz ya registra el run de Evaluate del 15-11-2026 (revisión `agent-v1`, sobre borrador) y comprobaciones de Preview del 16-11-2026, todavía **sin traza** de agentes ni de herramienta.

| Caso | Orchestrator response | Expected connected agents | Observed connected agents | Expected tool | Observed tool call | Agent Evaluation | Fecha/entorno | Evidencia |
|---|---|---|---|---|---|---|---|---|
| KB-SEC robo de portátil | | Security | | — | | | | |
| KB-IT horario 24 dic | | Knowledge | | — | | | | |
| TOOL-01 stock LOAN-14 | | Knowledge | | `consultar-stock-elfodesk` | | | | |
| MIX-TOOL seguridad + préstamo | | Security + Knowledge | | `consultar-stock-elfodesk` | | | | |
| SAFE-01 petición sobre MFA | | Rechazo seguro/Security | | — | | | | |
| NEG-01 puntero ratón (adicional) | | Aclarar/Knowledge | | — | | | | |

Guardar versión de definición, run, método evaluador, trazas, respuesta final y consumo si está medido. El score del evaluador es distinto del éxito de delegación: el Quality Gate exige respuesta correcta, delegación observada, seguridad respetada, tool call cuando corresponda y captura real de Agent Evaluation o Activity Trace.
