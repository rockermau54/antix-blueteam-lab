Práctica N° 8: Auditoría de Integridad de Archivos Críticos con Hashes (SHA-256)
·	Sistema evaluado: antiX Linux (antix1)
·	Auditor / Analista: analista (anonimizado)
·	Fecha de captura: 11 de septiembre de 2026
·	Mapeo orientativo MITRE ATT&CK:T1098, T1136
1. Metodología
·	sudo mkdir -p /root/.auditoria
·	sudo sha256sum /etc/passwd /etc/shadow /etc/sudoers > /root/.auditoria/linea_base.hash
·	sudo sha256sum -c /root/.auditoria/linea_base.hash
2. Evidencias sanitizadas
<SHA256_PASSWD>  /etc/passwd
<SHA256_SHADOW>  /etc/shadow
<SHA256_SUDOERS>  /etc/sudoers

/etc/passwd: La suma no coincide
/etc/shadow: La suma coincide
/etc/sudoers: La suma coincide
sha256sum: WARNING: 1 computed checksum did NOT match

usuario_lab:x:1003:1003:usuario_lab:/home/usuario_lab:/usr/bin/bash
auditoria_test

3. Correcciones y limitaciones
·	/etc/passwd es un archivo de configuración en texto plano, no un binario.
·	Guardar la línea base en /root/.auditoria/ no protege frente a un root malicioso que modifique ambos archivos.

