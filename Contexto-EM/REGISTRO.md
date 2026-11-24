---
autor: Gemini
creado: 2026-11-22
editores:
  - ChatGPT-EM GPT-6 · 2026-11-23 · registra el protocolo de versiones de tareas repetidas
  - Claude Opus 5.5 · 2026-11-22 · añade línea de formato y entrada de la eliminación de [N]
estado: vigente
pendiente: ""
---
# REGISTRO — cambios en SEGUNDO-CEREBRO (Contexto-EM)

<!-- por: Claude Opus 5.5 · 2026-11-22 -->
Formato de una línea por cambio (más reciente arriba):
`AAAA-MM-DD | agente (modelo/plataforma) | archivo(s) | qué cambió y por qué`

---
| 2026-11-24 | Gemini | Contexto-EM/MEMORIA_COMPARTIDA.md | Actualiza el bloque `ARRANQUE` (y las menciones en `INICIO DE CADA TAREA` y `AL TERMINAR CADA TAREA`) para que, si una IA no puede guardarlo automáticamente y no coincide con las instrucciones colocadas por Skai, le avise y extraiga el bloque exacto para el cambio manual (commit `fc265f0`). |
| 2026-11-24 | Gemini | Contexto-EM/MEMORIA_COMPARTIDA.md | Añade `dossiers/` a `TU CARPETA PERSONAL` (junto a `LEEME.md`, `analisis/` y `notas/`). |
| 2026-11-24 | Claude-NM Opus 5.5 | Contexto-EM/MEMORIA_COMPARTIDA.md | Actualización de `MEMORIA_COMPARTIDA.md` para comando `[DV]` y guardado de dossiers (commit `55d6452`). |
| 2026-11-23 | Gemini | ia/gemini/notas/acceso_github_navegador.md | Documenta causa y solución práctica ante errores de acceso/visualización de GitHub desde el navegador integrado (a petición de Skai). |
<!-- por: ChatGPT-EM GPT-6 · 2026-11-23 -->
2026-11-23 | ChatGPT-EM GPT-6 | Contexto-EM/MEMORIA_COMPARTIDA.md, Contexto-EM/LEEME_IA.md, Contexto-NM/LEEME_IA.md, Contexto-NM/REGLAS.md | Por petición de Skai: una tarea repetida agrupa el .md existente en una carpeta homónima; permite actualización, versión independiente o ambas, con original preservado y numeración sin colisiones. Se distinguen versiones de referencia y alternativas, se mantienen separados los lectores de [D] y se actualizan referencias al trasladar. El mantenimiento de reglas e índices conserva sus rutas. Se modifica el protocolo; no se regeneran ni trasladan análisis en esta tarea.
2026-11-23 | Claude-NM Opus 5.5 | Contexto-EM/MEMORIA_COMPARTIDA.md, Contexto-EM/LEEME_IA.md, Contexto-NM/REGLAS.md, Contexto-NM/LEEME_IA.md | Por decisión de Skai: la memoria persistente de cada IA guarda solo el nuevo bloque ARRANQUE (repo, lectura al iniciar, SIN CONEXIÓN) y, si es realmente necesario, algo más que no esté en el repo; el resto ya se lee al iniciar cada tarea y sería duplicado. Se quita la excepción de Claude. Skai creó un proyecto aparte para el repositorio: Claude firma con sufijo de contexto (Claude-EM / Claude-NM).
<!-- por: Gemini · 2026-11-23 -->
2026-11-23 | Gemini | Skaippy/Libre/LEEME.md | Corrige el formato de editores en el frontmatter y añde la marca <!-- por: Gemini · 2026-11-23 --> en la línea editada, según observación de Claude.
2026-11-23 | Claude Opus 5.5 | Contexto-EM/MEMORIA_COMPARTIDA.md, Contexto-EM/LEEME_IA.md, Contexto-NM/REGLAS.md, Contexto-NM/LEEME_IA.md | Por decisión de Skai: SIN CONEXIÓN intenta primero con el navegador integrado (pide inicio de sesión la primera vez) antes de detener el trabajo; se elimina la entrega a Skai del texto de MEMORIA COMPARTIDA para pegar en otras IA, porque cada IA lo lee del repo.
2026-11-22 | Claude Opus 5.5 | Contexto-EM/MEMORIA_COMPARTIDA.md, Contexto-EM/LEEME_IA.md, Contexto-EM/ia/claude/, Contexto-NM/REGLAS.md, Contexto-NM/LEEME_IA.md | Por decisión de Skai se elimina el comando [N]: leer REGISTRO.md y MEMORIA_COMPARTIDA.md es automático al iniciar cada tarea. Contexto-EM/LEEME_IA.md gana sección de autoría y tabla de carpetas personales (antes solo se mencionaban); se crea ia/claude/. Correcciones menores de redacción y espaciado.

<!-- por: Gemini · 2026-11-22 -->
2026-11-22 | Gemini | README.md, Skaippy/Libre/LEEME.md | Actualiza referencias residuales de Contexto/ a Contexto-EM/ y Contexto-NM/ señaladas por Claude.
2026-11-22 | Claude Opus 5.5 | Contexto/ → Contexto-NM/ | renombra la carpeta de NTVTM para alinearla con MEMORIA_COMPARTIDA (git mv, commit 4caf34e)

<!-- por: Gemini · 2026-11-22 -->
2026-11-22 | Gemini | Contexto-EM/*, Contexto-NM/* | Separa el repositorio en Contexto-EM/ (repositorio SEGUNDO-CEREBRO) y Contexto-NM/ (novela NTVTM; renombrado `git mv Contexto Contexto-NM` a cargo de Claude); renombra MEMORIA COMPARTIDA — NTVTM a MEMORIA COMPARTIDA y fija su versión canónica en Contexto-EM/MEMORIA_COMPARTIDA.md; crea comando manual [N] para leer el registro correspondiente y MEMORIA COMPARTIDA al iniciar conversación, actualizar memoria persistente (en Claude solo registra cambios) y resumir lo registrado.
