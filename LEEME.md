# Skills gratis de vravura

4 skills para que tu agente escriba con voz humana, saque tareas de una junta, redacte correos claros y te ayude a ordenar tu espacio de trabajo por carpetas.

## Para quién es

Para quien ya usa Claude o ChatGPT y quiere que su agente haga mejor cuatro trabajos que se repiten: escribir, cerrar juntas, contestar correo y organizar contexto. No necesitas saber programar.

## Qué incluye

| Skill | Qué hace | Primer uso, en una línea |
| ----- | -------- | ------------------------ |
| `escribir-sin-sonar-a-ia` | Escribe o reescribe un texto en español para que se lea como de una persona: ritmo variado, datos concretos y sin muletillas de IA. Trae una lista de referencia en `referencias/`. | «Reescribe este texto para que no suene a IA» y pegas tu borrador. |
| `de-la-junta-a-las-tareas` | Convierte notas o una transcripción de junta en decisiones, tareas con responsable y fecha, preguntas abiertas, lo confirmado frente a lo inferido y un borrador de seguimiento. No envía nada. | «Saca las tareas de esta junta» y pegas las notas. |
| `icm-architect` | Diseña tu workspace por carpetas para que tu agente trabaje con el contexto correcto en cada tarea. Está en inglés, tal como la publicaron sus autores. | «Help me organize this folder as an ICM workspace» y le dices qué proceso quieres ordenar. |
| `correo-claro` | Decide si el correo es nuevo o respuesta, lo redacta con asunto claro y una sola petición, revisa destinatario y adjuntos, y lo deja en borrador. Nunca lo envía solo. | «Contesta este correo» y pegas el hilo. |

Sobre `icm-architect`: es una skill de terceros, con licencia MIT, incluida sin cambios y en inglés. Funciona aunque le hables en español. Los créditos están en `LICENCIA.md`.

## Empieza en 1 minuto

1. **No abras el ZIP.** Súbelo tal cual a un chat nuevo de Claude o ChatGPT.
2. Escribe **«Empecemos»** y contesta lo que te pregunte.
3. Al terminar te devuelve un ZIP con tu avance. Guárdalo: la próxima vez súbelo y escribe **«Sigamos»**.

Si el chat no abre el ZIP, activa en tu agente la opción de ejecutar código y crear archivos. En Mac, Safari a veces descomprime la descarga sola: si ves una carpeta, haz clic derecho y «Comprimir».

## Otras formas de instalarlo (opcional)

La carpeta trae `AGENTS.md` y `CLAUDE.md`: si la abres completa con tu agente, usa la skill que toca sin que la nombres.


**Claude (app o claude.ai).** Sube cada carpeta de `skills/` como una skill (Ajustes, Capacidades, Skills). Súbelas una por una, con su carpeta completa. En Claude Code, copia las carpetas a `.claude/skills/` de tu proyecto, o a `~/.claude/skills/` para usarlas en todos.

**ChatGPT.** Crea un Proyecto y pega el contenido de cada `SKILL.md` en las instrucciones, o súbelo como archivo. Para `escribir-sin-sonar-a-ia`, sube también `referencias/lista-negra.md`; para `correo-claro`, `referencias/asuntos-y-peticiones.md`; para `de-la-junta-a-las-tareas`, `plantillas/seguimiento-de-junta.md`. Para `icm-architect`, sube su `SKILL.md` y la carpeta `references/`.

**Claude Code (plugin).** Copia la carpeta del paquete y corre `/plugin` para agregarla como plugin local, o copia `skills/` a `.claude/skills/`.

**Otros agentes (Codex, Cursor, etc.).** Copia la carpeta `skills/` al proyecto y pídele al agente que lea el `SKILL.md` de la skill que quieras usar.

## Si algo no sale

- Si el agente no usa la skill, nómbrala: «usa la skill escribir-sin-sonar-a-ia».
- Si no puede abrir `referencias/lista-negra.md`, pega su contenido en la conversación.
- `correo-claro` y `de-la-junta-a-las-tareas` dejan borradores. Si tu agente no tiene conector de correo, te da el texto para copiar.

## Más

Los paquetes de pago por resultado y el autodiagnóstico gratis están en vravura.com/skills.
