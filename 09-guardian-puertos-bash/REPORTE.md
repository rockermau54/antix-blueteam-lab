Práctica N° 9: Script Defensivo de Monitoreo Automatizado de Puertos en Bash
·	Sistema evaluado: antiX Linux (antix1)
·	Auditor / Analista: analista (anonimizado)
·	Fecha de captura: 11 de septiembre de 2026
·	Script incluido:./port_guardian.sh
·	Mapeo orientativo MITRE ATT&CK:T1049, T1571
1. Despliegue
·	Ruta sanitizada: /home/analista/scripts/port_guardian.sh
·	Permisos: chmod +x /home/analista/scripts/port_guardian.sh
·	Prueba: escucha simulada en TCP 9999 con nc -l -p 9999.
2. Correcciones aplicadas
·	Nombre ASCII (port_guardian.sh en lugar de guardián_puertos.sh).
·	Eliminado el typo ALERTALERTA y normalizada la extracción de puertos con ss -tlpn.

