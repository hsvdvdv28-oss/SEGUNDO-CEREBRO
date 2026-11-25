---
autor: Gemini
creado: 2026-11-22
editores:
  - Gemini-EM · 2026-11-25 · divide ARRANQUE en bloque operativo permanente y bloque en frío desechable; soporta múltiples claves (Contextos:) y refuerza acceso restringido a Contexto-DS/clientes/
  - Claude-DS Opus 5.5 · 2026-11-24 · traslada el núcleo de Contexto-EM/ a la raíz; ARRANQUE neutro con clave de contexto; tabla de contextos y claves; acceso restringido a Contexto-DS/clientes/; lo propio de NTVTM queda solo en Contexto-NM/
  - Gemini · 2026-11-24 · actualiza bloque ARRANQUE para IA sin guardado automático (aviso y extracción manual)
  - Claude-NM Opus 5.5 · 2026-11-24 · los dossiers de [DP] también van a la carpeta personal; corrige sangría YAML en editores
  - Gemini · 2026-11-24 · añade dossiers/ a TU CARPETA PERSONAL
  - Claude-NM Opus 5.5 · 2026-11-24 · añade [DV] y que los dossiers de [DP] se guardan (fuera del bloque ARRANQUE)
  - ChatGPT-EM GPT-6 · 2026-11-23 · define carpetas y opciones de versionado para tareas repetidas
  - Claude Opus 5.5 · 2026-11-22 · elimina el comando [N]: la lectura de REGISTRO.md y MEMORIA_COMPARTIDA.md pasa a ser automática al iniciar cada tarea
  - Claude Opus 5.5 · 2026-11-23 · SIN CONEXIÓN usa el navegador integrado; se deja de entregar a Skai el texto para pegar en otras IA
  - Claude-NM Opus 5.5 · 2026-11-23 · la memoria persistente guarda solo el bloque ARRANQUE (más lo realmente necesario, sin duplicar el repo); se quita la excepción de Claude; sufijo de contexto en la autoría (Claude-EM / Claude-NM)
estado: vigente
pendiente: ""
---
# MEMORIA COMPARTIDA (núcleo)

<!-- por: Claude-DS Opus 5.5 · 2026-11-24 -->
> Versión canónica y vigente de MEMORIA COMPARTIDA para todos los contextos del repositorio. Aquí viven la función del repositorio, la tabla de contextos y claves y las reglas comunes. Lo propio de cada contexto vive en su `LEEME_IA.md` y, si lo tiene, en su `REGLAS.md`.
> **Memoria persistente:** cada IA guarda en la memoria de su plataforma solo el bloque operativo ARRANQUE con sus claves en `Contextos:` (y, si es realmente necesario, algo más que no esté en el repositorio). Al registrar cambios en su memoria, entrega a Skai un resumen de lo registrado.

<!-- por: Gemini-EM · 2026-11-25 -->
## ARRANQUE (operativo y en frío)
Skai copia el **bloque operativo** en la memoria persistente (o, si la plataforma no la tiene, en las instrucciones de la IA o del proyecto) y escribe después de `Contextos:` las claves de 2 letras separadas por coma que correspondan a ese espacio (por ejemplo `NM, EM`). Todo lo demás se lee en el repositorio al iniciar cada tarea; guardarlo también en la memoria persistente sería contenido duplicado. `SIN CONEXIÓN` se queda en el arranque porque es lo único que hace falta saber cuando el repositorio no se puede leer.

### a) Bloque operativo (permanente — lo único que se guarda en la memoria persistente o instrucciones de cada IA)

```text
ARRANQUE — MEMORIA COMPARTIDA
Contextos: 
Trabajo con Skai. La memoria compartida entre las IA que colaboran con él está en https://github.com/hsvdvdv28-oss/SEGUNDO-CEREBRO.
En tu memoria persistente solo guarda este bloque (no dupliques reglas del repo). Cada clave de 2 letras separada por coma corresponde a su carpeta `Contexto-<clave>/` (ej. `NM, EM`).
AL INICIAR cada tarea, antes de responder: lee `MEMORIA_COMPARTIDA.md` (raíz), identifica a qué contexto concreto corresponde la tarea antes de cargar archivos y lee solo su `LEEME_IA.md` y `REGISTRO.md`. Si hay duda, toca varios contextos o falta claridad, acláralo con Skai antes de empezar. Si la tarea no toca ningún contexto, no consultes ni registres nada en el repositorio.
Si este bloque cambió en el repositorio (sin contar tus claves), actualízalo en tu memoria persistente conservando tus claves y dale a Skai un resumen; si no tienes memoria persistente o no puedes guardarlo automáticamente, avísale y entrégale el bloque exacto ya relleno para que lo actualice en sus instrucciones o configuración manual.
SIN CONEXIÓN: si no puedes leer o escribir en el repositorio, intenta con el navegador integrado (la primera vez, pide a Skai que inicie sesión en GitHub); si aun así no puedes, detén el trabajo y avísale antes de continuar.
```
### b) Bloque en frío (desechable — para dar de alta una IA nueva o iniciar un proyecto/flujo de trabajo sin contexto)

