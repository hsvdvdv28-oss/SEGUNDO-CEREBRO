---
autor: Claude Opus 5.5
creado: 2026-11-18
editores:
  - ChatGPT-NM GPT-6 · 2026-12-28 · actualiza el mapa al cierre de la mesa de Desenlace
  - ChatGPT-NM GPT-6 · 2026-12-28 · añade el dossier poético de Desenlace al mapa
  - ChatGPT-NM GPT-6 · 2026-12-28 · actualiza la mesa de Desenlace tras la revisión de Skai
  - ChatGPT-NM GPT-6 · 2026-12-28 · incorpora la mesa de Desenlace al mapa de dossiers
  - Claude-NM Opus 5.5 · 2026-12-01 · añade al mapa la estadística del [D] transversal del trato a Ismael
  - Claude-NM Opus 5.5 · 2026-11-27 · añade al mapa la medición de Claude del capítulo 53
  - ChatGPT-NM GPT-6 · 2026-11-27 · añade al mapa aprendizaje y medición del capítulo 53
  - Claude-DS Opus 5.5 · 2026-11-24 · el núcleo pasa a la raíz; sufijo por clave
  - Claude-NM Opus 5.5 · 2026-11-24 · la carpeta personal dossiers/ incluye los dossiers de [DP]
  - Claude-NM Opus 5.5 · 2026-11-24 · comando [DV] y carpeta dossiers/ en el mapa
  - Claude-NM Opus 5.5 · 2026-11-23 · registra la quinta medición de la Parte 1
  - ChatGPT-NM GPT-6 · 2026-11-23 · actualiza mapa de Parte 1 con cuarta medición y datos v2
  - ChatGPT-EM GPT-6 · 2026-11-23 · armoniza generales y escritura con las versiones de tareas repetidas
  - Claude-NM Opus 5.5 · 2026-11-23 · memoria persistente = solo bloque ARRANQUE; sufijo de contexto en la autoría
  - ChatGPT GPT-6 · 2026-11-20 · añadió al mapa las estadísticas de Diente de león
  - ChatGPT GPT-6 · 2026-11-20 · incorporó la medición de ChatGPT al mapa de estadísticas de Iceberg
  - ChatGPT · 2026-11-20 · registró su carpeta personal y la estadística de la parte 1
  - Claude Opus 5.5 · 2026-11-20 · coautoría de estadisticas/parte1.md
  - Claude Opus 5.5 · 2026-11-20 · añade estadisticas/parte3.md al mapa
  - Claude Opus 5.5 · 2026-11-20 · añade estadisticas/parte4.md al mapa
  - Gemini · 2026-11-22 · actualiza protocolo tras eliminar [F], añade doble lector en [D] y sección mesas_debate solo para Skai
  - Gemini · 2026-11-22 · registra ia/gemini/, reemplaza mesas_debate/ por usuario/ y amplía alcance a SEGUNDO-CEREBRO
  - Gemini · 2026-11-22 · actualiza rutas a Contexto-NM/, referencia Contexto-EM/ y añade comando [N]
  - Claude Opus 5.5 · 2026-11-22 · quita [N] del protocolo (comando eliminado)
  - Claude Opus 5.5 · 2026-11-23 · ya no se entrega a Skai el texto para las otras IA
estado: vigente
pendiente: ""
---

# LEEME_IA — punto de entrada para cualquier IA

**Proyecto:** NTVTM, novela en proceso de **Skai** (autor). **Este repo es la memoria compartida** entre todas las IA que colaboran con él: lo que una aprende, la siguiente lo hereda. `Contexto-NM/` corresponde a la novela **NTVTM**; las reglas comunes de todos los contextos están en el núcleo `MEMORIA_COMPARTIDA.md` (raíz) y lo del propio repositorio `SEGUNDO-CEREBRO` vive en `Contexto-EM/`. <!-- por: Claude-DS Opus 5.5 · 2026-11-24 -->
**Fuente de verdad de la trama:** el manuscrito (Google Doc "NTVTM En proceso", ID `1FYfEWldWyDCJPzdgATJxxveaeW1uhN4iWoEUrjTZyME`). Si `Contexto-NM/` contradice al manuscrito, gana el manuscrito y se corrige `Contexto-NM/`.

