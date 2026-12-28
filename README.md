Laboratorio Defensivo Blue Team — antiX Linux (antix1)
Portafolio de 10 prácticas defensivas en entorno Linux ligero (antiX Linux, sin systemd) enfocado en triage de host, inspección de sockets, lectura de bitácoras, análisis de procesos, monitoreo por interfaz, captura de paquetes, revisión de firmas/anomalías, control de integridad con SHA-256, automatización en Bash y simulación de respuesta a incidentes.
Alcance y honestidad profesional: Este repositorio demuestra fundamentos de administración defensiva y análisis en consola orientados a roles SOC Tier 1 / Junior Blue Team o diagnósticos básicos de host. No sustituye telemetría centralizada (SIEM/EDR), reglas de detección en producción ni auditorías formales de cumplimiento.
Trazabilidad, coherencia y anonimización.

Nota: Se incorporó el anexo `00-verificacion-post-arranque/REPORTE.md` como contexto previo fuera del lote base `01-` a `10-`.
·	Numeración unificada: Carpetas 01- a 10- (se corrige el desfase original donde la práctica 4 figuraba como N° 20).
·	Anonimización: Nombres de usuario, rutas personales, configuraciones locales, hashes de sistema y direcciones IP de sesión/enlace fueron sanitizadas antes de publicar.
·	Sesiones de laboratorio: Las capturas provienen de distintas sesiones sobre antix1, con variaciones de IP asignada en usb0 (198.51.100.79, 198.51.100.125, 198.51.100.128), cambios de servicios en escucha entre arranques y una simulación previa de IR fechada el 2026-07-31 (eth0 y UFW) frente a capturas del 2026-09-11.
·	Regla de evidencia: Solo se reporta como confirmado lo visible en la salida capturada; las lagunas de captura se documentan como limitaciones.
Estructura del repositorio
.
├── README.md
├── LICENSE
├── .gitignore
├── 00-verificacion-post-arranque/
│   └── REPORTE.md
├── 01-auditoria-puertos-locales/
│   └── REPORTE.md
├── 02-auditoria-logs-lnav/
│   └── REPORTE.md
├── 03-procesos-memoria-dhcp/
│   └── REPORTE.md
├── 04-monitoreo-red-nethogs/
│   └── REPORTE.md
├── 05-sockets-conexiones-ss/
│   └── REPORTE.md
├── 06-captura-paquetes-tcpdump/
│   └── REPORTE.md
├── 07-caza-rootkits-chkrootkit/
│   └── REPORTE.md
├── 08-integridad-hashes-sha256/
│   └── REPORTE.md
├── 09-guardian-puertos-bash/
│   ├── REPORTE.md
│   └── port_guardian.sh
└── 10-respuesta-incidente-ir/
    └── REPORTE.md

#Índice de prácticas.#


0.  Anexo: Verificación de integridad post-arranque — Contexto previo de arranque
1.	Auditoría defensiva y escaneo de puertos locales (ss) — MITRE ATT&CK: T1049
2.	Auditoría y lectura de bitácoras con lnav (entorno sin systemd) — MITRE ATT&CK: T1082
3.	Análisis de procesos y demonio DHCP (runit / dhcpcd) — MITRE ATT&CK: T1057, T1049
4.	Monitoreo de tráfico de red por proceso con nethogs — MITRE ATT&CK: T1049, T1057
5.	Análisis profundo de sockets y conexiones externas con ss — MITRE ATT&CK: T1049, T1057
6.	Captura y análisis de paquetes en consola con tcpdump — MITRE ATT&CK: T1040, T1049
7.	Detección de firmas/anomalías y triage de falsos positivos con chkrootkit — MITRE ATT&CK: T1014, T1082
8.	Auditoría de integridad de archivos críticos con hashes (SHA-256) — MITRE ATT&CK: T1098, T1136
9.	Script defensivo de monitoreo automatizado de puertos en Bash — MITRE ATT&CK: T1049, T1571
10.	Simulación de incidente, contención y reporte forense — MITRE ATT&CK: T1059.004
Servicios / enfoque de perfil
·	Empleo (SOC Tier 1 / Analista Blue Team Junior): Triage inicial de host, correlación básica de sockets/procesos, lectura de logs, validación de integridad y documentación de hallazgos con límites explícitos.
·	Servicios básicos (pymes / entornos Linux): Revisión puntual de exposición de red, inventario de procesos/servicios, líneas base de hashes y reportes de soporte técnico.
