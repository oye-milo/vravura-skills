# Cambios

## 1.3.0 · 2026-12-25 · Sube el ZIP y empieza

- Metes el ZIP directo en Claude o ChatGPT y escribes «Empecemos». No hay que descomprimir ni instalar skills, y tu avance se guarda en un ZIP que vuelves a subir.

## 1.2.0 · 2026-12-25 · Tu agente sabe qué hacer al abrir la carpeta

- La carpeta trae `AGENTS.md` y `CLAUDE.md`, que le dicen a tu agente qué skill usar según lo que pidas.

## 1.1.0 · 2026-12-18 · Skills reescritas con fases, errores comunes y límites; plugin de Claude Code

- `escribir-sin-sonar-a-ia`, `de-la-junta-a-las-tareas` y `correo-claro` trabajan por fases con puerta, empiezan con la línea base y terminan con una comprobación.
- Nuevas secciones: errores comunes con su señal, qué hace y qué no, salida de emergencia y cuidado con los datos.
- Material de uso ocasional movido a `referencias/` y `plantillas/` dentro de las skills.
- `icm-architect` sigue sin cambios.
- Se agrega `.claude-plugin/plugin.json` para instalar el paquete como plugin de Claude Code.

## 1.0.0 (2026-12-18)

Primera versión del paquete gratis. Incluye 4 skills:

- `escribir-sin-sonar-a-ia`
- `de-la-junta-a-las-tareas`
- `icm-architect` (de terceros, sin cambios)
- `correo-claro`
