# Práctica N° 0 (Anexo): Verificación de Integridad Post-Arranque

- **ID de referencia:** BT-INIT-2026-08-09
- **Sistema evaluado:** antiX Linux (`antix1`, `antix-26_386-full`, kernel `6.10-51-686-pae`, `i686`)
- **Auditor / Analista:** analista (anonimizado)
- **Hora de arranque estimada:** `2026-08-09 01:48:23` (`uptime`: ~20 minutos)
- **Nota de coherencia del repositorio:** Captura previa/independiente frente al lote principal del ZIP (fechado mayormente el `2026-09-11` en `usb0` y `2026-07-31` en la Práctica 10).

## 1. Contexto del sistema
- **Memoria RAM total:** `3.8Gi`
- **Memoria disponible al inicio:** `2.6Gi`
- **Entorno de init:** antiX Linux con `runit` (sin `systemd`; comandos `systemctl`/`service` no aplican como referencia principal).

## 2. Estado del firewall (pre-auditoría)
- **Referencia reportada:** `Netfilter/iptables` gestionado mediante `UFW` (corregido desde `UFQ`), con políticas indicadas de `DROP` en `INPUT` y `FORWARD`, y `ACCEPT` en `OUTPUT`.
- **Limitación de evidencia:** No se adjuntaron las salidas literales de `nft`, `iptables`, `ufw status` ni `uptime`/`uname` en consola.

## 3. Conexiones de red activas al arranque
- **Puertos en escucha (referencia del borrador):** `sshd` (22), `cupsd` (631), DNS local (`connmand`/53) y `saned` (revisar si fue `6566` como en la Práctica 5 o `6556` en la captura original).
- **Conexiones establecidas (referencia del borrador):** Sesiones de `firefox-esr` hacia `34.107.243.93`, `142.251.16.119` y `171.217.192.101` (sin salida literal de `ss -tunp` ni PIDs verificados).

## 4. Conclusión y próximos pasos
- El anexo aporta contexto de arranque, pero requiere re-captura con salidas crudas de `ss -tulnp` y estado de firewall para tener el mismo nivel de trazabilidad que las carpetas `01-` a `10-`.
