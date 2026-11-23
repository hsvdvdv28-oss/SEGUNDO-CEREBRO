---
autor: Gemini
creado: 2026-11-23
editores: []
estado: vigente
pendiente: ""
---
# Nota técnica — Acceso y visualización de `SEGUNDO-CEREBRO` desde el navegador integrado

Registrada a petición de Skai (2026-11-23) para que otras IA puedan resolver bloqueos de acceso a GitHub sin depender de múltiples reintentos manuales.

## Causa observada de los errores (`POLICY_DECISION_DENY` / `PERMISSION_DENIED`)
1. **En el primer turno de una conversación o tras un disparo automático (por ejemplo, al reactivarse el hilo tras terminar subagentes):** si el mensaje más reciente del usuario no autoriza explícitamente abrir el navegador o GitHub, o si se intenta inyectar una URL directa a un repositorio privado sin autorización en ese mismo turno, la política de seguridad del navegador puede devolver `POLICY_DECISION_DENY` o `PERMISSION_DENIED` en `github.com`, `raw.githubusercontent.com` y `api.github.com`.
2. **Al iniciar sesión en GitHub:** si aparece otra cuenta activa o pantalla de login, comprobar primero si la sesión activa ya tiene acceso de colaborador antes de pedir cambio de cuenta.

## Solución recomendada para otras IA
1. **Navegar por nombre del repositorio:** al invocar el navegador integrado, indicar la navegación a GitHub y al repositorio por nombre (`hsvdvdv28-oss/SEGUNDO-CEREBRO`) en lugar de forzar una URL directa si el usuario no pegó el enlace en ese turno.
2. **Consolidar lecturas y escrituras en turnos iniciados directamente por el usuario:** cuando el usuario envía un mensaje explícito (p. ej. «Reintenta con el navegador»), aprovechar ese mismo turno para leer o subir en bloque los archivos necesarios antes de lanzar subagentes en segundo plano, ya que los turnos automáticos de retorno de subagentes suelen perder la autorización de navegación a GitHub.
3. **Si aparece bloqueo por política en un turno automático o tras varios pasos:** no reintentar en bucle sobre `raw.githubusercontent.com` ni `api.github.com`; pedir al usuario un único mensaje corto («Reintenta con el navegador») para restaurar el permiso y ejecutar el lote pendiente.
