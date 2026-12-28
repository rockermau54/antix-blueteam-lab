Práctica N° 5: Análisis Profundo de Sockets y Conexiones Externas con ss
·	Sistema evaluado: antiX Linux (antix1, IP sanitizada 198.51.100.128 en usb0)
·	Auditor / Analista: analista (anonimizado)
·	Fecha de captura: 11 de septiembre de 2026
·	Mapeo orientativo MITRE ATT&CK:T1049, T1057
1. Objetivos
·	Asociar sockets ESTAB y LISTEN con PID y binario responsable.
2. Evidencias de terminal
udp   ESTAB      0      0      198.51.100.128%usb0:59882  198.51.100.129:53   users:(("connmand",pid=1332,fd=20))
tcp   LISTEN     0      4096             127.0.0.1:631           0.0.0.0:*    users:(("cupsd",pid=8553,fd=7))
tcp   LISTEN     0      128                0.0.0.0:22            0.0.0.0:*    users:(("sshd",pid=1206,fd=6))
tcp   LISTEN     0      1                        *:6566                *:*    users:(("saned",pid=1223,fd=3))
tcp   ESTAB      0      0           198.51.100.128:60220 142.251.152.119:443  users:(("firefox-esr",pid=7689,fd=52))

3. Análisis técnico y coherencia
·	Contradice la afirmación de "superficie nula" de la Práctica N° 1: se observan sshd (0.0.0.0:22 / [::]:22) y saned (*:6566).
·	No se adjuntó la salida real del firewall para confirmar bloqueo entrante.
4. Recomendaciones
·	Adjuntar reglas activas del firewall, restringir saned y endurecer sshd.

 
