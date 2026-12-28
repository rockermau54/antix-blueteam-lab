Práctica N° 3: Auditoría de Procesos y Análisis de DHCP en Memoria (runit / dhcpcd)
·	Sistema evaluado: antiX Linux (antix1)
·	Auditor / Analista: analista (anonimizado)
·	Fecha de captura: 11 de septiembre de 2026
·	Mapeo orientativo MITRE ATT&CK:T1057, T1049
1. Objetivos
·	Identificar procesos asociados al servicio de red desde consola.
·	Aplicar tuberías (|) y filtros (grep) para triage inicial.
·	Observar la relación entre runit, svlogd y dhcpcd.
2. Comando ejecutado
·	ps aux | grep dhcp
3. Evidencias de terminal
root      1220  0.0  0.0   2712  1080 ?        Ss   07:58   0:00 runsv dhcpcd
root      1372  0.0  0.0   2864  1012 ?        S    07:58   0:00 svlogd -tt /var/log/runit/dhcpcd
dhcpcd    1400  0.0  0.1   9748  5816 ?        S    07:58   0:00 dhcpcd: [manager] [ip4] [ip6]
root      1407  0.0  0.0  10812  3340 ?        S    07:58   0:00 dhcpcd: [privileged proxy]
dhcpcd    1408  0.0  0.0   9616   628 ?        S    07:58   0:00 dhcpcd: [network proxy]
dhcpcd    1409  0.0  0.0   9612   628 ?        S    07:58   0:00 dhcpcd: [control proxy]
dhcpcd    2456  0.0  0.0   9664  1580 ?        S    08:02   0:00 dhcpcd: [BPF ARP] usb0 198.51.100.79
analista  5425  0.0  0.0   6780  2180 pts/0    S+   08:31   0:00 grep dhcp

4. Análisis técnico (Blue Team)
·	Supervisión (PID 1220) y logs (PID 1372) coherentes con runit.
·	Separación de privilegios en dhcpcd (manager, network proxy, control proxy vs privileged proxy).
·	Corrección [BPF ARP]: No constituye por sí sola "mitigación activa de ARP spoofing"; indica uso de filtro BPF para operaciones ARP del cliente DHCP.
5. Recomendaciones
·	Usar ps aux | grep '[d]hcp' y contrastar con dpkg -V si se sospecha manipulación de binarios.

