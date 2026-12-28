Práctica N° 2: Auditoría y Lectura de Bitácoras con lnav (Entorno sin systemd)
·	Sistema evaluado: antiX Linux (antix1)
·	Auditor / Analista: analista (anonimizado)
·	Fecha de captura: 11 de septiembre de 2026
·	Mapeo orientativo MITRE ATT&CK:T1082 (System Information Discovery)
1. Objetivos
·	Instalar y operar lnav para inspección interactiva de registros en consola.
·	Identificar rutas reales de bitácoras en una distribución sin systemd.
·	Realizar triage preliminar de autenticación de sesión gráfica.
2. Metodología y comandos ejecutados
·	sudo apt update && sudo apt install lnav -y
·	sudo lnav /var/log/auth.log (prueba negativa por ausencia de archivo)
·	ls -la /var/log
·	sudo lnav /var/log/slimski.log
3. Evidencias y diagnóstico de estructura
·	Ausencia de /var/log/auth.log, /var/log/secure y /var/log/messages en la captura original.
·	Directorios de supervisión alternativos observados: /var/log/runit, /var/log/dinit y /var/log/66.
·	Archivo de sesión localizado: slimski.log y rotaciones históricas (slimski.log.1, .2, etc.).
Limitación de evidencia: No se adjuntó el volcado literal de ls -la /var/log ni una exportación completa de lnav.
4. Análisis de eventos en slimski.log
·	Entorno regional sanitizado: envlang received as: LOCALE_REDACTED.
·	Sincronización gráfica: waiting for X server to begin accepting connections.
·	Señal SIGTERM (unexpected signal 15): indica terminación estándar, no prueba concluyente de ausencia de compromiso sin correlación.
5. Recomendaciones
·	Documentar el demonio de logging activo y considerar reenvío centralizado cuando aplique en entornos de cliente.

