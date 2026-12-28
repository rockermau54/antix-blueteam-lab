Práctica N° 1: Auditoría Defensiva y Escaneo de Puertos Locales
·	Sistema evaluado: antiX Linux (antix1, iproute2-6.15.0)
·	Auditor / Analista: analista (anonimizado)
·	Fecha de captura: 11 de septiembre de 2026
·	Contexto de sesión: Sesión de laboratorio independiente en entorno ligero sin systemd (interfaz usb0, IP sanitizada 198.51.100.79 por anclaje USB/tethering)
·	Mapeo orientativo MITRE ATT&CK:T1049 (System Network Connections Discovery)
1. Objetivos
·	Evaluar la superficie de exposición local identificando sockets en estado LISTEN.
·	Interpretar direcciones y sockets (127.0.0.1, 0.0.0.0, *) para clasificar el alcance de servicios activos.
·	Analizar conexiones TCP y UDP activas (ESTAB, CLOSE-WAIT) para detectar anomalías.
2. Metodología y comandos ejecutados
·	sudo ss -tulvn
·	sudo ss -tun
3. Evidencias de terminal
Fase 1 — Escucha (ss -tulvn)
analista@antix1:~$ sudo ss -tulvn
ss utility, iproute2-6.15.0
analista@antix1:~$

Limitación de evidencia: No se imprimieron líneas de sockets bajo ss -tulvn en la captura original. No debe presentarse como prueba definitiva de "superficie nula" sin re-ejecutar con -tulnp; en otras sesiones del host se observaron servicios en escucha (sshd, cupsd, saned y DNS local).
Fase 2 — Conexiones activas (ss -tun)
Netid State      Recv-Q Send-Q       Local Address:Port       Peer Address:Port
udp   ESTAB      0      0       198.51.100.79%usb0:48861    198.51.100.129:53
udp   ESTAB      0      0       198.51.100.79%usb0:60790    198.51.100.129:53
udp   ESTAB      0      0       198.51.100.79%usb0:60348    198.51.100.129:53
tcp   ESTAB      0      0            198.51.100.79:42402   108.177.123.132:443
tcp   ESTAB      0      0            198.51.100.79:60450     172.217.115.4:443
tcp   CLOSE-WAIT 0      0       198.51.100.79%usb0:43374    87.106.254.120:80

4. Análisis técnico (Blue Team)
·	Corrección TCP CLOSE-WAIT: No es un "cierre automático por el sistema operativo"; indica que el remoto cerró su lado y el proceso local aún no ha cerrado el socket.
·	Tráfico DNS/HTTPS: Resoluciones UDP/53 hacia el enlace y conexiones TCP/443 coherentes con navegación web.
5. Recomendaciones
·	Re-capturar con ss -tulnp para asociar PID/proceso y monitorear si CLOSE-WAIT persiste.

