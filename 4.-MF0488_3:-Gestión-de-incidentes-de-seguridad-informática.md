# 1. Prevención mediante IDS-IPS...

Sistemas de detección y prevención de intrusiones (IDS/IPS)


* Conceptos generales de gestión de incidentes, detección de intrusiones y su prevención
* Identificación y caracterización de los datos de funcionamiento del sistema
* Arquitecturas más frecuentes de los sistemas de detección de intrusos
* Relación de los distintos tipos de IDS/IPS por ubicación y funcionalidad
* Criterios de seguridad para el establecimiento de la ubicación de los IDS/IPS


# 2. Implantacion IDS-IPS

Implantación y puesta en producción de sistemas IDS/IPS

Contenidos: 

* Análisis previo de los servicios, protocolos, zonas y equipos que utiliza la organización para sus procesos de negocio.
* Definición de políticas de corte de intentos de intrusión en los IDS/IPS
* Análisis de los eventos registrados por el IDS/IPS para determinar falsos positivos y caracterizarlos en las políticas de corte del IDS/IPS
* Relación de los registros de auditoría del IDS/IPS necesarios para monitorizar y supervisar su correcto funcionamiento y los eventos de intentos de intrusión
* Establecimiento de los niveles requeridos de actualización, monitorización y pruebas del IDS/IPS


Recursos

SNORT

* https://www.snort.org/
* https://github.com/sumi1K/Network_Security/blob/main/Snortsetup.md
* https://github.com/videxrealone/Snort3-IDS-IPS-PoC
* https://github.com/John-Lin/docker-snort
* https://github.com/martimy/clab_ids_snort
* https://github.com/joanbono/Snorter
* https://github.com/Cisco-Talos/snort-faq


Suricata

* https://suricata.io/
* https://github.com/sumi1K/Network_Security/blob/main/Suricatasetup.md
* https://github.com/satta/awesome-suricata
* https://keepcoding.io/blog/que-es-suricata-en-ciberseguridad/


SELKS

* https://github.com/StamusNetworks/SELKS

* S - Suricata IDPS/NSM - https://suricata.io/

* E - Elasticsearch - https://www.elastic.co/products/elasticsearch

* L - Logstash - https://www.elastic.co/products/logstash

* K - Kibana - https://www.elastic.co/products/kibana

* S - Scirius - https://github.com/StamusNetworks/scirius

* EveBox - https://evebox.org/

* Arkime - https://arkime.com/

* CyberChef - https://github.com/gchq/CyberChef


# 3. Control Codigo Malicioso


Contenidos

* Sistemas de detección y contención de código malicioso
* Relación de los distintos tipos de herramientas de control de código malicioso en función de la topología de la instalación y las vías de infección a controlar
* Criterios de seguridad para la configuración de las herramientas de protección frente a código malicioso
* Determinación de los requerimientos y técnicas de actualización de las herramientas de protección frente a código malicioso
* Relación de los registros de auditoría de las herramientas de protección frente a código maliciosos necesarios para monitorizar y supervisar su correcto funcionamiento y los eventos de seguridad
* Establecimiento de la monitorización y pruebas de las herramientas de protección frente a código malicioso
* Análisis de los programas maliciosos mediante desensambladores y entornos de ejecución controlada


Análisis de Código Malicioso

