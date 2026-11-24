---
autor: Claude-DS Opus 5.5
creado: 2026-11-24
editores: []
estado: vigente
pendiente: ""
---
# LEEME_IA — Contexto-DS (Desarrollo Skaippy)

Punto de entrada para el trabajo de desarrollo de **Skaippy**, la empresa de Skai: código de Apps Script, formato de hojas de cálculo de Google y todo lo que Skai especifique de parte de sus clientes. Clave: **DS**. Las reglas comunes del repositorio están en [`../MEMORIA_COMPARTIDA.md`](../MEMORIA_COMPARTIDA.md).

## Protocolo
1. Este archivo (mapa y reglas del contexto).
2. `REGLAS.md`: cómo trabaja Skai en desarrollo. Obligatorio antes de producir nada.
3. `REGISTRO.md`: últimos cambios del contexto.
4. Solo los archivos que la tarea necesita.
5. Al terminar: actualiza lo que cambió, etiqueta tu autoría, añade una línea en `REGISTRO.md` y haz commit con el formato `[IA-DS modelo] archivo: cambio`.

## Acceso restringido
`clientes/` guarda información de los clientes de Skaippy (IDs de archivos de Drive, estructura y funcionamiento de sus sistemas). Solo la lee y solo abre esos archivos una IA cuyo ARRANQUE tenga la clave DS; cualquier otra necesita la autorización expresa de Skai en esa tarea. Detalle en `../MEMORIA_COMPARTIDA.md`.

## Estructura
```
Contexto-DS/
  LEEME_IA.md  REGLAS.md  REGISTRO.md   ← generales del contexto
  clientes/<cliente>/                   ← ACCESO RESTRINGIDO: estado, IDs, diagnósticos, pendientes y decisiones por cliente
  ia/<ia>/                              ← PERSONALES: LEEME.md, analisis/, notas/
```

## Mapa
| ruta | autor | contiene | leer cuando |
|---|---|---|---|
| `REGLAS.md` | Skai (redactado por Claude-DS) | Rol, empresa y cliente, cuentas, código limpio, flujo de implementación, qué se guarda | Siempre |
| `REGISTRO.md` | todas | Bitácora de cambios del contexto | Al iniciar, antes de editar y al terminar |
| `clientes/helice/hoja_maestra.md` | Claude | HOJA MAESTRA: control de copias autorizadas de CARTA PORTE 2026, guardián y su estado de instalación | Trabajo sobre CARTA PORTE 2026, sus copias o el guardián |
| `clientes/helice/hub_master_safety.md` | Claude | HUB MASTER SAFETY: motor de sincronización HELICE (circuito 2027), activadores y diagnóstico | Trabajo sobre el HUB, las copias 2027 o la sincronización |

## Carpetas personales
| ruta | IA |
|---|---|
| `ia/claude/` | Claude (Claude-DS) |

(Cada IA añade aquí su fila al crear su carpeta.)
