Práctica N° 7: Detección de Firmas/Anomalías y Triage de Falsos Positivos con chkrootkit
·	Sistema evaluado: antiX Linux (antix1)
·	Auditor / Analista: analista (anonimizado)
·	Fecha de captura: 11 de septiembre de 2026
·	Mapeo orientativo MITRE ATT&CK:T1014, T1082
1. Comandos ejecutados
·	sudo apt update && sudo apt install chkrootkit -y
·	sudo chkrootkit
2. Evidencias de terminal (extracto)
$ sudo chkrootkit
ROOTDIR is `/'
Checking `amd'...                                           not found
Checking `basename'...                                      not infected...
Checking `ls'...                                            not infected...
Checking `ps'...                                            not infected...
Searching for suspicious files and dirs...                  WARNING
WARNING: The following suspicious files and directories were found:
/usr/lib/firmware/b43/.placeholder [From Debian package: firmware-b43-installer]
/usr/lib/libreoffice/share/.registry [From Debian package: libreoffice-common]
/usr/lib/debug/.build-id [From Debian package: lxappearance-dbgsym]
Searching for Adore LKM...                                  not tested

3. Correcciones y limitaciones
·	Se corrige el término VULCADO CRUDO y no se afirma que netstat o su resultaron not infected (no figuran en el extracto).
·	Adore LKM figuró como not tested.

