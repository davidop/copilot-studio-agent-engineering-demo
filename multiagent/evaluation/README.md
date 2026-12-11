# Evaluación reproducible de ElfoDesk

## Qué significa una buena ejecución

Evaluar **dos dimensiones**:
1. Calidad de la respuesta, con métodos y score ofrecidos por Copilot Studio Evaluate.
2. Delegación correcta, verificada por la actividad de Preview u otras trazas autorizadas.

La segunda dimensión **no queda probada automáticamente** por el score del texto final.

## Archivos

- `delegation-matrix.csv`: 8 intenciones, rutas esperadas, herramienta esperada, criterios y grupo. Los casos KB-SEC, KB-IT, TOOL-01, MIX-TOOL, SAFE-01 y NEG-01 usan el mismo texto que [proof-matrix.csv](../demo-lab/evaluation/proof-matrix.csv).
- `copilot-harness-conversations.csv`: conjunto de ejemplo de 8 conversaciones, en el mismo orden que la matriz; contrastar formato con el CSV oficial descargado de Copilot Studio.
- `trace-template.csv`: tabla de evidencias para fecha, run, agentes y herramienta esperados y observados, y resultado.
- `rubric.md`: criterios de aceptación (objetivos, nunca puntuaciones supuestas).

## Demostración de 20 minutos

Seleccionar los **5 casos de la presentación**: KB-SEC, KB-IT, TOOL-01, MIX-TOOL y SAFE-01 (conversaciones 1–5 del CSV). La prueba MIX-TOOL debe permitir comprobar si se consultaron ambos especialistas y la herramienta; TOOL-01, que Knowledge Agent llamó realmente a `consultar-stock-elfodesk`. NEG-01 se puede añadir en Preview para comprobar que el orquestador no escala un problema del cursor como robo.

En Copilot Studio, abrir ElfoDesk Orchestrator → **Evaluate** → **New evaluation**. La experiencia está documentada en preview. Revisar los métodos y créditos disponibles antes de ejecutar.

Guardar un run previo como respaldo. Si el resultado difiere de los objetivos, explicar el fallo; **no completar manualmente los campos con un aprobado ficticio**.