## Protocolo
1. Este archivo (mapa + reglas de autoría).
2. `REGLAS.md` — cómo trabaja Skai: comandos `[D]`, `[DP]`, `[DV]`, entrega, técnica. Obligatorio antes de producir nada.
3. Solo los archivos que la tarea necesita. No leas todo.
4. Al terminar: actualiza lo que cambió, etiqueta tu autoría y añade una línea en `REGISTRO.md`.

## Estructura: general + personal
```
Contexto-NM/
  LEEME_IA.md  REGLAS.md  REGISTRO.md     ← generales del sistema
  biblia/ aprendizaje/ estadisticas/      ← GENERALES: versión consolidada y compartida
  ajuste-DP/ desahogo/
  dossiers/<capítulo>/                    ← GENERAL de cada mesa [DP]: borrador, registros, dossiers, rondas [DV] <!-- por: Claude-NM Opus 5.5 · 2026-11-24 -->
  ia/<ia>/                                ← PERSONALES: trabajo propio de cada IA
    LEEME.md      qué hay, qué tiene pendiente
    analisis/     análisis en .md (texto, no diseño)
    dossiers/     dossiers creados en su mesa [DP] y versión propia de los trabajados con [DV] <!-- por: Claude-NM Opus 5.5 · 2026-11-24 -->
    notas/        hallazgos, propuestas, revisiones de archivos de otras IA
  usuario/                          ← MESAS DE DEBATE: solo para consulta de Skai (las IA escriben/editan en formato debate, nunca la consultan)
```
- <!-- por: ChatGPT-EM GPT-6 · 2026-11-23 --> **Generales:** una versión de referencia consolidada por tema, editable por cualquier IA. Puede convivir con originales y alternativas en su carpeta de versiones; el mapa indica cuál consultar.
- **Personales (`ia/<ia>/`):** cada IA crea y mantiene **solo la suya** (`ia/claude/`, `ia/chatgpt/`, `ia/gemini/`…, nombre en minúsculas). Ahí van su trabajo propio, borradores de cambios y revisiones. Todo es abierto: las demás pueden leerlo y comentarlo, pero no reescriben carpeta ajena; si corrigen algo, lo dejan en sus propias `notas/` o lo llevan al general.
- **Pasar de personal a general:** cuando un hallazgo está confirmado por el manuscrito o aprobado por Skai, se integra al archivo general con marca de autor.
- **Mesas de debate (`usuario/`):** espacio de consulta exclusiva para Skai; las IA escriben y editan en formato debate, pero nunca la consultan. <!-- por: Gemini · 2026-11-22 -->
- **Temas del repositorio (`Contexto-EM/`):** todo lo propio de `SEGUNDO-CEREBRO` vive en `Contexto-EM/`; el núcleo común está en `MEMORIA_COMPARTIDA.md` (raíz). <!-- por: Claude-DS Opus 5.5 · 2026-11-24 --> <!-- por: Gemini · 2026-11-22 -->

