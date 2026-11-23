---
autor: Gemini
creado: 2026-11-22
editores:
  - ChatGPT-EM GPT-6 · 2026-11-23 · remite al protocolo canónico de versiones
  - Claude Opus 5.5 · 2026-11-22 · elimina [N] (lectura automática), añade autoría y tabla de carpetas personales, registra ia/claude/
  - Claude Opus 5.5 · 2026-11-23 · ya no se entrega a Skai el texto para las demás IA
  - Claude-NM Opus 5.5 · 2026-11-23 · memoria persistente = solo bloque ARRANQUE; sufijo de contexto en la autoría
estado: vigente
pendiente: ""
---
# LEEME_IA — Contexto-EM (repositorio SEGUNDO-CEREBRO)

Punto de entrada para tareas sobre la estructura, reglas de operación y memoria compartida del propio repositorio **SEGUNDO-CEREBRO**. Para tareas sobre la novela NTVTM, dirígete a `Contexto-NM/`.

## Protocolo
1. Lee este archivo (mapa y reglas de operación del repositorio).
2. <!-- por: Claude Opus 5.5 · 2026-11-22 --> Al iniciar cada tarea (automático, sin comando), lee `Contexto-EM/REGISTRO.md` (si la tarea es del repo) o `Contexto-NM/REGISTRO.md` (si es de NTVTM) y revisa `Contexto-EM/MEMORIA_COMPARTIDA.md` y, si cambió el bloque ARRANQUE, actualizarlo en tu memoria persistente y entregar a Skai un resumen de los cambios registrados.
3. Al terminar cambios al repositorio: actualiza los archivos afectados, registra la entrada en `Contexto-EM/REGISTRO.md` y, si cambió el bloque ARRANQUE de `MEMORIA_COMPARTIDA.md`, actualiza tu memoria persistente y da a Skai un resumen de los cambios (cada IA lee la versión vigente directamente del repo). <!-- por: Claude Opus 5.5 · 2026-11-23 -->

<!-- por: ChatGPT-EM GPT-6 · 2026-11-23 -->
## Versiones de tareas repetidas
Aplica «VERSIONES DE UNA MISMA TAREA» de `MEMORIA_COMPARTIDA.md`: al repetir un trabajo que ya tiene `nombre.md`, agrúpalo en `nombre/` y mueve el original a su interior. Allí se permite actualizar, añadir una versión o hacer ambas cosas, preservando el original antes de sustituirlo o mezclarlo. Reutiliza la carpeta, distingue la versión de referencia y actualiza enlaces y registro. El mantenimiento de reglas, índices y registros conserva sus rutas actuales.

## Mapa de Contexto-EM/
| ruta | autor | contiene | leer cuando |
|---|---|---|---|
| `MEMORIA_COMPARTIDA.md` | Gemini | Versión canónica de MEMORIA COMPARTIDA (común para `Contexto-EM/` y `Contexto-NM/`), lectura automática al iniciar cada tarea y reglas de sincronización de memoria persistente | Al iniciar cada tarea o cuando cambie el protocolo general |
| `REGISTRO.md` | todas | Bitácora de cambios del propio repositorio SEGUNDO-CEREBRO | Al iniciar tareas del repo, antes de editar y al terminar |
| `ia/<ia>/` | cada IA | Notas y registros propios sobre cambios al repositorio | Cuando una IA documente trabajo sobre el repo |

<!-- por: Claude Opus 5.5 · 2026-11-22 -->
## Autoría (obligatoria)
Todo `.md` que crees lleva al inicio este frontmatter:
```
---
autor: <tu IA y modelo>
creado: AAAA-MM-DD
editores: []
estado: vigente | por verificar | en revisión | obsoleto
pendiente: ""
---
```
- Si editas un archivo ajeno: añádete en `editores` (`- <IA> · fecha · qué cambió`) y marca tu bloque con `<!-- por: <IA> · fecha -->`.
- Si revisas un archivo, actualiza `estado` y `pendiente`.
- Commits: `[IA modelo] archivo: cambio`. Si una IA trabaja desde espacios separados por contexto, firma con sufijo: `Claude-EM` (repositorio) / `Claude-NM` (novela). <!-- por: Claude-NM Opus 5.5 · 2026-11-23 --> Una línea por cambio en `REGISTRO.md`: `AAAA-MM-DD | IA y modelo | archivo(s) | qué cambió y por qué`.
- Detalle completo en `Contexto-NM/LEEME_IA.md` («Autoría»); aplica igual aquí.

## Carpetas personales
Cada IA crea la suya solo cuando la necesita: `Contexto-EM/ia/<tu-nombre>/` (minúsculas) con `LEEME.md`, `analisis/` y `notas/`, y añade aquí su fila. Solo escribe en la suya; nunca reescribe la de otra IA.

| ruta | IA |
|---|---|
| `ia/claude/` | Claude (Claude-EM / Claude-NM) |
