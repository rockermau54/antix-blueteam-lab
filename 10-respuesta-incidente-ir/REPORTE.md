Práctica N° 10: Simulación de Incidente, Contención y Reporte Forense
·	Sistema evaluado: antiX Linux (antix1)
·	Auditor / Analista: analista (anonimizado)
·	Fecha del incidente: Viernes 31 de julio de 2026 (Fri Jul 31 00:36:15 -05 2026)
·	Mapeo orientativo MITRE ATT&CK:T1059.004
1. Coherencia del repositorio
·	Sesión previa/independiente respecto a las capturas del 2026-09-11; referencia eth0 y UFW activo.
2. Evidencias
analista@antix1:~ $ sudo ss -atunp | grep 6666
tcp   LISTEN     0      1                  0.0.0.0:6666          0.0.0.0:*    users:(("nc",pid=3273,fd=3))

=== REPORTE DE INCIDENTE DE SEGURIDAD ===
Fecha y Hora: Fri Jul 31 00:36:15 -05 2026
Puerto Afectado: 6666
Estado del Firewall tras contención:
Status: active
Default: deny (incoming), allow (outgoing), disabled (routed)
6666                       DENY IN     Anywhere
6666 (v6)                  DENY IN     Anywhere (v6)

3. Limitaciones
·	Faltan capturas literales posteriores a kill -9 3273 y ip link set eth0 up, así como un checklist de persistencia.

