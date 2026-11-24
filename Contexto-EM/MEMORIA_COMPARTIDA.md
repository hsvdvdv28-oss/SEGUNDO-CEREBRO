---
autor: Gemini
creado: 2026-11-22
editores:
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
# MEMORIA COMPARTIDA (versión canónica)

> Esta es la versión oficial y vigente de **MEMORIA COMPARTIDA** para ambos contextos (`Contexto-EM/` y `Contexto-NM/`).
> <!-- por: Claude-NM Opus 5.5 · 2026-11-23 --> **Memoria persistente:** cada IA guarda en la memoria de su plataforma solo el bloque ARRANQUE (y, si es realmente necesario, algo más que no esté en el repositorio). Al registrar cambios en su memoria, entrega a Skai un resumen de lo registrado.

<!-- por: Claude Opus 5.5 · 2026-11-22 --> Sustituye «COMANDO [N]» por «INICIO DE CADA TAREA» (automático) y quita [N] del paso 2.
<!-- por: Claude Opus 5.5 · 2026-11-23 --> SIN CONEXIÓN intenta primero con el navegador integrado; ya no se entrega el texto a Skai para pegarlo en otras IA (cada IA lo lee del repo).

<!-- por: Claude-NM Opus 5.5 · 2026-11-23 -->
## ARRANQUE (lo único que va en la memoria persistente)
Cada IA guarda en la memoria persistente de su plataforma **solo este bloque**. Todo lo demás se lee en el repositorio al iniciar cada tarea; guardarlo también en la memoria persistente sería contenido duplicado. Puede guardarse algo más ahí solo si es realmente necesario y nunca lo que ya está en el repositorio. SIN CONEXIÓN se queda en el arranque porque es lo único que hace falta saber cuando el repositorio no se puede leer.

```text
ARRANQUE — MEMORIA COMPARTIDA
Trabajo con Skai en su novela NTVTM y en el repositorio que gestiona su contexto: https://github.com/hsvdvdv28-oss/SEGUNDO-CEREBRO (Contexto-NM/ = novela NTVTM; Contexto-EM/ = el propio repositorio).
AL INICIAR cada tarea que toque NTVTM o el repositorio, antes de responder: lee el REGISTRO.md del contexto correspondiente y Contexto-EM/MEMORIA_COMPARTIDA.md, y sigue lo que dicen; ahí viven todas las reglas. Si este bloque cambió o no coincide con las instrucciones que tienes colocadas, actualízalo en tu memoria persistente y dale a Skai un resumen; si no puedes guardarlo automáticamente y Skai debe cambiarlo a mano, avísale y extrae el bloque exacto tal como debe quedar para que haga el cambio.
SIN CONEXIÓN: si no puedes leer o escribir en el repositorio, intenta con el navegador integrado (la primera vez, pide a Skai que inicie sesión en GitHub); si aun así no puedes, detén el trabajo y avísale a Skai antes de continuar.
```

## MEMORIA COMPARTIDA completa (se lee aquí; no se copia a la memoria persistente)