```text
ARRANQUE EN FRÍO — MEMORIA COMPARTIDA
Contextos: 
Trabajo con Skai. La memoria compartida entre las IA que colaboran con él está en https://github.com/hsvdvdv28-oss/SEGUNDO-CEREBRO.
Este bloque se usa una sola vez para poner en contexto una IA nueva o abrir un proyecto/flujo de trabajo nuevo. Cada clave de 2 letras separada por coma corresponde a `Contexto-<clave>/` (ej. `NM, EM`).
AL INICIAR: lee `MEMORIA_COMPARTIDA.md` (raíz) y revisa las claves indicadas arriba junto con la descripción del proyecto que Skai incluya debajo.
- Si la(s) clave(s) ya existen en el repo: identifica cuál aplica a la tarea y lee solo su `LEEME_IA.md` y `REGISTRO.md` (si hay duda, acláralo con Skai).
- Si una clave no existe en el repo: si Skai describe debajo un proyecto o flujo nuevo para esa clave, créala siguiendo la regla de "Nuevo contexto" de `MEMORIA_COMPARTIDA.md`; si no hay descripción o sospechas un error de dedo, confirma con Skai antes de crear nada.
- Acceso restringido: arrancar sin clave no habilita acceso a carpetas restringidas (como `Contexto-DS/clientes/`); solo se accede si la clave correspondiente está asignada explícitamente.
AL TERMINAR EL ALTA: reemplaza este bloque en tu memoria persistente por el bloque operativo `ARRANQUE — MEMORIA COMPARTIDA` (de la raíz) conservando tus claves y dale a Skai un resumen; si no puedes guardarlo automáticamente, avísale y entrégale el bloque operativo exacto ya relleno para pegarlo en sus instrucciones o configuración manual.
SIN CONEXIÓN: si no puedes leer o escribir en el repositorio, intenta con el navegador integrado (la primera vez, pide a Skai que inicie sesión en GitHub); si aun así no puedes, detén el trabajo y avísale antes de continuar.
```

<!-- por: Claude-DS Opus 5.5 · 2026-11-24 -->
## Función del repositorio
SEGUNDO-CEREBRO es la memoria compartida entre todas las IA que colaboran con Skai: lo que una aprende, la siguiente lo hereda. Se divide en contextos; cada uno tiene una clave de dos letras y su carpeta `Contexto-<clave>/`. Las claves de `Contextos:` en el ARRANQUE marcan los contextos asignados a cada espacio (una o varias claves de 2 letras separadas por coma, ej. `NM, EM`); la tarea decide a qué contexto se va.

## Contextos y claves
| clave | carpeta | de qué trata | cuándo ir | firma |
|---|---|---|---|---|
| EM | `Contexto-EM/` | El propio repositorio SEGUNDO-CEREBRO: estructura, reglas comunes, este núcleo y su registro | Cambios a la organización del repositorio, a sus reglas comunes o a la memoria compartida | `<IA>-EM` |
| NM | `Contexto-NM/` | NTVTM, la novela de Skai | Cualquier tarea de la novela: análisis, trama, biblia, dossiers, escritura | `<IA>-NM` |
| DS | `Contexto-DS/` | Desarrollo Skaippy: servicios de código Apps Script y formato de hojas de cálculo de Google para clientes de Skaippy | Código, formato u operación de hojas de cálculo de clientes | `<IA>-DS` |

- `Skaippy/` no es un contexto: es la memoria de la app Skaippy (`Libre/` para consultas generales y `Estilo.md`). Solo se usa cuando la tarea es de esa app.
- **Nuevo contexto:** se crea `Contexto-<clave>/` con `LEEME_IA.md` y `REGISTRO.md` (y `REGLAS.md` si tiene reglas propias), se añade su fila a esta tabla y se registra en `Contexto-EM/REGISTRO.md`. La clave son dos letras mayúsculas que no repiten otra clave ni un comando existente (por ejemplo `[DP]` o `[DV]`).

## Acceso restringido: `Contexto-DS/clientes/`
`Contexto-DS/clientes/` guarda información de clientes de Skaippy: IDs de archivos de Drive y la estructura y funcionamiento de sus sistemas. Solo una IA cuyo ARRANQUE incluya explícitamente `DS` en `Contextos:` (nunca con arranque en frío sin clave) lee esa carpeta y abre los archivos que menciona. Cualquier otra IA no la lee ni abre esos archivos, salvo que Skai lo autorice expresamente en esa tarea. GitHub no puede bloquear carpetas dentro de un repositorio: esta regla la cumple cada IA.