* SANS - Malware Analysis CheatSheet](https://sansorg.egnyte.com/dl/suRa4RLonp)


Videos Malware

* C1b3rwall 2022 - Malware. Examinando las huellas del enemigo con técnicas OSINT - Ainoa Guillén](https://www.youtube.com/watch?v=TE-Y1FDHqZs&ab_channel=C1b3rWall)

Enlaces

* [Malware Traffic Analysis](https://www.malware-traffic-analysis.net/)
* [Remnux](https://docs.remnux.org/)
* [A-Course-on-Digital-Forensics](https://github.com/asiamina/A-Course-on-Digital-Forensics)
* https://www.xataka.com/historia-tecnologica/la-historia-de-creeper-el-primer-virus-informatico-jamas-programado
* https://n0psn0ps.github.io/2023/04/13/android-malware-analysis-series-ato.apk-part-3.2/
* https://www.youtube.com/watch?v=uFM41XYML7




# 4. Respuesta ante incidentes de seguridad

Respuesta ante incidentes de seguridad

Contenidos:


* Procedimiento de recolección de información relacionada con incidentes de seguridad
* Exposición de las distintas técnicas y herramientas utilizadas para el análisis y correlación de información y eventos de seguridad
* Proceso de verificación de la intrusión
* Naturaleza y funciones de los organismos de gestión de incidentes tipo CERT nacionales e internacionales

# 5. Proceso de notificación y gestión de intentos de intrusión

Contenidos

* Establecimiento de las responsabilidades en el proceso de notificación y gestión de intentos de intrusión o infecciones
* Categorización de los incidentes derivados de intentos de intrusión o infecciones en función de su impacto potencial
* Criterios para la determinación de las evidencias objetivas en las que se soportara la gestión del incidente
* Establecimiento del proceso de detección y registro de incidentes derivados de intentos de intrusión o infecciones
* Guía para la clasificación y análisis inicial del intento de intrusión o infección, contemplando el impacto previsible del mismo
* Establecimiento del nivel de intervención requerido en función del impacto previsible
* Guía para la investigación y diagnostico del incidente de intento de intrusión o infecciones
* Establecimiento del proceso de resolución y recuperación de los sistemas tras un incidente derivado de un intento de intrusión o infección
* Proceso para la comunicación del incidente a terceros, si procede
* Establecimiento del proceso de cierre del incidente y los registros necesarios para documentar el histórico del incidente


"La cuestión, no es si una organización sufrirá o no un incidente de seguridad, sino cuándo sucederá."
— [Patrick Kral][1]

* Incident Handler's Handbook](https://sansorg.egnyte.com/dl/6Btqoa63at)

### Fases de las Gestión de Incidentes Según el NIST
https://github.com/paulveillard/cybersecurity-incident-response

### Principales planes de respuestas a incidentes 


* NIST ([Guía de Gestión de Incidentes de Seguridad Informática SP 800-61][(https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf)): preparación, detección y análisis, Contención, Erradicación y Recuperación y Acciones Post-incidente.]
(https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf)

* SANS - [Marco para la gestión de incidentes](https://sansorg.egnyte.com/dl/6Btqoa63at): Preparación, Identificación, Contención, erradicación, recuperación y Lecciones aprendidas.


Plan de Respuesta a Incidentes

Actividades contempladas en un Plan de Respuesta a Incidentes[


* Constitución de un Equipo de Respuesta a Incidentes.
* Definición de una Guía de Procedimientos.
* Detección de un incidente de seguridad.
* Análisis del incidente.
* Contención, erradicación y recuperación.
* Identificación del atacante y posibles actuaciones legales.
* Comunicación con terceros y relaciones públicas.
* Documentación del incidente de seguridad.
* Análisis y revisión a posteriori del incidente


Documentación clave para un Plan de Respuesta a Incidentes

* Organigrama de la organización
* Lista de activos, datos y servicios críticos
* Diagramas de red
* Diagramas de flujo de datos
* Puntos de entrada/salida
* Plan de Continuidad de negocio
* Plan de Recuperación de desastres
* Playbook de Respuesta a Incidentes para los ataques típicos
* Formulario de cadena de custodia
* Cuestionario sobre el incidente
* Información de contacto para la aplicación de la ley
* On-call/handover
* Cumplimiento de normas/regulación
* Estándar de procedimientos operativos


Enlaces


* [Real Decreto 3/2010](https://www.ccn-cert.cni.es/publico/ens/BOE-A-2010-1330.pdf), de 8 de enero, regulador del Esquema Nacional de Seguridad (artículos: 24 y 37)
* [Guía CCN-STIC 403 Gestión de Incidentes de Seguridad](https://www.ccn-cert.cni.es/series-ccn-stic/400-guias-generales/67-ccn-stic-403-gestion-incidentes-de-seguridad/file.html)
* [CCN-STIC 817 Gestión de incidentes de seguridad](https://www.ccn-cert.cni.es/series-ccn-stic/800-guia-esquema-nacional-de-seguridad/988-ccn-stic-817-gestion-de-ciberincidentes/file.html)
* [Claves para la gestión de ciberincidentes (infografía)](https://angeles.ccn-cert.cni.es/index.php/es/docman/documentos-publicos/355-ciberconsejos-lucia-claves-para-la-gestion-de-ciberincidentes/file)
* [INCIBE - Guia Gestión Ciberincidentes Sector Privado](https://www.incibe.es/sites/default/files/contenidos/guias/doc/incibe-cert_gestion_ciberincidentes_sector_privado.pdf)
* [INCIBE - Guia Nacional Notificacion Gestion Ciberincidentes](https://www.incibe.es/sites/default/files/contenidos/guias/doc/guia_nacional_notificacion_gestion_ciberincidentes.pdf)
* [Enfoque de Microsoft para la administración de incidentes de seguridad](https://learn.microsoft.com/es-es/compliance/assurance/assurance-security-incident-management)
* [Guía para la Gestión y Clasificación de Incidentes de Seguridad de la Información. MINTIC - Colombia](https://www.mintic.gov.co/gestionti/615/articles-5482_G21_Gestion_Incidentes.pdf)
* [Gestión de Incidentes de Seguridad de la Información - Alcaldía de Bogota](https://ipes.gov.co/images/informes/SDE/Mapa_de_Procesos/Proceso_Gestion_de_seguridad_de_la_Informacion_y_Recursos_Tecnologicos/2020/In_069_Gestion_De_Incidentes_De_Seguridad.pdf.pdf)
* Kral P. (2020). [Incident Handler's Handbook](https://www.sans.org/reading-room/whitepapers/incident/incident-handlers-handbook-33901)
* https://www.ccn-cert.cni.es/ca/guias/guias-series-ccn-stic/100-procedimientos/209-novedades-ccn-cert/11297-la-notificacion-de-incidentes-clave-para-la-seguridad-nacional.html
* https://angeles.ccn-cert.cni.es/index.php/es/docman/documentos-publicos/358-ciberconsejos-lucia-como-agilizar-la-gestion-y-notificacion-de-ciberincidentes-con-lucia/file

# 6. Análisis forense informático


Contenidos

* Conceptos generales y objetivos del análisis forense
* Exposición del Principio de Lockard
* Guía para la recogida de evidencias electrónicas:
   * Evidencias volátiles y no volátiles
   * Etiquetado de evidencias
   * Cadena de custodia
   * Ficheros y directorios ocultos
   * Información oculta del sistema
   * Recuperación de ficheros borrados
* Guía para el análisis de las evidencias electrónicas recogidas, incluyendo el estudio de ficheros y directorios ocultos, información oculta del sistema y la recuperación de ficheros borrados
* Guía para la selección de las herramientas de análisis forense


### Guía para la recogida de evidencias electrónicas

* Evidencias volátiles y no volátiles

En el contexto de la auditoría informática, las "evidencias" son los registros y documentos que los auditores utilizan para respaldar sus hallazgos y conclusiones. Estas evidencias se pueden clasificar en dos tipos: volátiles y no volátiles.

* Evidencias volátiles

En el contexto de la auditoría informática, las evidencias volátiles son registros o datos que pueden cambiar o desaparecer rápidamente, lo que dificulta su recolección y preservación. Estas evidencias se generan en tiempo real y son temporales, lo que las hace críticas para el proceso de auditoría, ya que su pérdida o alteración podría afectar los resultados y conclusiones obtenidos.

Entre las evidencias volátiles más comunes en la auditoría informática se encuentran los registros de actividad en tiempo real, los datos de memoria caché y los registros de transacciones en línea. Los registros de actividad en tiempo real son aquellos que se generan mientras un sistema o aplicación se encuentra en funcionamiento. Estos registros pueden incluir información sobre el uso de la red, la actividad del usuario, los procesos en ejecución y otros datos que son importantes para la auditoría.

Los datos de memoria caché son registros temporales que se almacenan en la memoria de un dispositivo mientras se está navegando por la web o utilizando una aplicación. Estos datos pueden incluir información como las páginas web visitadas, los datos de formularios ingresados, entre otros. Los datos de memoria caché son importantes en la auditoría informática porque pueden proporcionar información valiosa sobre las actividades realizadas en un dispositivo, incluso si los datos no se han guardado de manera permanente.

Los registros de transacciones en línea son registros que se generan durante el proceso de transacciones en línea, como compras en línea, transferencias de dinero, entre otros. Estos registros contienen información detallada sobre la transacción, como la fecha, la hora, el monto y otros datos relevantes. Los registros de transacciones en línea son importantes en la auditoría informática porque pueden ayudar a detectar posibles fraudes o errores en el proceso de transacción.

Para recolectar y preservar adecuadamente las evidencias volátiles, los auditores informáticos deben utilizar herramientas y técnicas especializadas que les permitan capturar y almacenar los datos de manera precisa y eficiente.

* Evidencias no volátiles

En el contexto de la auditoría informática, las evidencias no volátiles son documentos y registros que se encuentran en soportes físicos o electrónicos que no cambian fácilmente o que pueden ser recuperados de manera precisa. Estas evidencias pueden incluir informes impresos, facturas, contratos, correos electrónicos, registros de bases de datos, archivos de texto, archivos de audio y video, entre otros.

Las evidencias no volátiles se caracterizan por ser relativamente fáciles de recolectar y preservar, ya que se pueden almacenar en medios físicos o electrónicos que permiten su acceso posterior. Estas evidencias son importantes en la auditoría informática porque proporcionan un respaldo documental y permiten la verificación y validación de los hallazgos encontrados durante la auditoría.

Algunos ejemplos de evidencias no volátiles que pueden ser utilizadas en la auditoría informática incluyen los contratos y acuerdos que se hayan celebrado entre las partes involucradas, las facturas y comprobantes de pago que se hayan emitido y recibido, los registros de actividad de las aplicaciones y sistemas informáticos, las políticas y procedimientos de seguridad informática, entre otros.

* Orden de Preservación de las evidencias digitales

* Registros, memoria caché, memoria de periféricos
* Memoria física
* Estado de las conexiones de red
* Ficheros temporales del sistema
* Procesos que se están ejecutando en ese momento
* Discos duros, rígidos
* Copias de Seguridad
* Datos y registros remotos
* Configuración física y topología de red
* Medios ópticos, permanentes y documentos impresos.

Etiquetado de evidencias

Cadena de custodia

Ficheros y directorios ocultos

Información oculta del sistema

Recuperación de ficheros borrados

### Guía para la selección de las herramientas de análisis forense

*  FireEye[​](http://localhost:3000/docs/MF0488_3/analisis_forense_informatico#fireeye)
https://fireeye.market/

* FTK - Forensic ToolKit[​](http://localhost:3000/docs/MF0488_3/analisis_forense_informatico#ftk---forensic-toolkit)

Forensic Toolkit (FTK) es un software informático forense de Exterro/AccessData, está diseñado para escanear un disco duro en busca de diversos tipos de información. Entre sus capacidades, FTK puede localizar potencialmente correos electrónicos eliminados y realizar un escaneo de cadenas de texto de un disco con el fin de utilizarlas como diccionario de contraseñas para fines de descifrado de cifrado.

FTK se utiliza a menudo junto con un programa de imágenes de disco llamado FTK Imager. Esta herramienta permite a los usuarios guardar una imagen de un disco duro en uno o varios segmentos que pueden reconstruirse posteriormente. Además, puede calcular valores hash MD5 y SHA1 y verificar la integridad de los datos de la imagen para garantizar su coherencia con la imagen forense. La imagen forense puede guardarse en varios formatos, como DD/raw, E01 y AD1.

   * https://www.exterro.com/forensic-toolkit

   * https://www.reydes.com/d/?q=Crear_la_Imagen_Forense_desde_una_Unidad_utilizando_FTK_Imager

* Volatility

https://www.volatilityfoundation.org/


### Cursos de Análisis Forense Informático

* [WikiSET](https://asiamina.github.io/WikiSET/)

* [Un Curso de Forense Digital](https://github.com/asiamina/A-Course-on-Digital-Forensics)

* [Encase](https://www.opentext.com/products/encase-forensic)

### Enlaces

   * https://cfreds.nist.gov/
   *  [Forensic focus](https://www.forensicfocus.com/webinars/computer-forensic-reference-data-sets-for-digital-evidence/)
   * [LinuxForensicsScenario](https://drive.google.com/drive/folders/1_C-YorlEjuiCF6dBPmKhLd2Z7l43Q9YN)
   * https://soji256.medium.com/where-can-you-find-images-that-you-can-use-to-learn-forensics-141c6c8cdc9e
   * https://cfreds-archive.nist.gov/data_leakage_case/leakage-answers.pdf


*  Collect Memory Dump

Collect-MemoryDump: creación automatizada de instantáneas de memoria de Windows para Digital Forensics and Incident Response (DFIR).

Collect-MemoryDump.ps1 es un script de PowerShell que se utiliza para recopilar una instantánea de la memoria de un sistema Windows en vivo (de una manera sólida desde el punto de vista forense).

Características


* Comprueba el nombre de host y el tamaño de la memoria física antes de iniciar la adquisición de memoria
* Comprueba si tiene suficiente espacio libre en disco para guardar el archivo de volcado de memoria
* Recopila un volcado de memoria física sin formato con DumpIt, Magnet RamCapture y WinPMEM
* Recopila un volcado de bloqueo de Microsoft con DumpIt para Comae Beta de Magnet Idea Lab
* Comprueba los volúmenes cifrados con Magnet Forensics Encrypted Disk Detector
* Recopila la clave de recuperación de BitLocker
* Comprueba las herramientas de seguridad de punto final instaladas (AntiVirus y EDR)
* Enumera toda la información necesaria del host de destino para enriquecer su flujo de trabajo DFIR


Enlaces Collect Memory Dump


* https://github.com/evild3ad/Collect-MemoryDump
* https://noticiasseguridad.com/tutoriales/collect-memorydump-una-gran-herramienta-para-el-analisis-forense-digital-para-crear-automaticamente-instantaneas-de-memoria-de-windows/




#  Recursos 

* 


## Enalaces Documentación 

* https://www.ccn-cert.cni.es/es/informes/informes-ccn-cert-publicos/6939-ccn-cert-bp-29-gestion-de-crisis-para-ciberincidentes-en-entidades-locales-2/file?format=html
* https://www.ccn-cert.cni.es/es/informes/informes-ccn-cert-publicos/6431-aproximacio-n-al-marco-de-gobernanza-de-la-ciberseguridad/file?format=html
* https://www.incibe.es/incibe-cert
* https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf
* https://www.incibe.es/sites/default/files/contenidos/guias/doc/guia_nacional_notificacion_gestion_ciberincidentes.pdf

## 

