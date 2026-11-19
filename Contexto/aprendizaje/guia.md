---
autor: Claude (sesiones del proyecto claude.ai)
creado: 2026-11-16
editores: []
estado: vigente
pendiente: ""
---

# NTVTM · Aprendizaje — guía de la carpeta

## Propósito
Que los próximos dossiers y versiones ajustadas se acerquen a cómo escribiría Skai el capítulo o fragmento del momento.

Para eso se registra, capítulo por capítulo, el recorrido de cada propuesta: **dossier → versión ajustada (IA) → versión final de Skai** en el manuscrito.

La carpeta no evalúa el capítulo; eso lo hace el análisis. Lo que hace es medir la distancia entre lo que propusieron la mesa y la IA y lo que Skai terminó escribiendo. Esa distancia se convierte en criterios para la siguiente mesa.

## Uso en la mesa [DP]
- **Al abrir la mesa** reciben `patrones.md` los desarrolladores de ambas fases, el crítico y el guardián. Sobre todo les sirven el perfil de escritura de Skai y la aplicación.
- **El crítico** usa el perfil como contrapeso: señala cuándo una propuesta se aleja de lo que Skai suele conservar o se parece a lo que suele descartar. El perfil orienta, no veta. Skai sigue teniendo la última palabra y puede romper su propio patrón.
- **En la versión ajustada**, el perfil guía la extensión, la apertura y el cierre, la densidad de ecos, el diálogo y el registro.
- Las entradas completas (`NN_titulo.md`) se consultan solo cuando el capítulo nuevo toca a los mismos personajes, escenarios o motivos.

## Cuándo se abre una entrada
- Cuando Skai pide el análisis ([D] o [F]) de un capítulo que pasó por [DP] y que ya está escrito en el manuscrito. Sin capítulo final no hay entrada.
- **Regla del [D]:** si la unidad pasó por [DP], el [D] deja en la entrada la lista de lo que notó cada lector, en tres grupos: ambos, solo el atento y solo el de corrido.

## Fuentes, por orden de autoridad
1. **Capítulo final** en el manuscrito: la única versión oficial.
2. **Análisis solicitado** por Skai para ese capítulo, con sus listas de detectabilidad.
3. **Versiones ajustadas I y II** (IA).
4. **Dossiers** neutral y poético, con sus discrepancias abiertas.
5. **Borrador, arranque o indicaciones** de Skai, cuando existan.

Los dossiers no viven en las carpetas del proyecto. Se recuperan de la sesión de la mesa o del Drive de Skai, donde suelen quedar copias de los dossiers y de los PDF de las versiones. Si falta una fuente, la ficha lo dice y se trabaja con lo que haya, sin reconstruir de memoria.

## Archivos
- `guia.md`: este documento.
- `patrones.md`: el perfil de escritura de Skai y la síntesis entre capítulos. Es lo que recibe la mesa.
- `NN_titulo.md`: una entrada por unidad, por ejemplo `51_la_dama_dorada.md`. Los fragmentos sin número van con su título, por ejemplo `adios.md`.

## Formato de cada entrada
1. **Ficha.** Unidad, posición, fecha de la mesa, fecha de la versión final, fuentes disponibles y ausentes.
2. **Recorrido por elemento.** Una fila por cada propuesta relevante: escena, gesto, línea, eco, semilla, dato de continuidad o decisión de estructura. Cada fila dice:
   - qué proponía el dossier, y cuál de los dos;
   - cómo lo resolvió la versión ajustada (I, II o ambas);
   - cómo quedó en la versión de Skai;
   - su estatus.
3. **Desvíos de la IA.** Lo que la versión ajustada añadió, omitió o cambió respecto del dossier, y qué hizo Skai con ello.
4. **Añadidos de Skai.** Lo que aparece en el capítulo final sin venir de la mesa ni de la IA.
5. **Oficio.** Extensión comparada, orden de escenas, apertura y cierre, proporción de diálogo, nombres y pronombres, densidad de ecos y registro: cuánto sobrevive de la I y cuánto de la II.
6. **Cruce con el análisis.** Qué notó cada lector ciego (la lista del [D]) y cuánto de eso venía de la mesa. También las ramas que el análisis abrió sobre material nacido en la mesa.
7. **Aprendizajes.** Cada uno con su certeza y las entradas que lo sostienen.
8. **Para la próxima mesa.** Qué cambiarían el dossier y la versión ajustada para quedar más cerca de este capítulo final.
9. **Datos.** Conteo de elementos por estatus y por origen (dossier neutral, dossier poético, versión I, versión II, Skai), para gráficos.

## Estatus de un elemento
- **Conservado**: llega al manuscrito sin cambio de función.
- **Transformado**: llega con otra forma, otro portador u otro peso.
- **Desplazado**: sale de este capítulo y aparece, o queda reservado, en otro lugar.
- **Descartado**: no llega.
- **Añadido por Skai**: no venía de la mesa ni de la IA.
- **Sin resolver**: no se puede determinar con las fuentes disponibles.

## Certeza de un aprendizaje
- **Declarado**: Skai lo dijo. Es lo único que puede pasar a la memoria del proyecto.
- **Observado**: el texto lo muestra. Siempre se citan las entradas que lo sostienen.
  - Con dos o más entradas, es patrón.
  - Con una sola, es provisional. Puede entrar al perfil solo si la regla se refiere a algo que únicamente esa entrada permite medir, como el paso dossier → final. En ese caso se cita la entrada y se revisa con la siguiente.
- **Hipótesis**: el motivo de un cambio, o una lectura entre varias posibles. Va en su propia sección, no en el perfil.

Se anota primero el cambio y después su motivo. El porqué solo deja de ser hipótesis cuando Skai lo dice.

## Reglas
- Español, tercera persona. El autor se nombra «Skai». Contención tonal, sin términos inflados.
- No se copia texto del capítulo, de los dossiers ni de las versiones ajustadas. Bastan unas palabras para ubicar cada elemento.
- Las entradas pueden mencionar la trama porque son archivos de carpeta. `patrones.md` se mantiene en oficio y técnica, para que pueda viajar a cualquier mesa. Nada de trama pasa a la memoria; lo reservado sigue en la biblia.
- **Aislamiento.** Esta carpeta no se entrega a los lectores ciegos de [D] ni de [F].
- Las entradas no se reescriben al llegar un capítulo nuevo. Lo que se actualiza es `patrones.md`.
