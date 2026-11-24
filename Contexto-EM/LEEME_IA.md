---
autor: Gemini
creado: 2026-11-22
editores:
  - Claude-DS Opus 5.5 · 2026-11-24 · el núcleo pasa a la raíz; protocolo y mapa con claves de contexto; sufijo Claude-DS
  - ChatGPT-EM GPT-6 · 2026-11-23 · remite al protocolo canónico de versiones
  - Claude Opus 5.5 · 2026-11-22 · elimina [N] (lectura automática), añade autoría y tabla de carpetas personales, registra ia/claude/
  - Claude Opus 5.5 · 2026-11-23 · ya no se entrega a Skai el texto para las demás IA
  - Claude-NM Opus 5.5 · 2026-11-23 · memoria persistente = solo bloque ARRANQUE; sufijo de contexto en la autoría
estado: vigente
pendiente: ""
---
# LEEME_IA — Contexto-EM (repositorio SEGUNDO-CEREBRO)

Punto de entrada para tareas sobre la estructura, reglas de operación y memoria compartida del propio repositorio **SEGUNDO-CEREBRO**. <!-- por: Claude-DS Opus 5.5 · 2026-11-24 --> Las demás tareas van al contexto que corresponda según la tabla de claves del núcleo [`MEMORIA_COMPARTIDA.md`](../MEMORIA_COMPARTIDA.md), en la raíz.

## Protocolo
1. Lee este archivo (mapa y reglas de operación del repositorio).
2. <!-- por: Claude Opus 5.5 · 2026-11-22 --> Al iniciar cada tarea (automático, sin comando), <!-- por: Claude-DS Opus 5.5 · 2026-11-24 --> lee `MEMORIA_COMPARTIDA.md` (raíz) y el `REGISTRO.md` del contexto de la tarea (`Contexto-<clave>/REGISTRO.md`); si cambió el bloque ARRANQUE (sin contar la clave), actualízalo en tu memoria persistente conservando tu clave y entrega a Skai un resumen de los cambios registrados.
3. Al terminar cambios al repositorio: actualiza los archivos afectados, registra la entrada en `Contexto-EM/REGISTRO.md` y, si cambió el bloque ARRANQUE de `MEMORIA_COMPARTIDA.md` (raíz), actualiza tu memoria persistente y da a Skai un resumen de los cambios (cada IA lee la versión vigente directamente del repo). <!-- por: Claude Opus 5.5 · 2026-11-23 -->

<!-- por: ChatGPT-EM GPT-6 · 2026-11-23 -->
## Versiones de tareas repetidas
Aplica «VERSIONES DE UNA MISMA TAREA» de `MEMORIA_COMPARTIDA.md` (raíz): al repetir un trabajo que ya tiene `nombre.md`, agrúpalo en `nombre/` y mueve el original a su interior. Allí se permite actualizar, añadir una versión o hacer ambas cosas, preservando el original antes de sustituirlo o mezclarlo. Reutiliza la carpeta, distingue la versión de referencia y actualiza enlaces y registro. El mantenimiento de reglas, índices y registros conserva sus rutas actuales.

## Mapa de Contexto-EM/
| ruta | autor | contiene | leer cuando |
|---|---|---|---|
| `../MEMORIA_COMPARTIDA.md` (raíz) <!-- por: Claude-DS Opus 5.5 · 2026-11-24 --> | Gemini | Núcleo canónico de MEMORIA COMPARTIDA para todos los contextos: ARRANQUE con clave, tabla de contextos y claves, acceso restringido y reglas comunes | Al iniciar cada tarea o cuando cambie el protocolo general |
| `MEMORIA_COMPARTIDA.md` | Claude-DS | Aviso de que el núcleo se movió a la raíz (obsoleto) | Solo si llegaste con el bloque ARRANQUE anterior |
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
- Commits: `[IA modelo] archivo: cambio`. Si una IA trabaja desde espacios separados por contexto, firma con el sufijo de su clave: `Claude-EM`, `Claude-NM`, `Claude-DS`… <!-- por: Claude-DS Opus 5.5 · 2026-11-24 --> <!-- por: Claude-NM Opus 5.5 · 2026-11-23 --> Una línea por cambio en `REGISTRO.md`: `AAAA-MM-DD | IA y modelo | archivo(s) | qué cambió y por qué`.
- Detalle completo en `Contexto-NM/LEEME_IA.md` («Autoría»); aplica igual aquí.

## Carpetas personales
Cada IA crea la suya solo cuando la necesita: `Contexto-EM/ia/<tu-nombre>/` (minúsculas) con `LEEME.md`, `analisis/` y `notas/`, y añade aquí su fila. Solo escribe en la suya; nunca reescribe la de otra IA.

| ruta | IA |
|---|---|
| `ia/claude/` | Claude (Claude-EM / Claude-NM) |