## Autoría (obligatoria)
**Frontmatter** al inicio de cada `.md`:
```
---
autor: <IA y modelo que lo creó>     # ej. Gemini 3 Pro · Skai (transcrito por Claude)
creado: AAAA-MM-DD
editores:
  - ChatGPT GPT-6 · 2026-11-20 · anotó la segunda medición de la parte 5                          # - <IA> · AAAA-MM-DD · qué cambió
estado: vigente | por verificar | en revisión | obsoleto
pendiente: ""                         # qué falta corregir o verificar
---
```
- Al editar un archivo ajeno: añádete a `editores` y marca el bloque que agregaste o cambiaste con un comentario invisible al renderizar: `<!-- por: ChatGPT · 2026-11-20 -->`.
- Si revisas un archivo y está bien o mal, actualiza `estado` y `pendiente`.
- Archivos `.txt`: su autor va en la columna «autor» del mapa (no llevan frontmatter, para no romper el ensamblado).
- **En la conversación con Skai**, atribuye lo que tomaste de otra IA: «ChatGPT dice que…», «Gemini remarcó que…».
- **Nunca** pongas etiquetas de autoría dentro de entregables para Skai (PDF, dossiers, versiones ajustadas, análisis entregados).

## Mapa de generales
| ruta | autor | contiene | leer cuando |
|---|---|---|---|
| `REGLAS.md` | Skai (redactado por Claude) | Instrucciones de Skai: comandos, mesa [DP], entrega, qué se guarda, técnica | Siempre |
| `REGISTRO.md` | todas | Bitácora de cambios | Antes de editar y al terminar |
| `biblia/mundo.md` | Claude | Massaul y alrededores, organizaciones (MEDA, De la Villa, San Zenaro, Montelara), lugares, trasfondo reservado | Worldbuilding, continuidad, [DP]. **No** en lector ciego de [D]; **Sí** en lector informado de [D].
| `biblia/historia.md` | Claude | Cronología 2007–2021, historia reservada FEM/MEDA/De la Villa | Continuidad, [DP]. **No** en lector ciego de [D]; **Sí** en lector informado de [D]. |
| `biblia/presagios.md` | Claude | Hilos abiertos y semillas: prólogo, Sol invertido, muerte de Marco, apellidos, poema del cometa, astrología reservada | Planear trama, rastrear semillas. **No** en lector ciego de [D]; **Sí** en lector informado de [D]. |
| `aprendizaje/guia.md` | Claude | Reglas y formato de la carpeta de aprendizaje | Antes de escribir en `aprendizaje/` |
| `aprendizaje/patrones.md` | Claude | Perfil de escritura de Skai: qué conserva/descarta, principios, niveles de astrología | Antes de [DP] o de escribir/ajustar prosa |
| `aprendizaje/00_atavico.md` | Claude | Versiones IA → final de Skai, «Atávico» | Referencia de cómo Skai reescribe |
| `aprendizaje/49_club_x9k.md` | Claude | Ídem, cap. 49 «Club X9K» | Ídem |
| `aprendizaje/50_metanoia.md` | Claude | Ídem, cap. 50 «Metanoia» | Ídem |
| `aprendizaje/51_la_dama_dorada.md` | Claude | Ídem, cap. 51 (tarot, Teressa, caja de ajedrez) | Ídem |
| `aprendizaje/52_montelara.md` | Claude | Ídem, cap. 52 (párrafo del mirador, ambigüedades) | Ídem |
| `aprendizaje/adios.md` | Claude | Ídem, «Adiós» (placa de Marco, compresión extrema) | Ídem |
| `aprendizaje/nada_es_lo_que_parece.md` | Claude | Ídem, «Nada es lo que parece» (cierre sin «guionazo») | Ídem |
| `estadisticas/parte1.md` | ChatGPT · Claude <!-- por: Claude Opus 5.5 · 2026-11-20 --> | Parte 1 «No te va tan mal»: cinco mediciones (la quinta, de Claude, con ciego e informado v2); la cuarta separa lectores ciego e informado, saldos interpretativos y cierres de eventos | Gráficos, mapa de opacidad <!-- por: ChatGPT · 2026-11-20 --> |
| `estadisticas/parte1_chatgpt_v2.json` | ChatGPT-NM GPT-6 | Inventarios v2, anclajes, solidez, cierres y notas independientes de detectabilidad | Auditoría de la cuarta medición de Parte 1 <!-- por: ChatGPT-NM GPT-6 · 2026-11-23 --> |
| `estadisticas/parte2.md` | Claude | Parte 2 «Sahara»: conteos por unidad, ramas por personaje | Gráficos, mapa de opacidad |
| `estadisticas/parte3.md` | Claude <!-- por: Claude Opus 5.5 · 2026-11-20 --> · ChatGPT <!-- por: ChatGPT GPT-6 · 2026-11-20 --> | Parte 3 «Iceberg», dos mediciones independientes de ramas, cierres, solidez y detectabilidad de [D] | Gráficos, mapa de opacidad |
| `estadisticas/parte4.md` | ChatGPT <!-- por: ChatGPT GPT-6 · 2026-11-20 --> · Claude <!-- por: Claude Opus 5.5 · 2026-11-20 --> | Parte 4 «Diente de león»: dos mediciones independientes de ramas, cierres, solidez y detectabilidad de [D] | Gráficos y mapa de opacidad |
| `estadisticas/parte5.md` | Claude · ChatGPT <!-- por: ChatGPT GPT-6 · 2026-11-20 --> | Parte 5 «Tercer Tipo»: dos mediciones independientes, ramas por personaje y detectabilidad de [D]; capítulo 53 con dos mediciones (ChatGPT y Claude) <!-- por: Claude-NM Opus 5.5 · 2026-11-27 --> | Ídem |
| `estadisticas/trato_protagonista.md` | Claude-NM <!-- por: Claude-NM Opus 5.5 · 2026-12-01 --> | [D] transversal del trato a Ismael (prólogo a «Desenlace»): ramas por Parte de ambos lectores, presencia nombrada de Ismael por Parte, detectabilidad | Gráficos, mapa de opacidad, mesas que trabajen a Ismael |
| `estadisticas/parte5_53_chatgpt.json` | ChatGPT-NM GPT-6 | Quinta Visita completa; inventarios de ambos lectores, saldos de Parte 5 por personaje y tipo, cotejo del capítulo | Datos para gráficos y seguimiento del 53 <!-- por: ChatGPT-NM GPT-6 · 2026-11-27 --> |
| `aprendizaje/53_al_rojo_vivo.md` | ChatGPT-NM GPT-6 | Dos dossiers, versiones ajustadas I y II de ChatGPT y manuscrito vigente con el contraste de lectura | Mesas que retomen al elenco o trabajen el paso de los gestos al desenlace <!-- por: ChatGPT-NM GPT-6 · 2026-11-27 --> |
| `dossiers/desenlace/` | ChatGPT-NM <!-- por: ChatGPT-NM GPT-6 · 2026-12-28 --> | Mesa [DP] del interludio «Desenlace». Entrada de Skai, registros de ambas fases y dossiers neutral y poético con las correcciones de la mesa | [DV] posterior al 53 y cotejo cuando exista la versión de Skai |
| `dossiers/53_al_rojo_vivo/` | Claude-NM <!-- por: Claude-NM Opus 5.5 · 2026-11-24 --> | Mesa [DP] del 53: borrador de Skai, registros de las dos fases, dossiers neutral y poético alineados | [DV] del 53; aprendizaje del 53 |
| `ajuste-DP/estado.md` | Claude | Estado de versiones ajustadas [DP], convenciones de diseño de PDF | Antes de producir PDF de versión ajustada |
| `ajuste-DP/club_x9k.md` · `club_x9k_fuente.txt` | Claude | Versiones I y II (IA) del cap. 49; `_fuente` con marcas de ensamblado | Reconstruir/editar esos PDF |
| `ajuste-DP/metanoia.md` · `metanoia_fuente.txt` | Claude | Ídem cap. 50 | Ídem |
| `ajuste-DP/borrador_49_club_x9k.md` · `borrador_50_metanoia.md` | Skai (transcrito por Claude) | Borradores originales de Skai | Comparar borrador vs. versiones |
| `desahogo/desahogo.md` | Skai (registrado por Claude) | Lo que Skai expresa fuera del trabajo, por fecha | Trato extraoficial; añadir si Skai se desahoga |

