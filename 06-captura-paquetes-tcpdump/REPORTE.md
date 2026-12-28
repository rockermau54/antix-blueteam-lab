Práctica N° 6: Captura y Análisis de Paquetes en Consola con tcpdump
·	Sistema evaluado: antiX Linux (antix1, IP sanitizada 198.51.100.125 en usb0)
·	Auditor / Analista: analista (anonimizado)
·	Fecha de captura: 11 de septiembre de 2026
·	Mapeo orientativo MITRE ATT&CK:T1040, T1049
1. Comandos ejecutados
·	sudo tcpdump -i usb0 icmp (con ping -c 3 8.8.8.8)
·	sudo tcpdump -i usb0 -nn -X port 80 -c 5 (con curl http://neverssl.com)
2. Evidencias de terminal
01:27:17.404219 IP antix1 > dns.google: ICMP echo request, id 3278, seq 0, length 64
01:27:17.452312 IP dns.google > antix1: ICMP echo reply, id 3278, seq 0, length 64
01:28:14.205714 IP 198.51.100.125.33314 > 34.223.124.45.80: Flags [S], seq 3827582103, win 64240, length 0

curl: (28) Failed to connect to neverssl.com port 80 after 130355 ms: Could not connect to server

3. Análisis técnico y limitación
·	El timeout en curl impide observar payload HTTP en texto plano; atribuirlo a una política móvil proactiva es una hipótesis no verificada.
·	Incluye una captura real de port 443 en futuras iteraciones para contrastar TLS.

