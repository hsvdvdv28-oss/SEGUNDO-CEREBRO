---
autor: Claude (proyecto DESARROLLADOR)
creado: 2026-11-13
editores:
  - Claude-DS Opus 5.5 · 2026-11-24 · traslada desde los documentos del proyecto DESARROLLADOR; quita el correo de un empleado del cliente
estado: por verificar
pendiente: "Estado al 2026-11-13; verificar contra los archivos vivos antes de actuar."
---
# HUB MASTER SAFETY — estado del motor de sincronización (revisado 2026-11-13)

> Acceso restringido: solo una IA con clave DS, o con autorización expresa de Skai en esa tarea (ver `MEMORIA_COMPARTIDA.md`).

## Archivos
- HUB (MASTER SAFETY.xlsx): 1IsnlI_C44j3a3w_IWKMjUcu86mLpoIzG2KfvEtgqkNY
- Proyecto Apps Script vinculado ("Proyecto sin título"): 1mZZTrrGJCegpdU81_GoQNxgwn2x8Q05IWlp3n3ALhkeXI_pkgNCDGEzD
- Un solo archivo: MASTER SAFETY.gs (1809 líneas, 0 comentarios).
- Carpeta familia 2027: 1Hhi3MjomEkD3ZODo6IhFbO05_pkpDKKO

## HX (HELICE v2.1.9) — ya apunta a 2027
- HX.COPIAS: 1h0cmJZPX8aTrke6FFKcnTvBgk-ETBF7DGw3HjFbJYko (CARTA PORTE 2027), 1-RuQKSh47FithWlhmaCCXHO3qurG5nQqJ77p3vJRCR4 ([1]), 1ATcqcYMoQZmWDfDd9tJTzcajT4gN64RKjMr5vhR2pLM ([2]), 1d6FHD5LBBqc0qGYCaPwQaeY7Jr5MnuW5r9dS9eom60E ([3]).
- HX.RETIRADAS: los 4 de 2026 (1BuAK…, 1us2U…, 1Leb3…, 1xpkq…) + 1ehiEa… (otra [R-M]).
- Propiedad HX_CIRCUITO = 2027. Hoja HELICE SYNC: v2.1.9, instalador skaippy@skaippy.com.
- Registro CARTAS PORTE VINCULADAS: las 4 de 2027 ACTIVA=SI; todas las 2026 y "2027 V2" (12og7A…) en NO.
- HELICE_instalar solo corre con la cuenta INSTALADOR; crea 1 alEditar + 1 alCambiar por libro (HUB + 4 copias) y 1 HELICE_ciclo cada 5 min = 11 activadores.

## Activadores (panel, 2026-11-13): 25
- Cuenta instaladora: 11 = 5 HELICE_alEditar + 5 HELICE_alCambiar + 1 HELICE_ciclo (juego 2027 exacto).
- "Otro usuario": 14 heredados (candidatos a huérfanos; posible dueño anterior: una cuenta del cliente). PENDIENTE por decisión de Skai, sin tocar.
- zzListarDisparadores no existe en el proyecto.

## DIAGNÓSTICO 2026-11-13 09:01 (HELICE_diagnosticoMaster, solo lectura)
Resultado idéntico en las 4 copias 2027 frente a PLAN MEXICO del HUB:
- HUB: 72,055 filas de rejilla, última fila con datos 62,536, 66,373 folios únicos, 197 folios duplicados.
- Cada copia: última fila con datos 62,537, 64,982 folios únicos, 134 folios duplicados.
- **1,475 folios del HUB ausentes en cada copia** (rango folio 48188→67608, fila ~47161→66583).
- **84 filas "extra" en cada copia** sin folio correspondiente en el HUB.
- **676 ediciones en cola pendientes de transcribir** (propiedades HX_E_*).
- Error registrado por el propio motor: "Límite del ciclo alcanzado; el evento sigue pendiente" (2026-11-13T14:56:03Z).
- Causa probable: inserciones/borrados/reordenamientos de filas en alguna hoja rompieron la correspondencia por fila (el propio código lo advierte: "insertar, borrar u ordenar filas no se copia").

## Pendiente de decisión de Skai (no ejecutado)
1. Qué hacer con los 14 activadores heredados de otra cuenta.
2. Cómo resolver las 1,475 filas faltantes y 84 extra antes de poder garantizar transcripción ≤10 s (el backlog de 676 ediciones debe drenarse primero).
3. Qué copia(s) son la fuente de verdad cuando HUB y copia no coinciden en una fila.
