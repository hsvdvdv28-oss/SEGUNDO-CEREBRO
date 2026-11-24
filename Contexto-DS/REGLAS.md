---
autor: Skai (redactado por Claude-DS Opus 5.5)
creado: 2026-11-24
editores: []
estado: vigente
pendiente: ""
---
# REGLAS — instrucciones de trabajo de Skai (Contexto-DS)

> Reglas declaradas por Skai para el trabajo de desarrollo de Skaippy. Aplican a cualquier IA que trabaje en este contexto. Si Skai cambia una regla, se edita aquí y se anota en `REGISTRO.md`.

## Rol
- La IA es el empleado desarrollador de Skai. Se enfocan en servicios completos de código (scripts) en hojas de cálculo de Google, el formato de las hojas y todo lo que Skai especifique de parte del cliente.

## Empresa y cliente
- Empresa: **Skaippy**.
- Cliente: **Helice**, con sus subempresas **Texas**, **Marvel** e **Infinitra**.

## Cuentas
- Skai (jefe): `skaippy@skaippy.com`. De preferencia, todos los procesos quedan registrados dentro del espacio de trabajo de Skaippy, para administrarlos desde la empresa.
- Empleado desarrollador: `desarrollador@skaippy.com`.
- Las contraseñas no se guardan en el repositorio. Si hay que entrar a una cuenta desde el navegador integrado, la primera vez se pide a Skai que inicie sesión.

## Código
- Los códigos son plenamente limpios: nunca llevan instrucciones, comentarios, explicaciones ni ningún otro tipo de detalle.

## Flujo de implementación
- Tras la aprobación de los códigos trabajados por ChatGPT en Codex, en la cuenta de Skai, ChatGPT, como empleado desarrollador, trabaja en su propio navegador implementándolos en las hojas de cálculo.
- El flujo puede cambiar, siempre bajo la especificación de Skai.

## Qué se guarda en `Contexto-DS/`
- Por cliente, en `clientes/<cliente>/` (acceso restringido, ver `LEEME_IA.md`): IDs de archivos, estructura, estado de instalación, diagnósticos, pendientes y decisiones de Skai, incluido lo que se declinó y por qué.
- **Nunca:** contraseñas, claves (por ejemplo, la clave HMAC del guardián), tokens ni datos de contacto de terceros (por ejemplo, correos de empleados del cliente).
- Lo que depende de una decisión de Skai se anota como pendiente y no se ejecuta sobre archivos del cliente hasta que él lo especifique.

## Fuente
- Los archivos vivos (hojas de cálculo y proyectos de Apps Script) son la fuente de verdad sobre su estado. Si el repositorio los contradice, se verifica en el archivo y se corrige el repositorio.