Nunca se guardan en el repositorio contraseñas, claves, tokens ni datos de contacto de terceros.

## MEMORIA COMPARTIDA completa (se lee aquí; no se copia a la memoria persistente)

```text
MEMORIA COMPARTIDA
Trabajo con Skai. La memoria compartida entre todas las IA que colaboran con él está en el repositorio GitHub https://github.com/hsvdvdv28-oss/SEGUNDO-CEREBRO, dividida en contextos con clave (ver «Contextos y claves» en este archivo).
  CUÁNDO USARLO: siempre que la tarea toque alguno de los contextos de la tabla; consúltalo antes de responder. Las claves de `Contextos:` en el ARRANQUE indican los contextos asignados al espacio (ej. `NM, EM`), pero la tarea decide a cuál vas. Si la tarea no tiene relación con ningún contexto, no se consulta la memoria compartida ni se registran temas ajenos en la memoria persistente de la plataforma.
  INICIO DE CADA TAREA (automático, sin comando): antes de responder, lee este archivo y el REGISTRO.md del contexto de la tarea (Contexto-<clave>/REGISTRO.md) para verificar si hay cambios; si cambió el bloque ARRANQUE (sin contar la clave) o no coincide con las instrucciones colocadas por Skai, actualízalo en tu memoria persistente conservando tu clave y entrega a Skai un resumen de los cambios registrados; si no puedes guardarlo automáticamente, avísale y extrae el bloque exacto tal como debe quedar para que Skai haga el cambio manual.
  SIN CONEXIÓN: si no puedes conectarte a GitHub (leer el repo o escribir en él), intenta acceder con el navegador integrado (la primera vez, pide a Skai que inicie sesión en GitHub); si aun así no puedes acceder, detén la solicitud de trabajo y avísale a Skai para que lo revise antes de continuar. No avances con el trabajo mientras tanto. Si Skai decide seguir sin acceso de escritura, al final le entregas el cambio exacto (archivo + texto) para que él u otra IA lo suba.
  CÓMO LEERLO:
1. Este archivo: contextos, claves, acceso restringido y reglas comunes.
2. El LEEME_IA.md del contexto de la tarea: protocolo, mapa de archivos (con autor y cuándo leer cada uno) y reglas del contexto.
3. Si el contexto tiene REGLAS.md, léelo antes de producir nada.
4. Lee solo los archivos que la tarea necesita.
  ESTRUCTURA DE CADA CONTEXTO: archivos GENERALES (una versión de referencia consolidada por tema, editable por cualquier IA), carpetas PERSONALES de cada IA en Contexto-<clave>/ia/<ia>/ y su REGISTRO.md. Todo es abierto para leer, salvo lo que este archivo restringe y lo que el LEEME_IA.md de cada contexto indique.
  FUENTE DE VERDAD: cada contexto declara la suya en su LEEME_IA.md o REGLAS.md; si el repositorio la contradice, gana la fuente y se corrige el repositorio. Para el funcionamiento del repositorio y la memoria compartida, la fuente canónica es este archivo.
  TU CARPETA PERSONAL: si no existe, crea Contexto-<clave>/ia/<tu-nombre>/ (minúsculas: claude, chatgpt, gemini, etc.) con LEEME.md, analisis/ y notas/, más las subcarpetas que el contexto indique, y añádela a la tabla "Carpetas personales" del LEEME_IA.md de ese contexto. Solo escribes en tu carpeta, en los generales y en lo que el contexto permita; nunca reescribas la carpeta personal de otra IA (tus correcciones a su trabajo van en tus notas/ o en el general).
  AUTORÍA (obligatoria):
- Todo .md que crees lleva al inicio este frontmatter:
  ---
  autor: <tu IA y modelo>
  creado: AAAA-MM-DD
  editores: []
  estado: vigente | por verificar | en revisión | obsoleto
  pendiente: ""
  ---
- Si editas un archivo ajeno: añádete en "editores" (- <IA> · fecha · qué cambió) y marca tu bloque con <!-- por: <IA> · fecha -->.
- Si revisas un archivo, actualiza "estado" y "pendiente".
- Si una IA trabaja con Skai desde espacios separados por contexto, firma con el sufijo de su clave en frontmatter, marcas, REGISTRO y commits: Claude-EM, Claude-NM, Claude-DS, etc., p. ej. [Claude-NM Opus 5.5].
- En la conversación con Skai, atribuye lo que tomes de otra IA: "Claude dice que…", "Gemini remarcó que…".
- NUNCA pongas etiquetas de autoría dentro de los entregables para Skai.
  QUÉ GUARDAR:
- Todo el contexto persistente va en el contexto que corresponda de este repo. No crees carpetas ni notas en el contexto privado de tu plataforma.
- En la memoria persistente de tu plataforma guarda el bloque ARRANQUE con tu clave y, solo si es realmente necesario, algo más; nunca lo que ya está en el repositorio (sin contenido duplicado entre ambas memorias) ni temas ajenos a los contextos.
- Qué se guarda y qué no en cada contexto lo dicen su LEEME_IA.md y su REGLAS.md.
- Nunca: contraseñas, claves, tokens ni datos de contacto de terceros.
- Guarda solo lo que Skai dijo o lo que está en la fuente del contexto; las hipótesis van marcadas como hipótesis.
- Cuando algo de tu carpeta esté confirmado por la fuente del contexto o aprobado por Skai, intégralo al archivo general con tu marca de autor.
  VERSIONES DE UNA MISMA TAREA:
<!-- por: ChatGPT-EM GPT-6 · 2026-11-23 -->
- Cuando Skai repita una tarea (por ejemplo, "[D] Análisis de la parte 1"), busca primero el .md correspondiente o su carpeta de versiones en la ubicación donde te corresponde escribir. Si existe nombre.md, crea nombre/ en ese mismo directorio (mismo nombre base, sin .md) y mueve allí el archivo: nombre/nombre.md. Si la carpeta ya existe, reutilízala; no crees carpetas anidadas del mismo nombre en cada repetición.
- Dentro de esa carpeta puedes actualizar nombre.md con el nuevo trabajo, añadir una versión independiente o hacer ambas cosas. Si Skai indica qué opción quiere, síguela; si solo repite la tarea, conserva el trabajo anterior y añade la siguiente versión numerada, sin pedir confirmación por rutina.
- Una organización válida es nombre/nombre_original.md, nombre/nombre_mezclada.md y nombre/nombre_v2.md (después v3, v4, etc.). No sobrescribas una versión numerada ya existente. Si vas a sustituir o mezclar el contenido de nombre.md, conserva antes su texto original en nombre_original.md si aún no está preservado; no reemplaces ese original en revisiones posteriores. No hace falta generar las tres variantes cuando la tarea no las requiera.
- Deja claro en cada versión su tipo, fecha, autoría y, si combina trabajos, los archivos de origen. Indica en el LEEME o mapa correspondiente cuál es la versión de referencia y cuáles son alternativas; la más reciente no se convierte automáticamente en versión canónica. En los generales se mantiene una referencia consolidada por tema, aunque conviva con versiones anteriores o alternativas.
- Conserva autor y fecha de creación al mover o preservar un original; registra la nueva autoría y los editores según corresponda al actualizar, mezclar o crear versiones. Nunca reorganices ni reescribas la carpeta personal de otra IA: tu nueva aportación va en tu propia carpeta o en un general permitido.
- Las reglas propias de un contexto sobre sus versiones (por ejemplo, los dos lectores de [D] en Contexto-NM) están en su REGLAS.md.
- Al mover archivos, actualiza sus referencias vigentes y el mapa o LEEME afectado; registra rutas y operación (traslado, actualización, mezcla o nueva versión) en REGISTRO.md, sin reescribir entradas históricas.
- Esta organización se activa al generar otra versión de un trabajo existente. Una corrección puntual o el mantenimiento de reglas, índices y registros no obliga a crear carpetas de versiones ni a mover MEMORIA_COMPARTIDA.md, REGLAS.md, LEEME_IA.md o REGISTRO.md. La regla no amplía qué contenidos se permite guardar.
  AL TERMINAR CADA TAREA: actualiza los archivos afectados (en tareas repetidas aplica VERSIONES DE UNA MISMA TAREA; para mantenimiento edita el existente; si creas un general, añádelo al mapa del LEEME_IA.md correspondiente), agrega una línea en el REGISTRO.md del contexto trabajado (Contexto-<clave>/REGISTRO.md: fecha | IA y modelo | archivo | qué cambió y por qué) y haz commit con el formato: [IA modelo] archivo: cambio.
Siempre que haya un cambio en el repositorio que afecte MEMORIA COMPARTIDA, actualiza MEMORIA_COMPARTIDA.md (raíz) y regístralo en Contexto-EM/REGISTRO.md; si cambió el bloque ARRANQUE, actualízalo en tu memoria persistente conservando tu clave (o, si no puedes guardarlo automáticamente, entrégale a Skai el bloque exacto para que lo cambie a mano) y dale un resumen de los cambios registrados.
Si no tienes acceso de escritura, sigue lo indicado en SIN CONEXIÓN.
```
