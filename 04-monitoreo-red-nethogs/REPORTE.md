Práctica N° 4: Monitoreo de Tráfico de Red por Proceso con nethogs
·	Nota de coherencia: En el archivo original figuraba como "Práctica N° 20"; se renumera a N° 4.
·	Sistema evaluado: antiX Linux (antix1)
·	Auditor / Analista: analista (anonimizado)
·	Fecha de captura: 11 de septiembre de 2026
·	Mapeo orientativo MITRE ATT&CK:T1049, T1057
1. Objetivos
·	Operar nethogs para observar consumo de red por PID y USER en usb0.
2. Comandos ejecutados
·	sudo apt update && sudo apt install nethogs -y
·	sudo nethogs usb0
3. Evidencias de terminal
PID USER     PROGRAM                    DEV         SENT      RECEIVED
2473 analista /usr/lib/firefox-esr/fi..  usb0        0.013       0.013 kB/s
?    root     unknown TCP                            0.000       0.000 kB/s
TOTAL                                                 0.013       0.013 kB/s

4. Análisis técnico (Blue Team)
·	firefox-esr (PID 2473) coherente con navegación interactiva.
·	Corrección unknown TCP: No confirma sockets cerrándose; requiere correlación con ss -tunp para descartar tráfico sin mapeo directo.
5. Recomendaciones
·	Combinar con tcpdump para ventanas de observación más largas.

