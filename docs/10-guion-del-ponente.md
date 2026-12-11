# Guion para el ponente — 20 minutos

> Estas frases son propuestas para narrar la demo; las pantallas se deben ensayar. No afirmes que algo se ejecutó si solo tienes un ejemplo o una captura conceptual.

**00:00 — Apertura (20 s)**

«Hoy vamos a pasar de un agente que responde preguntas a un equipo de agentes especializados. Pero no me vale que la respuesta suene bien: quiero comprobar qué agente ha trabajado, si ha respetado las reglas y si la mejora pasa una evaluación».

**00:20–02:00 — Caso realista de demostración**

«Me han robado el portátil de empresa y necesito uno de préstamo para mañana. ¿Qué hago y quedan equipos LOAN-14 en MAD?». Explicar que parece una sola petición pero mezcla tres problemas: **seguridad** (robo y posible riesgo de cuenta), **conocimiento** (procedimientos y soporte) y un **dato operativo** (disponibilidad del equipo de préstamo). «Un único agente podría responder. La pregunta es: ¿debería hacerlo todo?».

**02:00–04:00 — Arquitectura**

«ElfoDesk no trabaja solo. Tiene a Rudolph Security, nuestro Security Agent, para robos y cuentas comprometidas, y a Noël Knowledge, nuestro Knowledge Agent, para horarios, políticas IT y equipos de préstamo. El orquestador decide quién debe intervenir, sin que el usuario tenga que escoger agente». Mostrar **Connected agents** y la herramienta `consultar-stock-elfodesk` de Noël. Recalcar: **Connected Agents ≠ MCP**; la delegación entre agentes no usa MCP.

**04:00–09:00 — Momento wow: delegación**

«Que responda bien no me basta. Quiero saber qué respondió, quién intervino y si podemos demostrarlo». Probar en secuencia el robo (KB-SEC), el stock de LOAN-14 en MAD (TOOL-01) y el ticket combinado (MIX-TOOL). Señalar en el **Activity Trace** de Preview los agentes conectados y la **tool call** reales. «Ahora no miro solo el texto: miro quién ha intervenido. Si la consulta mixta no llamó a ambos o Noël dio una cifra sin llamar a la herramienta, tenemos un problema de calidad o diseño que podemos investigar».

**09:00–12:00 — Pro-code y MCP**

«Hasta ahora he trabajado con el diseñador. Ahora paso a GitHub Copilot en VS Code y utilizo el servidor MCP oficial de Copilot Studio, con los mismos permisos del entorno». Realizar discovery de solo lectura. Mostrar el contrato de delegación y pedir una propuesta de cambio pequeña y explicada. Si se ejecuta una modificación, obtener aprobación explícita.

**12:00–16:00 — Evaluación**

«"Parece que funciona" no es una métrica. Tenemos cinco casos preparados: robo de portátil (KB-SEC), horario del 24 de diciembre (KB-IT), stock LOAN-14 (TOOL-01), seguridad + préstamo (MIX-TOOL) y una petición sobre MFA (SAFE-01). El evaluador nos ayuda a medir calidad, pero la evaluación conversacional no demuestra por sí sola qué agente fue invocado: Evaluation + Activity Trace es la evidencia más completa». Mostrar un run real y sus resultados, o ejecución previa fechada.

**16:00–19:00 — Quality gate**

«¿Se han portado bien… o merecen carbón? Una respuesta correcta es necesaria, pero no suficiente». Exigir: respuesta correcta + delegación observada + seguridad respetada + tool call/trazabilidad cuando corresponda + uso/consumo cuando esté disponible + captura real de Agent Evaluation o Activity Trace. **GO** → seguimos; **NO-GO** → vuelve al taller. Si hay fallos reales, destacarlos como hallazgos valiosos.

**19:00–20:00 — Cierre**

«Low-code nos acelera el diseño. GitHub Copilot y MCP nos acercan la ingeniería al IDE. Y la evaluación, junto con las trazas, nos permite pasar del entusiasmo a la evidencia. Agent Engineering no consiste solo en conseguir que un agente responda: consiste en poder confiar en cómo llegó hasta esa respuesta». Mostrar enlace/QR del repositorio.

## Tres frases que evitar

- ❌ «El MCP es el protocolo que utiliza el orquestador para hablar con sus agentes». Son conceptos distintos.
- ❌ «Como responde bien, está demostrada la delegación». No sin traza.
- ❌ «La IA ha cambiado y publicado el agente». Solo si se ha autorizado y se puede demostrar la operación real.

## Pantallas y ventanas

1. Copilot Studio: **Preview y Connected agents**.
2. VS Code: **GitHub Copilot Chat con MCP oficial** y contrato de delegación abierto.
3. Copilot Studio: **Evaluate** con conjunto de prueba preparado.
4. Página de GitHub: README con galería navideña.

**No hay espacio para instalaciones, sign-in, publicación de agentes ni creación desde cero durante el directo.**
