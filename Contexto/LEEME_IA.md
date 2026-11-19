# LEEME_IA — punto de entrada para cualquier IA

**Proyecto:** NTVTM, novela en proceso de **Skai** (autor). **Este repo es la memoria compartida** entre todas las IA que colaboran con él: lo que una aprende, la siguiente lo hereda.
**Fuente de verdad de la trama:** el manuscrito (Google Doc "NTVTM En proceso", ID `1FYfEWldWyDCJPzdgATJxxveaeW1uhN4iWoEUrjTZyME`). Si `Contexto/` contradice al manuscrito, gana el manuscrito y se corrige `Contexto/`.

## Protocolo (orden de lectura)
1. Este archivo (mapa).
2. `REGLAS.md` — cómo trabaja Skai: comandos `[D]`, `[DP]`, `[F]`, entrega, técnica de escritura. Obligatorio antes de producir cualquier cosa.
3. Solo los archivos que la tarea necesita (tabla abajo). No leas todo.
4. Al terminar: actualiza lo que cambió y añade una línea en `REGISTRO.md`.

## Mapa
| ruta | contiene | leer cuando |
|---|---|---|
| `REGLAS.md` | Instrucciones de Skai: comandos, mesa [DP], entrega, qué se guarda, técnica | Siempre |
| `REGISTRO.md` | Bitácora de cambios hechos por IA | Antes de editar (ver qué cambió) y al terminar |
| `biblia/mundo.md` | Massaul y alrededores, organizaciones (MEDA, De la Villa, San Zenaro, Montelara), lugares, trasfondo reservado | Worldbuilding, continuidad, [DP]. **No** en análisis [D]/[F] |
| `biblia/historia.md` | Cronología 2007–2021, historia reservada FEM/MEDA/De la Villa | Continuidad, [DP]. **No** en análisis |
| `biblia/presagios.md` | Hilos abiertos y semillas: prólogo, Sol invertido, muerte de Marco, apellidos, poema del cometa, astrología reservada | Planear trama, rastrear semillas. **No** en análisis |
| `aprendizaje/guia.md` | Reglas y formato de la carpeta de aprendizaje | Antes de escribir una entrada en `aprendizaje/` |
| `aprendizaje/patrones.md` | Perfil de escritura de Skai: qué conserva/descarta, principios, niveles de astrología | Antes de [DP] o de escribir/ajustar prosa |
| `aprendizaje/00_atavico.md` | Versiones IA → final de Skai, cap. «Atávico» | Referencia de cómo Skai reescribe |
| `aprendizaje/49_club_x9k.md` | Ídem, cap. 49 «Club X9K» | Ídem |
| `aprendizaje/50_metanoia.md` | Ídem, cap. 50 «Metanoia» | Ídem |
| `aprendizaje/51_la_dama_dorada.md` | Ídem, cap. 51 (tarot, Teressa, caja de ajedrez) | Ídem |
| `aprendizaje/52_montelara.md` | Ídem, cap. 52 (párrafo del mirador, ambigüedades) | Ídem |
| `aprendizaje/adios.md` | Ídem, «Adiós» (placa de Marco, compresión extrema) | Ídem |
| `aprendizaje/nada_es_lo_que_parece.md` | Ídem, «Nada es lo que parece» (cierre sin «guionazo») | Ídem |
| `estadisticas/parte2.md` | Parte 2 «Sahara»: conteos por unidad, ramas por personaje | Gráficos, mapa de opacidad |
| `estadisticas/parte5.md` | Parte 5: conteos, ramas por personaje, detectabilidad de [D] | Ídem |
| `ajuste-DP/estado.md` | Estado de las versiones ajustadas [DP], convenciones de diseño de PDF | Antes de producir PDF de versión ajustada |
| `ajuste-DP/club_x9k.md` · `_fuente.txt` | Versiones I y II (IA) del cap. 49; `_fuente` con marcas de ensamblado | Reconstruir/editar esos PDF |
| `ajuste-DP/metanoia.md` · `_fuente.txt` | Ídem cap. 50 | Ídem |
| `ajuste-DP/borrador_49_club_x9k.md` · `borrador_50_metanoia.md` | Borradores originales de Skai | Comparar borrador vs. versiones |
| `desahogo/desahogo.md` | Lo que Skai expresa fuera del trabajo, por fecha | Trato personal/extraoficial; añadir si Skai se desahoga |

## Reglas de escritura en este repo
- **Todo el contexto persistente va aquí.** No crees carpetas ni docs en el contexto de proyectos de claude.ai ni en otro sitio.
- Cada tema tiene un archivo: **edita el existente** antes de crear uno nuevo. Archivo nuevo → añádelo a la tabla de arriba.
- **Sí se guarda:** biblia (marcando **reservado** lo que el lector aún no sabe y «decisión de Skai» lo que él contó fuera del manuscrito), entradas de aprendizaje, datos para estadísticas, desahogo.
- **No se guarda:** texto ni diseño de análisis [D]/[F] ni dossiers de [DP] (se entregan en la sesión).
- La biblia solo se actualiza con la versión oficial de Skai en el manuscrito, nunca con borradores ni versiones IA.
- Nunca inventes: escribe solo lo que Skai dijo o lo que está en el manuscrito. Hipótesis → marcadas como hipótesis.
- Español, tercera persona, el autor es "Skai".
- Nombres de archivo: minúsculas, `_` en vez de espacios; capítulos con su número (`53_nombre.md`).
- Commits: `[agente] archivo: cambio` (ej. `[GPT-5] biblia/mundo.md: añade Montelara norte`).
