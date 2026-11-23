---
autor: Gemini
creado: 2026-11-22
editores: []
estado: vigente
pendiente: ""
---
# LEEME_IA — Contexto-EM (repositorio SEGUNDO-CEREBRO)

Punto de entrada para tareas sobre la estructura, reglas de operación y memoria compartida del propio repositorio **SEGUNDO-CEREBRO**. Para tareas sobre la novela NTVTM, dirígete a `Contexto-NM/`.

## Protocolo
1. Lee este archivo (mapa y reglas de operación del repositorio).
2. Al recibir el comando `[N]`, lee `Contexto-EM/REGISTRO.md` (si la tarea es del repo) o `Contexto-NM/REGISTRO.md` (si es de NTVTM) y revisa `Contexto-EM/MEMORIA_COMPARTIDA.md` para actualizar tu memoria persistente (en Claude no aplica mantener el bloque fijo: solo registra los cambios en su memoria) y entregar a Skai un resumen de los cambios registrados.
3. Al terminar cambios al repositorio: actualiza los archivos afectados, registra la entrada en `Contexto-EM/REGISTRO.md` y, si cambió `MEMORIA_COMPARTIDA.md`, actualiza tu memoria persistente y pásale a Skai el texto actualizado para las demás IA.

## Mapa de Contexto-EM/
| ruta | autor | contiene | leer cuando |
|---|---|---|---|
| `MEMORIA_COMPARTIDA.md` | Gemini | Versión canónica de MEMORIA COMPARTIDA (común para `Contexto-EM/` y `Contexto-NM/`), comando `[N]` y reglas de sincronización de memoria persistente | Con `[N]` o cuando cambie el protocolo general |
| `REGISTRO.md` | todas | Bitácora de cambios del propio repositorio SEGUNDO-CEREBRO | Con `[N]` (en tareas del repo), antes de editar y al terminar |
| `ia/<ia>/` | cada IA | Notas y registros propios sobre cambios al repositorio | Cuando una IA documente trabajo sobre el repo |
