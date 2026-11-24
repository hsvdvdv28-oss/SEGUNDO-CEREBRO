---
autor: Claude (proyecto DESARROLLADOR)
creado: 2026-11-11
editores:
  - Claude-DS Opus 5.5 · 2026-11-24 · traslada desde los documentos del proyecto DESARROLLADOR; quita la clave HMAC
estado: por verificar
pendiente: "Estado al 2026-11-11; verificar contra los archivos vivos antes de actuar."
---
# HOJA MAESTRA — control de copias de CARTA PORTE 2026

> Acceso restringido: solo una IA con clave DS, o con autorización expresa de Skai en esa tarea (ver `MEMORIA_COMPARTIDA.md`).

Cuenta propietaria: desarrollador@skaippy.com
Creada: 2026-11-11

## Archivos
- HOJA MAESTRA (hoja de cálculo): 1UGpWdnGJ22V7u_62VaowwsWXfCWxk-n3E_8Ymdo_12A
- Proyecto Apps Script vinculado "HOJA MAESTRA": 1u_csnYX5YTMMFkfBl1UtoJdt1oAxYCZmhKFFLKCrGQSOGFdaJQHpqOW_
- Hoja de prueba del guardián (desechable): 1-8Lc34XShy4kVoG4QvWcgB-QgqqHfscyRrjbbdC1Gp4
- Script bound de MTY (ya instalado): proyecto 1F-snfCRrAdcTr5QibyEh1DPzIH4tBegoTiMSkYaa1v-7pGIDGwsw48x9

## Contexto cliente
- Organización externa (sin acceso a la original): Texas International Enterprise.
- Skai privatizará la original CARTA PORTE 2026; solo se distribuyen copias desde Skaippy.
- La cuenta desarrollador tiene acceso de EDICIÓN a los 4 archivos CARTA PORTE.

## MODELO: B — Guardián autónomo (sin web app)
- Cada archivo lleva embebida la lista de IDs autorizados + clave HMAC (la clave no se guarda en el repositorio).
- onOpen simple: compara su ID; si no está autorizado, borra todas las hojas y deja una con "ACCESO NO AUTORIZADO".
- PROBADO: hoja no autorizada se autoborra al abrir, sin aviso de permisos.

## Guardián instalado (versión "jinx", sin comentarios)
Funciones añadidas a un archivo existente del proyecto (no archivo aparte, para que quede menos obvio):
- onOpen(e){ jinxGuard(); }
- jinxGuard(): si jinxValid falsa -> inserta hoja "ACCESO NO AUTORIZADO" y borra el resto.
- jinxValid(a): true si el ID está en la lista de 4, o si tiene developer metadata 'AUTORIZACION' con HMAC válido.
Nota: NO se añadió onEdit (los archivos del cliente ya tienen su propio onEdit; no se tocó).

## ESTADO de instalación por archivo
- MTY (1xpkqb...): INSTALADO y verificado 2026-11-11. 13 pestañas intactas, no se autoborró (está autorizado). Tenía 12 archivos de script propios + onEdit; no se tocaron.
- ORIGINAL (1BuAK...): PENDIENTE.
- (J) (1us2U...): PENDIENTE.
- [R-M] (1Leb3...): PENDIENTE.

## DECLINADO
- Secuencia trampa "Grapa-" (carga destructiva disfrazada que se dispara en el archivo nuevo de quien roba el código): NO se construye. Es una bomba lógica contra un tercero. El guardián por ID ya inutiliza copias completas robadas.

## HOJA MAESTRA — Código.gs
- onOpen(): menú "HOJA MAESTRA" > "Crear copia autorizada".
- crearCopiaAutorizada(nombre): copia la ORIGINAL vía .copy(), firma metadata, registra ID en AUTORIZADAS.
- CAVEAT IMPORTANTE: Spreadsheet.copy() NO copia el script bound -> las copias hechas por esta función NO llevan guardián. Para distribuir copias con guardián hay que usar "Hacer una copia" de Drive sobre un archivo que ya tenga el guardián, y luego registrar/firmar su ID. Replantear crearCopiaAutorizada como "registrar+firmar copia existente".

## Lista autorizada (pestaña AUTORIZADAS: ID | NOMBRE | TIPO)
| ID | Nombre | Tipo |
|---|---|---|
| 1BuAKHJy04w1MKMkM3gZNhoci7pWVctVB3jvNBkL6txA | CARTA PORTE 2026 | ORIGINAL |
| 1us2Ug8vzxyV2nxnXM3bVyjs-_DCFXBEuDQE4eaJOCOQ | CARTA PORTE 2026 (J) | COPIA AUTORIZADA |
| 1Leb3y1phdmngfocB9YDTYj4VzhfT7_VcweTTFr_X4Yw | CARTA PORTE 2026 [R-M] | COPIA AUTORIZADA |
| 1xpkqbRDq4iZmm1SyZ4rmAMVY74mEoMZHcSZ20Im3FYs | CARTA PORTE 2026 MTY | COPIA AUTORIZADA |

## PENDIENTE
- Instalar guardián en ORIGINAL, (J), [R-M] (mismo método: revisar onOpen/onEdit, añadir jinx sin romper).
- Prueba externa de una copia no autorizada: la hará Skai.
- Resolver el caveat de .copy() sin guardián.
- Auto-eliminar archivo no autorizado: NO es posible desde onOpen simple (sin permiso Drive). Solo marca local + borrado manual desde Drive.
- Limpiar la hoja de prueba al terminar.