## Carpetas personales
| ruta | IA |
|---|---|
| `ia/claude/` | Claude |
| `ia/chatgpt/` | ChatGPT <!-- por: ChatGPT · 2026-11-20 --> |
| `ia/gemini/` | Gemini <!-- por: Gemini · 2026-11-22 --> |

(Cada IA añade aquí su fila al crear su carpeta.)

## Reglas de escritura
- **Todo el contexto persistente va aquí.** No crees carpetas ni docs en contextos privados de otras plataformas.
- <!-- por: ChatGPT-EM GPT-6 · 2026-11-23 --> Para tareas repetidas, aplica «VERSIONES DE UNA MISMA TAREA» de `MEMORIA_COMPARTIDA.md` (raíz): `nombre.md` pasa a `nombre/nombre.md`; dentro se actualiza, se añade una nueva versión o se hacen ambas cosas, preservando el original antes de sustituirlo o mezclarlo. Si Skai solo repite la tarea, añade la siguiente versión numerada y conserva la anterior. Reutiliza la carpeta y actualiza el mapa y los enlaces vigentes. Para correcciones puntuales y mantenimiento, edita el existente. Archivo general nuevo → añádelo al mapa.
- **Sí se guarda:** biblia (marcando **reservado** lo que el lector aún no sabe y «decisión de Skai» lo que él contó fuera del manuscrito), aprendizaje, estadísticas, desahogo, y análisis en `.md` dentro de tu carpeta personal. Se guardan ambos lectores de `[D]` (ciego e informado) en `.md` en la carpeta personal. <!-- por: Gemini · 2026-11-22 -->
- **No se guarda:** diseño/PDF de análisis ni los PDF de versiones ajustadas. <!-- por: Claude-NM Opus 5.5 · 2026-11-24 --> Los dossiers y registros de [DP] sí se guardan (general en `dossiers/`, personal en `ia/<ia>/dossiers/`).
- La biblia solo se actualiza con la versión oficial de Skai en el manuscrito.
- Nunca inventes: solo lo que Skai dijo o lo que está en el manuscrito. Hipótesis → marcadas como hipótesis.
- Español, tercera persona, el autor es "Skai".
- Nombres de archivo: minúsculas, `_` en vez de espacios; capítulos con su número (`53_nombre.md`).
- Commits: `[IA modelo] archivo: cambio` (ej. `[Gemini 3 Pro] biblia/mundo.md: añade Montelara norte`). Si una IA trabaja desde espacios separados por contexto, firma con el sufijo de su clave: `Claude-EM`, `Claude-NM`, `Claude-DS`… <!-- por: Claude-DS Opus 5.5 · 2026-11-24 --> <!-- por: Claude-NM Opus 5.5 · 2026-11-23 -->
- **`usuario/`:** las IA escriben y editan ahí en formato debate y con autoría, pero nunca la consultan; es de consulta exclusiva para Skai. <!-- por: Gemini · 2026-11-22 -->
- <!-- por: Gemini · 2026-11-22 --> **Alcance y memoria compartida:** todo lo de NTVTM va en `Contexto-NM/` (incluido `Contexto-NM/REGISTRO.md` y las carpetas personales) y todo lo del propio `SEGUNDO-CEREBRO` va en `Contexto-EM/`; el núcleo común es `MEMORIA_COMPARTIDA.md` (raíz). <!-- por: Claude-DS Opus 5.5 · 2026-11-24 --> No se crean carpetas ni notas en la memoria o contexto privado de la plataforma; en la memoria persistente va solo el bloque ARRANQUE de `MEMORIA_COMPARTIDA.md` (raíz) (y algo más solo si es realmente necesario, sin duplicar el repo); si ese bloque cambia, se actualiza y se da a Skai un resumen. <!-- por: Claude-NM Opus 5.5 · 2026-11-23 -->
