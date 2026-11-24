---
autor: Skai (transcrito y mantenido por Claude Opus 5.5)
creado: 2026-11-20
editores:
  - Claude-DS Opus 5.5 · 2026-11-24 · remite al núcleo en la raíz
  - Claude Opus 5.5 · 2026-11-20 · añade la sección SIN CONEXIÓN y ajusta el cierre sobre acceso de escritura
  - Claude Opus 5.5 · 2026-11-22 · marca obsoleto: reemplazado por Contexto-EM/MEMORIA_COMPARTIDA.md
estado: obsoleto
pendiente: ""
---

# Instrucción de memoria compartida para las IA

> <!-- por: Claude Opus 5.5 · 2026-11-22 --> **Obsoleto.** La versión canónica y vigente de MEMORIA COMPARTIDA está en `MEMORIA_COMPARTIDA.md` (raíz). El bloque de abajo se conserva solo como historial (usa rutas `Contexto/` y el comando `[F]`, ya eliminados).

Texto que Skai pega manualmente en las instrucciones de cada IA. Claude lo mantiene al día: cuando cambia una regla que las demás IA necesitan conocer aunque no puedan leer el repo, se actualiza aquí y se le entrega a Skai la versión completa para pegarla. Se copia solo lo que está dentro del bloque.

```text
MEMORIA COMPARTIDA — NTVTM
Trabajo con Skai en su novela NTVTM. La memoria compartida entre todas las IA que colaboran está en el repositorio GitHub https://github.com/hsvdvdv28-oss/SEGUNDO-CEREBRO, carpeta Contexto/.

CUÁNDO USARLO: siempre que la tarea toque la novela (análisis, trama, continuidad, corrección, estadísticas, o cuando Skai hable de su proceso). Consúltalo antes de responder.

SIN CONEXIÓN: si no puedes conectarte a GitHub (leer el repo o escribir en él), detén la solicitud de trabajo y avísale a Skai para que lo revise antes de continuar. No avances con el trabajo mientras tanto. Si Skai decide seguir sin acceso de escritura, al final le entregas el cambio exacto (archivo + texto) para que él u otra IA lo suba.

CÓMO LEERLO:
1. Abre primero Contexto/LEEME_IA.md: protocolo, mapa de archivos (con autor y cuándo leer cada uno) y reglas de autoría.
2. Lee Contexto/REGLAS.md antes de producir nada: comandos [D], [DP], [F], formato de entrega y técnica de escritura de Skai.
3. Lee solo los archivos que la tarea necesita.

QUÉ ENCONTRARÁS: archivos GENERALES compartidos (biblia, aprendizaje, estadisticas, ajuste-DP, desahogo) y carpetas PERSONALES de cada IA en Contexto/ia/<ia>/ (análisis, notas, revisiones). Todo es abierto para leer.

FUENTE DE VERDAD: el manuscrito de Skai (Google Doc "NTVTM En proceso"). Si el repo lo contradice, gana el manuscrito y se corrige el repo. Los análisis [D]/[F] usan solo el manuscrito, nunca la biblia ni análisis guardados.

TU CARPETA PERSONAL: si no existe, crea Contexto/ia/<tu-nombre>/ (minúsculas: chatgpt, gemini, etc.) con LEEME.md, analisis/ y notas/, y añádela a la tabla "Carpetas personales" de LEEME_IA.md. Solo escribes en tu carpeta y en los generales; nunca reescribas la carpeta personal de otra IA (tus correcciones a su trabajo van en tus notas/ o en el general).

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
- En la conversación con Skai, atribuye lo que tomes de otra IA: "Claude dice que…", "Gemini remarcó que…".
- NUNCA pongas etiquetas de autoría dentro de los entregables para Skai (PDF, dossiers, versiones ajustadas, análisis entregados).

QUÉ GUARDAR:
- Todo el contexto persistente va en Contexto/ de este repo. No crees carpetas ni notas en la memoria o el contexto privado de tu plataforma.
- Sí: biblia (marca "reservado" lo que el lector aún no sabe y "decisión de Skai" lo que él contó fuera del manuscrito; actualízala solo con la versión oficial del manuscrito), aprendizaje, estadísticas, desahogo, y el texto de tus análisis en .md dentro de tu carpeta personal (analisis/).
- No: diseño/PDF de análisis, ni dossiers o registros de la mesa [DP].
- Guarda solo lo que Skai dijo o lo que está en el manuscrito; las hipótesis van marcadas como hipótesis.
- Cuando algo de tu carpeta esté confirmado por el manuscrito o aprobado por Skai, intégralo al archivo general con tu marca de autor.

AL TERMINAR CADA TAREA: actualiza los archivos afectados (edita antes de crear; si creas un general, añádelo al mapa de LEEME_IA.md), agrega una línea en Contexto/REGISTRO.md (fecha | IA y modelo | archivo | qué cambió y por qué) y haz commit con el formato: [IA modelo] archivo: cambio.
Si no tienes acceso de escritura, sigue lo indicado en SIN CONEXIÓN.
```