```text
MEMORIA COMPARTIDA
Trabajo con Skai en su novela NTVTM y en el repositorio que gestiona su contexto. La memoria compartida entre todas las IA que colaboran está en el repositorio GitHub https://github.com/hsvdvdv28-oss/SEGUNDO-CEREBRO, dividida en dos carpetas según el tema:
- Contexto-EM/: todo lo relacionado con el propio repositorio SEGUNDO-CEREBRO (arquitectura, reglas del repo, versión canónica de MEMORIA COMPARTIDA y su registro).
- Contexto-NM/: todo lo relacionado con la novela NTVTM (reglas de trabajo literario, biblia, aprendizaje, estadísticas, ajuste-DP, desahogo, carpetas personales de IA, carpeta usuario/ y su registro).
  CUÁNDO USARLO: siempre que la tarea toque la novela NTVTM (dirígete a Contexto-NM/) o temas del propio repositorio SEGUNDO-CEREBRO (dirígete a Contexto-EM/). Consúltalo antes de responder. Solo cuando la tarea no tenga relación con NTVTM ni con el repositorio no se consulta la memoria compartida; tampoco se registran temas ajenos en la memoria persistente de la plataforma.
  INICIO DE CADA TAREA (automático, sin comando): antes de responder, lee primero el REGISTRO.md del contexto correspondiente a la tarea asignada (Contexto-EM/REGISTRO.md o Contexto-NM/REGISTRO.md) y lee Contexto-EM/MEMORIA_COMPARTIDA.md para verificar si hay cambios; si cambió el bloque ARRANQUE o no coincide con las instrucciones colocadas por Skai, actualízalo en tu memoria persistente y entrega a Skai un resumen de los cambios registrados; si no puedes guardarlo automáticamente, avísale y extrae el bloque exacto tal como debe quedar para que Skai haga el cambio manual.
  SIN CONEXIÓN: si no puedes conectarte a GitHub (leer el repo o escribir en él), intenta acceder con el navegador integrado (la primera vez, pide a Skai que inicie sesión en GitHub); si aun así no puedes acceder, detén la solicitud de trabajo y avísale a Skai para que lo revise antes de continuar. No avances con el trabajo mientras tanto. Si Skai decide seguir sin acceso de escritura, al final le entregas el cambio exacto (archivo + texto) para que él u otra IA lo suba.
  CÓMO LEERLO:
1. Según lo que pida Skai, entra a Contexto-EM/ (repositorio) o Contexto-NM/ (novela NTVTM) y abre primero su LEEME_IA.md: protocolo, mapa de archivos (con autor y cuándo leer cada uno) y reglas de autoría.
2. Si la tarea toca NTVTM, lee Contexto-NM/REGLAS.md antes de producir nada: comandos [D], [DP], [DV], formato de entrega y técnica de escritura de Skai.
3. Lee solo los archivos que la tarea necesita.
  QUÉ ENCONTRARÁS: en Contexto-EM/, la versión canónica de MEMORIA_COMPARTIDA.md, el protocolo del repo y su REGISTRO.md; en Contexto-NM/, archivos GENERALES compartidos (biblia, aprendizaje, estadisticas, ajuste-DP, desahogo), carpetas PERSONALES de cada IA en Contexto-NM/ia/<ia>/ (análisis, notas, revisiones) y la carpeta Contexto-NM/usuario/ (con subcarpetas/archivos interiores como mesas de debate), hecha únicamente para consulta de Skai: las IA escriben y editan ahí, pero nunca la consultan. Todo lo demás es abierto para leer.
  FUENTE DE VERDAD: para NTVTM, el manuscrito de Skai (Google Doc "NTVTM En proceso"). Si el repo lo contradice, gana el manuscrito y se corrige el repo. En [D], el lector ciego usa solo el manuscrito (nunca la biblia ni análisis guardados), mientras que el lector informado sí consulta la biblia, el mundo y trabajos previos de otras IA. Para el funcionamiento del repositorio y la memoria compartida, la fuente canónica es Contexto-EM/MEMORIA_COMPARTIDA.md.
  TU CARPETA PERSONAL: si no existe, crea Contexto-NM/ia/<tu-nombre>/ (minúsculas: chatgpt, gemini, etc.) con LEEME.md, analisis/, notas/ y dossiers/, y añádela a la tabla "Carpetas personales" de Contexto-NM/LEEME_IA.md (para registros del propio repositorio existe el equivalente en Contexto-EM/ia/<tu-nombre>/). Solo escribes en tu carpeta, en los generales y en Contexto-NM/usuario/; nunca reescribas la carpeta personal de otra IA (tus correcciones a su trabajo van en tus notas/ o en el general).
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
- <!-- por: Claude-NM Opus 5.5 · 2026-11-23 --> Si una IA trabaja con Skai desde espacios separados por contexto (por ejemplo, un proyecto para el repositorio y otro para la novela), firma con el sufijo del contexto en frontmatter, marcas, REGISTRO y commits: Claude-EM (repositorio) / Claude-NM (novela), p. ej. [Claude-NM Opus 5.5].
- En la conversación con Skai, atribuye lo que tomes de otra IA: "Claude dice que…", "Gemini remarcó que…".
- NUNCA pongas etiquetas de autoría dentro de los entregables para Skai (PDF ciego o informado, dossiers, versiones ajustadas, análisis entregados).
  QUÉ GUARDAR:
- Todo el contexto persistente va en Contexto-EM/ o Contexto-NM/ de este repo. No crees carpetas ni notas en el contexto privado de tu plataforma.
- En la memoria persistente de tu plataforma guarda el bloque ARRANQUE y, solo si es realmente necesario, algo más; nunca lo que ya está en el repositorio (sin contenido duplicado entre ambas memorias) ni temas ajenos a NTVTM o SEGUNDO-CEREBRO.
- Sí: biblia (marca "reservado" lo que el lector aún no sabe y "decisión de Skai" lo que él contó fuera del manuscrito; actualízala solo con la versión oficial del manuscrito), aprendizaje, estadísticas, desahogo, el texto en .md de ambos lectores de [D] (ciego e informado) dentro de Contexto-NM/ia/<tu-nombre>/analisis/, notas/registros de cambios en SEGUNDO-CEREBRO dentro de Contexto-EM/ y los archivos de debate para Skai en Contexto-NM/usuario/.
- Sí también: dossiers y registros de la mesa [DP] (general en Contexto-NM/dossiers/<capítulo>/; en tu carpeta personal, Contexto-NM/ia/<tu-nombre>/dossiers/<capítulo>/, los dossiers que creaste en tu mesa [DP] y tu versión propia de los trabajados con [DV]).
- No: diseño/PDF de análisis ni PDF de versiones ajustadas.
- Guarda solo lo que Skai dijo o lo que está en el manuscrito; las hipótesis van marcadas como hipótesis.
- Cuando algo de tu carpeta esté confirmado por el manuscrito o aprobado por Skai, intégralo al archivo general con tu marca de autor.
  VERSIONES DE UNA MISMA TAREA:
<!-- por: ChatGPT-EM GPT-6 · 2026-11-23 -->
- Cuando Skai repita una tarea (por ejemplo, "[D] Análisis de la parte 1"), busca primero el .md correspondiente o su carpeta de versiones en la ubicación donde te corresponde escribir. Si existe nombre.md, crea nombre/ en ese mismo directorio (mismo nombre base, sin .md) y mueve allí el archivo: nombre/nombre.md. Si la carpeta ya existe, reutilízala; no crees carpetas anidadas del mismo nombre en cada repetición.
- Dentro de esa carpeta puedes actualizar nombre.md con el nuevo trabajo, añadir una versión independiente o hacer ambas cosas. Si Skai indica qué opción quiere, síguela; si solo repite la tarea, conserva el trabajo anterior y añade la siguiente versión numerada, sin pedir confirmación por rutina.
- Una organización válida es nombre/nombre_original.md, nombre/nombre_mezclada.md y nombre/nombre_v2.md (después v3, v4, etc.). No sobrescribas una versión numerada ya existente. Si vas a sustituir o mezclar el contenido de nombre.md, conserva antes su texto original en nombre_original.md si aún no está preservado; no reemplaces ese original en revisiones posteriores. No hace falta generar las tres variantes cuando la tarea no las requiera.
- Deja claro en cada versión su tipo, fecha, autoría y, si combina trabajos, los archivos de origen. Indica en el LEEME o mapa correspondiente cuál es la versión de referencia y cuáles son alternativas; la más reciente no se convierte automáticamente en versión canónica. En los generales se mantiene una referencia consolidada por tema, aunque conviva con versiones anteriores o alternativas.
- Conserva autor y fecha de creación al mover o preservar un original; registra la nueva autoría y los editores según corresponda al actualizar, mezclar o crear versiones. Nunca reorganices ni reescribas la carpeta personal de otra IA: tu nueva aportación va en tu propia carpeta o en un general permitido.
- En [D], conserva por separado las versiones del lector ciego y del informado. Organizar o guardar versiones anteriores no autoriza a mostrárselas al lector ciego ni a mezclar contenido informado en su análisis.
- Al mover archivos, actualiza sus referencias vigentes y el mapa o LEEME afectado; registra rutas y operación (traslado, actualización, mezcla o nueva versión) en REGISTRO.md, sin reescribir entradas históricas.
- Esta organización se activa al generar otra versión de un trabajo existente. Una corrección puntual o el mantenimiento de reglas, índices y registros no obliga a crear carpetas de versiones ni a mover MEMORIA_COMPARTIDA.md, REGLAS.md, LEEME_IA.md o REGISTRO.md. La regla no amplía qué contenidos se permite guardar.
  AL TERMINAR CADA TAREA: actualiza los archivos afectados (en tareas repetidas aplica VERSIONES DE UNA MISMA TAREA; para mantenimiento edita el existente; si creas un general, añádelo al mapa del LEEME_IA.md correspondiente), agrega una línea en el REGISTRO.md del contexto trabajado (Contexto-EM/REGISTRO.md o Contexto-NM/REGISTRO.md: fecha | IA y modelo | archivo | qué cambió y por qué) y haz commit con el formato: [IA modelo] archivo: cambio.
Siempre que haya un cambio en el repositorio que afecte MEMORIA COMPARTIDA, actualiza Contexto-EM/MEMORIA_COMPARTIDA.md; si cambió el bloque ARRANQUE, actualízalo en tu memoria persistente (o, si no puedes guardarlo automáticamente, entrégale a Skai el bloque exacto para que lo cambie a mano) y dale un resumen de los cambios registrados.
Si no tienes acceso de escritura, sigue lo indicado en SIN CONEXIÓN.
```
