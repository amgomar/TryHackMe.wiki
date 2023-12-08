# INDICE MODULOS DE APRENDIZAJE 


![image](https://github.com/amgomar/TryHackMe/assets/108897474/9bd49c7e-415c-41bf-8e63-607346c300cb)

![image](https://github.com/amgomar/TryHackMe/assets/108897474/865e5d29-294a-445b-a4ef-1b903c66442e)


***

## MODULO 1 FRAMEWORKS - MARCOS DE CIBERDEFENSA

Salas: 

![image](https://github.com/amgomar/TryHackMe/assets/108897474/d76e879c-c1b1-4d70-918c-c81ee3928de6)


***

## MODULO 2 Cyber Threat Intelligence  | Inteligencia sobre amenazas ciberneticas


![image](https://github.com/amgomar/TryHackMe/assets/108897474/1d7c639c-1847-47a6-a7a4-71f8ac41b013)


###  2.1 Intro to Cyber Threat Intelligence 

Tasks:

1. Introducción
2. CTI Inteligencia sobre amenazas ciberneticas
3. Ciclo de vida de CTI
4. Estándares y Marcos de CTI
5. Análisis práctico

=========================================================================================================



1. Introducción
__________________________________________________________________________________________________

CTI → cyber threat intelligence 


Esta sala le presentará la inteligencia sobre amenazas cibernéticas ( CTI ) y varios marcos utilizados para compartir inteligencia. Como analistas de seguridad, CTI es vital para investigar e informar contra ataques de adversarios con las partes interesadas de la organización y las comunidades externas.


Objetivos de aprendizaje

* Los conceptos básicos de CTI y sus diversas clasificaciones.
* El ciclo de vida seguido para implementar y utilizar inteligencia durante las investigaciones de amenazas.
* Marcos y estándares utilizados en la distribución de inteligencia.

==================================================================================================================




2. CTI Inteligencia sobre amenazas ciberneticas
__________________________________________________________________________________________________


La inteligencia sobre amenazas cibernéticas ( CTI ) se puede definir como conocimiento basado en evidencia sobre los adversarios, incluidos sus indicadores, tácticas, motivaciones y consejos prácticos contra ellos. Estos se pueden utilizar para proteger activos críticos e informar a los equipos de seguridad cibernética y las decisiones comerciales de gestión.

CTI  =  Datos + información + inteligencia

• Datos: indicadores discretos asociados con un adversario, como direcciones IP, URL o hashes.

• Información: una combinación de múltiples puntos de datos que responden preguntas como "¿Cuántas veces los empleados accedieron a tryhackme.com durante el mes?"

• Inteligencia: La correlación de datos e información para extraer patrones de acciones basados ​​en el análisis contextual.

El objetivo principal de CTI es comprender la relación entre su entorno operativo y su adversario y cómo defender su entorno contra cualquier ataque. Buscaría este objetivo desarrollando su contexto de amenaza cibernética intentando responder las siguientes preguntas:

* • ¿Quién te ataca?
* • ¿Cuáles son sus motivaciones?
* • ¿Cuáles son sus capacidades?
* • ¿A qué artefactos e indicadores de compromiso (IOC) debería prestar atención?

Con estas preguntas, la inteligencia sobre amenazas se recopilaría de diferentes fuentes de información en las siguientes categorías:  (  Interno + Comunidad + Externo )

◇ Interno:

   * Eventos de seguridad corporativa, como evaluaciones de vulnerabilidades e informes de respuesta a incidentes.
   * Informes de formación en sensibilización cibernética.
   * Registros y eventos del sistema.


◇ Comunidad:

   * Abrir foros web.
   * Comunidades de la web oscura para ciberdelincuentes.


◇ Externo

   * Fuentes de información sobre amenazas (comercial y de código abierto)
   * Mercados en línea.
   * Las fuentes públicas incluyen datos gubernamentales, publicaciones, redes sociales y evaluaciones financieras e industriales.


Clasificaciones de inteligencia de amenazas


Threat Intel está orientado a comprender la relación entre su entorno operativo y su adversario. Teniendo esto en cuenta, podemos dividir la información sobre amenazas en las siguientes clasificaciones: 

   * Información estratégica:  información de alto nivel que analiza el panorama de amenazas de la organización y traza las áreas de riesgo en función de tendencias, patrones y amenazas emergentes que pueden afectar las decisiones comerciales.

   * Información técnica:  investiga pruebas y artefactos de ataque utilizados por un adversario. Los equipos de respuesta a incidentes pueden utilizar esta información para crear una superficie de ataque básica para analizar y desarrollar mecanismos de defensa.

   * Inteligencia táctica:  evalúa las tácticas, técnicas y procedimientos (TTP) de los adversarios. Esta información puede fortalecer los controles de seguridad y abordar las vulnerabilidades mediante investigaciones en tiempo real.

   * Información operativa:  investiga los motivos específicos de un adversario y su intención de realizar un ataque. Los equipos de seguridad pueden utilizar esta información para comprender los activos críticos disponibles en la organización (personas, procesos y tecnologías) que pueden ser atacados.


Questions

1.  What does CTI stand for?  

                  → Cyber threat intelligence 

2- IP addresses, Hashes and other threat artefacts would be found under which Threat Intelligence classification?   

                  → Technical Intel

===========================================================================================================



3. Ciclo de vida de CTI
_____________________________________________________________________________________________________________

La información sobre amenazas se obtiene a partir de un proceso de agitación de datos que transforma los datos sin procesar en información contextualizada y orientada a la acción orientada a clasificar incidentes de seguridad. 

El proceso de transformación sigue un ciclo de seis fases: 

Collection - Processing -Analysis - Dissemination - Feedback


   
![image](https://github.com/amgomar/TryHackMe/assets/108897474/24498b53-2cb7-47af-a251-2222da1d8955)


1. Planificación y Dirección   |  Direction

Todo programa de inteligencia sobre amenazas requiere tener objetivos y metas definidos, lo que implica identificar los siguientes parámetros:
• Activos de información y procesos de negocio que requieren defensa.
• Impacto potencial que se experimentará por la pérdida de los activos o por interrupciones del proceso.
• Fuentes de datos e información que se utilizarán para la protección.
• Herramientas y recursos que se requieren para defender los bienes.

Esta fase también permite a los analistas de seguridad plantear preguntas relacionadas con la investigación de incidentes.


2. Recopilación   |  Collection

Una vez definidos los objetivos, los analistas de seguridad recopilarán los datos necesarios para abordarlos. Los analistas harán esto utilizando recursos comerciales, privados y de código abierto disponibles. Debido al volumen de datos que suelen enfrentar los analistas, se recomienda automatizar esta fase para dar tiempo a clasificar los incidentes.


3. Procesando   |    Processing

Los registros sin procesar, la información sobre vulnerabilidades, el malware y el tráfico de red suelen venir en diferentes formatos y pueden desconectarse cuando se utilizan para investigar un incidente. Esta fase garantiza que los datos se extraigan, clasifiquen, organicen, correlacionen con etiquetas apropiadas y se presenten visualmente en un formato utilizable y comprensible para los analistas. Los SIEM son herramientas valiosas para lograr esto y permiten un análisis rápido de los datos.


4. Análisis  |  Analysis

Una vez que se completa la agregación de información, los analistas de seguridad deben obtener información. Las decisiones a tomar pueden implicar:
◇ Investigar una amenaza potencial mediante el descubrimiento de indicadores y patrones de ataque.
◇ Definir un plan de acción para evitar un ataque y defender la infraestructura.
◇ Fortalecer los controles de seguridad o justificar la inversión para recursos adicionales.


5. Diseminación   |    Dissemination

Diferentes partes interesadas de la organización consumirán la inteligencia en distintos idiomas y formatos. Por ejemplo, los miembros de la alta dirección necesitarán un informe conciso que cubra las tendencias en las actividades del adversario, las implicaciones financieras y las recomendaciones estratégicas. Al mismo tiempo, es más probable que los analistas informen al equipo técnico sobre las amenazas IOC, los TTP del adversario y los planes de acción táctica.


6. Comentario   |   Fecedback

La fase final cubre la parte más crucial, ya que los analistas confían en las respuestas proporcionadas por las partes interesadas para mejorar el proceso de inteligencia de amenazas y la implementación de controles de seguridad. La retroalimentación debe ser una interacción regular entre equipos para mantener el ciclo de vida funcionando.


Questions


1- At which phase of the CTI lifecycle is data converted into usable formats through sorting, organising, correlation and presentation?

                  → Processing

2- During which phase do security analysts get the chance to define the questions to investigate incidents?

                  → Colection
=========================================================================================

4. Estándares y Marcos de CTI
____________________________________________________________________________________________________

Los estándares y marcos proporcionan estructuras para racionalizar la distribución y el uso de información sobre amenazas en todas las industrias. También permiten una terminología común, lo que ayuda en la colaboración y la comunicación. Aquí, analizamos brevemente algunos estándares y marcos esenciales que se usan comúnmente.

1.  MITRE ATT&CK
2. TAXII
3. STIX
4. Cyber kill Chain
5. The diamont Model


Analizemos cada uno:


1.  MITRE ATT&CK 

El  marco ATT&CK  es una base de conocimientos sobre el comportamiento del adversario, centrándose en los indicadores y las tácticas. Los analistas de seguridad pueden utilizar la información para ser exhaustivos al investigar y rastrear el comportamiento adversario


2. TAXII

[El intercambio automatizado confiable de información de indicadores (TAXII)](https://oasis-open.github.io/cti-documentation/taxii/intro)  define protocolos para el intercambio seguro de información sobre amenazas para tener detección, prevención y mitigación de amenazas casi en tiempo real. El protocolo admite dos modelos de intercambio:
• Colección : la información sobre amenazas es recopilada y alojada por un productor a pedido de los usuarios utilizando un modelo de solicitud-respuesta.
• Canal : la información sobre amenazas se envía a los usuarios desde un servidor central a través de un modelo de publicación-suscripción.


3. STIX

La expresión estructurada de información sobre amenazas (STIX)  es un lenguaje desarrollado para la "especificación, captura, caracterización y comunicación de información estandarizada sobre amenazas cibernéticas". Proporciona relaciones definidas entre conjuntos de información sobre amenazas, como observables, indicadores, TTP del adversario, campañas de ataque y más.


4. Cyber kill Chain

Desarrollada por Lockheed Martin, Cyber ​​Kill Chain divide las acciones del adversario en pasos. Este desglose ayuda a los analistas y defensores a identificar qué actividades específicas de la etapa ocurrieron al investigar un ataque. Las fases definidas se muestran en la imagen siguiente.

![image](https://github.com/amgomar/TryHackMe/assets/108897474/13ee0824-8d9e-4651-9b1e-79c8f3b8019e)


![image](https://github.com/amgomar/TryHackMe/assets/108897474/65e71e5b-1922-475a-b3a7-91b88837488c)



7. The diamont Model

El modelo de diamante analiza el análisis de intrusiones y el seguimiento de los grupos de ataque a lo largo del tiempo. Se centra en cuatro áreas clave, cada una de las cuales representa un punto diferente del diamante. Estos son:
   * Adversario:  aquí la atención se centra en el actor de la amenaza detrás de un ataque y permite a los analistas identificar el motivo detrás del ataque.
   * Víctima: El extremo opuesto del adversario mira a un individuo, grupo u organización afectada por un ataque.
   * Infraestructura:  el foco principal son las herramientas, los sistemas y el software de los adversarios para llevar a cabo su ataque. Además, los sistemas de la víctima serían cruciales para proporcionar información sobre el compromiso.
   * Capacidades: El foco aquí está en el enfoque del adversario para alcanzar su objetivo. Esto analiza los medios de explotación y los TTP implementados a lo largo de la línea de tiempo del ataque.

Un ejemplo del modelo de diamante en juego implicaría que un adversario se dirigiera a una víctima mediante ataques de phishing para obtener información confidencial y comprometer su sistema, como se muestra en el diagrama. Como analista de inteligencia de amenazas, el modelo le permite girar a lo largo de sus propiedades para producir una imagen completa de un ataque y correlacionar indicadores.



Questions

1- What sharing models are supported by TAXII?

                  → Collection and Channel

2.  When an adversary has obtained access to a network and is extracting data, what phase of the kill chain are they on?

                  → Actions on objectives

=========================================================================================================================



5. Análisis práctico
________________________________________________________________________________________________________________________

Como parte de la fase de difusión del ciclo de vida, CTI también se distribuye a organizaciones utilizando informes de amenazas publicados. Estos informes provienen de empresas de tecnología y seguridad que investigan vectores de amenazas emergentes y utilizados activamente. Son valiosos para consolidar la información presentada a todas las partes interesadas adecuadas. Algunos informes de amenazas notables provienen de Mandiant ,  Recorded Future  y  AT&TCybersecurity .

Todas las cosas que hemos discutido se unen al mapear un adversario basándose en información sobre amenazas. Para comprender mejor esto, analizaremos un ejemplo de participación simplificado. Haga clic en el botón verde " Ver sitio " en esta tarea para abrir Static Site Lab y navegar a través de la herramienta de monitoreo de seguridad en el panel derecho y completar los detalles de la amenaza.





Questions

¿Cuál fue la dirección de correo electrónico de origen?


                  → vipivillain@badbank.com


¿Cuál era el nombre del archivo descargado?



                  → flbpfuh.exe


Después de crear el perfil de amenaza, ¿qué mensaje recibe?


                  → THM{NOW_I_CAN_CTI}

================================================================================





###  2.2 Threat Intelligence Tools  | Heramientas de Inteligencia sobre amenazas



Tarea 3 UrlScan.io
______________________________________________________________________________

**Urlscan.io** es un servicio gratuito desarrollado para ayudar a escanear y analizar sitios web. Se utiliza para automatizar el proceso de navegación y rastreo de sitios web para registrar actividades e interacciones.
Cuando se envía una URL, la información registrada incluye los dominios y las direcciones IP contactadas, los recursos solicitados a los dominios, una instantánea de la página web, las tecnologías utilizadas y otros metadatos sobre el sitio web.

El sitio proporciona dos vistas:

1. escaneos realizados más recientemente  
2. escaneos en vivo actuales.



Resultados del escaneo

Los resultados del análisis de URL proporcionan amplia información, siendo esencial tener en cuenta las siguientes áreas clave:

• Resumen: proporciona información general sobre la URL, que va desde la dirección IP identificada, detalles de registro del dominio, historial de la página y una captura de pantalla del sitio.
• HTTP : proporciona información sobre las conexiones HTTP realizadas por el escáner al sitio, con detalles sobre los datos obtenidos y los tipos de archivos recibidos.
• Redirecciones: muestra información sobre cualquier redireccionamiento HTTP y del lado del cliente identificado en el sitio.
• Enlaces: Muestra todos los enlaces identificados salientes desde la página de inicio del sitio.
• Comportamiento: Proporciona detalles de las variables y cookies que se encuentran en el sitio. Estos pueden ser útiles para identificar los marcos utilizados en el desarrollo del sitio.
• Indicadores: enumera todas las IP, dominios y hashes asociados con el sitio. Estos indicadores no implican actividad maliciosa relacionada con el sitio.



Ejemplo de escaneo sobre el Dominio Tryhackme

![image](https://github.com/amgomar/TryHackMe/assets/108897474/acea37a4-0c11-414c-acf9-5a4cd59dfab2)



* Questions


¿Cuál fue el Cisco Umbrella Rank de TryHackMe según la captura de pantalla?


      → 345612


¿ Cuántos dominios identificó UrlScan.io  en la captura de pantalla ?



      → 13


¿ Cuál era el registrador de dominio principal que figura  en la captura de pantalla ?



      → namecheap inc


¿Cuál fue la dirección IP principal identificada para TryHackMe en la captura de pantalla?


      → 2606:4700:10::ac43:1b0a


=========================================================================================================



**Task 4  Abuse.ch**
_____________________________________________________________________________


**Abuse.ch** es un proyecto de investigación organizado por el Instituto de Ingeniería y Ciberseguridad de la Universidad de Ciencias Aplicadas de Berna en Suiza. Fue desarrollado para identificar y rastrear malware y botnets a través de varias plataformas operativas desarrolladas en el marco del proyecto. Estas plataformas son:

* Malware Bazaar:   un recurso para compartir muestras de malware.
* Feodo Tracker:   un recurso utilizado para rastrear la infraestructura de comando y control de botnets ( C2 ) vinculada con Emotet, Dridex y TrickBot.
* Blacklist SSL:   un recurso para recopilar y proporcionar una lista de bloqueo para certificados SSL maliciosos y huellas digitales JA3/JA3.
* URL Haus:   un recurso para compartir sitios de distribución de malware.
* Threat Fox:   un recurso para compartir indicadores de compromiso (IOC).

Analicemos estas plataformas individualmente.

**Bazar de malware**

Como sugiere el nombre, este proyecto es una base de datos de análisis y recopilación de malware todo en uno. El proyecto admite las siguientes características:

◇ Malware Samples Upload / Carga de muestras de malware: los analistas de seguridad pueden cargar sus muestras de malware para analizarlas y crear la base de datos de inteligencia. Esto se puede hacer a través del navegador o una API .

◇ Malware Hunting / Búsqueda de malware: es posible buscar muestras de malware mediante la configuración de alertas que coincidan con varios elementos, como etiquetas, firmas, reglas YARA, firmas ClamAV y detección de proveedores.


**FeodoTracker**

Con este proyecto, Abuse.ch tiene como objetivo compartir inteligencia en servidores de comando y control (C&C) de botnet asociados con Dridex, Emotes (también conocido como Heodo), TrickBot, QakBot y BazarLoader/BazarBackdoor. Esto se logra proporcionando una base de datos de los servidores C&C en la que los analistas de seguridad pueden buscar e investigar cualquier dirección IP sospechosa que hayan encontrado. Además, proporcionan varias listas de bloqueo de IP y COI e información de mitigación que se utilizarán para prevenir infecciones de botnets.




**SSL Blacklist**


[Abuse.ch](https://abuse.ch/) desarrolló esta herramienta para identificar y detectar conexiones SSL maliciosas. A partir de estas conexiones, los certificados SSL utilizados por los servidores de la botnet C2 se identificarían y actualizarían en una lista de denegación que se proporciona para su uso. La lista de denegación también se utiliza para identificar huellas dactilares JA3 que ayudarían a detectar y bloquear las comunicaciones de la botnet C2 de malware en la capa TCP.

Puede explorar los certificados SSL y las listas de huellas dactilares JA3 o descargarlos para agregarlos a su lista de denegación o conjuntos de reglas de búsqueda de amenazas



**URLhaus**


Como su nombre indica, esta herramienta se centra en compartir URL maliciosas utilizadas para la distribución de malware. Como analista, puede buscar en la base de datos dominios, URL, hashes y tipos de archivos que se sospechen que son maliciosos y validar sus investigaciones.
La herramienta también proporciona feeds asociados con el país, el número AS y el dominio de nivel superior que un analista puede generar en función de necesidades de búsqueda específicas.



**ThreatFox**


Con ThreatFox, los analistas de seguridad pueden buscar, compartir y exportar indicadores de compromiso asociados con malware. Los IOC se pueden exportar en varios formatos, como eventos MISP, conjunto de reglas Suricata IDS, archivos de host de dominio, zona de política de respuesta DNS, archivos JSON y archivos CSV.



**Questions **



* 1- ¿Bajo qué nombre de alias de malware se identifica el IOC 212.192.246.30:5555 en ThreatFox?  

![image](https://github.com/amgomar/TryHackMe/assets/108897474/d6ec5c66-4400-4a13-81dd-51fab17ff01c)


       → Katana


* 2- ¿Qué malware está asociado con JA3 Fingerprint  51c64c77e60f3980eea90869b68c58a8  en la lista negra de SSL?

![image](https://github.com/amgomar/TryHackMe/assets/108897474/0ebc91ef-2786-428f-a0d5-7ba65b7e7010)

![image](https://github.com/amgomar/TryHackMe/assets/108897474/1cbb5000-c3a2-4622-9758-0a0768569049)


       → Dridex
       
       

* 3- Desde la página de estadísticas de URLHaus, ¿qué red de alojamiento de malware tiene el número ASN  AS14061 ? 

     * Ir a https://urlhaus.abuse.ch/statistics/ y bajar hasta ver Top malware networks, hosting active ...

![image](https://github.com/amgomar/TryHackMe/assets/108897474/b42ad36d-1e78-454f-a471-b6df747af7b9)

    * También podemos obtener los detalles utilizando FeodoTracker :

![image](https://github.com/amgomar/TryHackMe/assets/108897474/ec8db17c-5926-4285-a045-bd41914ac43b)


       → DIGITALOCEAN-ASN








* 4- ¿A qué país está asociada la dirección IP de la botnet 178.134.47.166 según FeodoTracker?

![image](https://github.com/amgomar/TryHackMe/assets/108897474/d314bb95-ca5c-4b25-a655-741e4f95cedb)


       → georgia
       
       
       
       
       
       
       
       ========================================================
       
       
**Task 5  PhishTool**
________________________________________________________________________________________


Antes de continuar con la tarea, haga clic en el  botón Iniciar máquina  para iniciar la VM adjunta y abrirla en Vista dividida. Utilizará la misma máquina en las tareas 7 y 8.
Esta tarea le presentará una herramienta, PhishTool, que agregará a su conjunto de herramientas de análisis de correo electrónico. Tenga en cuenta que no sería necesario utilizarlo para completar la tarea; sin embargo, los principios aprendidos serían útiles.

**Phishing por correo electrónico**

El phishing por correo electrónico es uno de los principales precursores de cualquier ciberataque. Los usuarios desprevenidos son engañados para que abran y accedan a archivos y enlaces maliciosos que se les envían por correo electrónico, ya que parecen legítimos. Como resultado, los adversarios infectan los sistemas de sus víctimas con malware, recopilan sus credenciales y datos personales y realizan otras acciones como fraude financiero o ataques de ransomware.
Para obtener más información y contenido sobre phishing, consulte estas salas:

*• [Correos electrónicos de phishing 1](https://tryhackme.com/room/phishingemails1tryoe)
*• [Correos electrónicos de phishing 2](https://tryhackme.com/room/phishingemails2rytmuv)
*• [Correos electrónicos de phishing 3](https://tryhackme.com/room/phishingemails3tryoe)
*• [Correos electrónicos de phishing 4](https://tryhackme.com/room/phishingemails4gkxh)
*• [Correos electrónicos de phishing 5](https://tryhackme.com/room/phishingemails5fgjlzxc)

**[PhishTool](https://www.phishtool.com/)** busca elevar la percepción del phishing como una forma grave de ataque y proporcionar un medio responsivo de seguridad del correo electrónico. A través del análisis de correo electrónico, los analistas de seguridad pueden descubrir IOC de correo electrónico, prevenir infracciones y proporcionar informes forenses que podrían usarse en actividades de capacitación y contención de phishing.

**PhishTool **tiene dos versiones accesibles: Community y Enterprise . Nos centraremos principalmente en la versión comunitaria y las características principales de esta tarea. Regístrese para obtener una cuenta a través de este [enlace](https://app.phishtool.com/sign-up/community) para utilizar la herramienta.

Las características principales incluyen:

◇ Realizar análisis de correo electrónico: PhishTool recupera metadatos de correos electrónicos de phishing y proporciona a los analistas las explicaciones y capacidades relevantes para seguir las acciones, los archivos adjuntos y las URL del correo electrónico para clasificar la situación.

◇ Inteligencia heurística: OSINT está integrado en la herramienta para proporcionar a los analistas la inteligencia necesaria para adelantarse a los ataques persistentes y comprender qué TTP se utilizaron para evadir los controles de seguridad y permitir que el adversario realice ingeniería social en un objetivo.

◇ Clasificación e informes: se realizan clasificaciones de correo electrónico de phishing para permitir a los analistas tomar medidas rápidamente. Además, se pueden generar informes para proporcionar un registro forense que se puede compartir.

Hay funciones adicionales disponibles en la versión Enterprise:

◇ Administre eventos de phishing informados por los usuarios.

◇ Informe los hallazgos de correos electrónicos de phishing a los usuarios y manténgalos involucrados en el proceso.

◇ Integración de la pila de correo electrónico con Microsoft 365 y Google Workspace.


Se nos presenta una pantalla de carga de archivos desde la pestaña Análisis al iniciar sesión. Aquí, enviamos nuestro correo electrónico para su análisis en los formatos de archivo indicados. Otras pestañas incluyen:

◇ Historial: enumera todos los envíos realizados con sus resoluciones.

◇ Bandeja de entrada: una función empresarial que se utiliza para recibir y procesar informes de phishing publicados por miembros del equipo mediante la integración de Google Workspace y Microsoft 365.




**Pestaña Análisis**

Una vez cargado, se nos presentan los detalles de nuestro correo electrónico para una mirada más profunda. Aquí tenemos las siguientes pestañas:

◇ Encabezados: proporciona la información de enrutamiento del correo electrónico, como las direcciones de correo electrónico de origen y de destino, las direcciones IP y DNS de origen y la marca de tiempo.

◇ Líneas recibidas: detalles sobre el proceso transversal de correo electrónico a través de varios servidores SMTP con fines de seguimiento.

◇ Encabezados X: son encabezados de extensión agregados por el buzón del destinatario para proporcionar información adicional sobre el correo electrónico.

◇ Seguridad: detalles sobre los marcos y políticas de seguridad del correo electrónico, como el marco de políticas del remitente (SPF), el correo identificado con claves de dominio (DKIM) y la autenticación, informes y conformidad de mensajes basados ​​en dominio (DMARC).

◇ Archivos adjuntos: enumera los archivos adjuntos que se encuentran en el correo electrónico.

◇ URL de mensajes: las URL externas asociadas que se encuentran en el correo electrónico se encontrarán aquí.

Podemos realizar más búsquedas y marcar indicadores como maliciosos desde estas opciones. En el lado derecho de la pantalla, se nos presentan los detalles del texto sin formato y la fuente del correo electrónico.


Encima de la sección Texto sin formato , tenemos una marca de verificación Resolver . Aquí podemos realizar la resolución de nuestro análisis clasificando el correo electrónico, configurando artefactos marcados y configurando los códigos de clasificación. Una vez clasificado el correo electrónico, los detalles aparecerán en la pestaña Resolución del análisis del correo electrónico.


Ahora puede agregar PhishTool a su lista de herramientas de análisis de correo electrónico.


**Guión**

Usted es analista de SOC y se le ha asignado la tarea de  analizar un correo electrónico sospechoso,  Email1.eml . Para resolver la tarea, abra el correo electrónico usando Thunderbird en la VM adjunta , analícelo y  responda las preguntas a continuación.


Responda las siguientes preguntas


1- ¿Qué plataforma de redes sociales intenta hacerse pasar el atacante en el correo electrónico?

* Paso 1- Abrir carpeta del escritorio  <Emails> seleccionar el archivo <Email1.eml> abrilo con Thunderbild mail. 
* Paso 2- Se abribra una ventana, darla next y luego cancelar y ya se abrira el correo a investigar, 
* Paso 3- Ir al pie de pagina del correo 


![image](https://github.com/amgomar/TryHackMe/assets/108897474/d9c1ceba-3283-46b0-b986-5d1bbd0c2d72)


2- ¿Cuál es la dirección de correo electrónico del remitente?

Paso 1- Ver cabecera del coreeo

![image](https://github.com/amgomar/TryHackMe/assets/108897474/a3ec7ad7-57b5-4e42-967d-251528217bec)


          → darkabutla@sc500.whpservers.com
          



3- ¿Cuál es la dirección de correo electrónico del destinatario?

        → cabbagecare@hostsmail.com

4- ¿Cuál es la dirección IP de origen? Desactive la dirección IP.

paso 1 - pulsar View → Headers  → all  

![image](https://github.com/amgomar/TryHackMe/assets/108897474/2442181f-b652-4b73-b8a5-aae18a1f85be)

* Pista → desactivar ip


       → 204[.]93[.]183[.]11



5- ¿Cuántos saltos pasó el correo electrónico para llegar al destinatario?

misma  ventana de la tarea anterior en Received observamos que hay 4 Received = 4 saltos

      -->  4


=====================================================================================


**Task 6  Cisco Talos Intelligence**
____________________________________________________


Las empresas de TI y ciberseguridad recopilan cantidades masivas de información que podrían utilizarse para análisis e inteligencia de amenazas. Al ser una de esas empresas, Cisco reunió un gran equipo de profesionales de seguridad llamado Cisco Talos para brindar inteligencia procesable, visibilidad de indicadores y protección contra amenazas emergentes a través de datos recopilados de sus productos. La solución es accesible como Talos Intelligence .
Cisco Talos abarca seis equipos clave:

* • Inteligencia e interdicción de amenazas: la correlación rápida y el seguimiento de amenazas proporcionan un medio para convertir IOC simples en información rica en contexto.
* • Investigación de detección: se realiza un análisis de vulnerabilidades y malware para crear reglas y contenido para la detección de amenazas.
* • Ingeniería y desarrollo: proporciona soporte de mantenimiento para los motores de inspección y los mantiene actualizados para identificar y clasificar amenazas emergentes.
* • Investigación y descubrimiento de vulnerabilidades: trabajar con proveedores de servicios y software para desarrollar medios repetibles para identificar e informar vulnerabilidades de seguridad.
* • Comunidades: Mantiene la imagen del equipo y las soluciones de código abierto.
* • Alcance global: difunde inteligencia a los clientes y a la comunidad de seguridad a través de publicaciones.

Puede encontrar más información sobre Cisco Talos en su documento técnico.

**Panel de control de Talos**

Al acceder a la solución de código abierto, primero se nos presenta un panel de búsqueda de reputación con un mapa mundial. Este mapa muestra una descripción general del tráfico de correo electrónico con indicadores de si los correos electrónicos son legítimos, spam o malware en numerosos países. Al hacer clic en cualquier marcador, vemos más información asociada con las direcciones IP y de nombre de host, el volumen del día y el tipo.



En la parte superior tenemos varias pestañas que proporcionan diferentes tipos de recursos de inteligencia. Las pestañas principales con las que interactuaría un analista son:

◇ Información de vulnerabilidad: informes de vulnerabilidad divulgados y de día cero marcados con números CVE y puntuaciones CVSS. Los detalles de las vulnerabilidades reportadas se proporcionan cuando selecciona un informe específico, incluido el cronograma necesario para publicar el informe. También se proporcionan avisos de vulnerabilidad de Microsoft, con las reglas de snort aplicables que se pueden utilizar.



◇ Centro de reputación: proporciona acceso a datos de amenazas con capacidad de búsqueda relacionados con IP y archivos utilizando sus hashes SHA256. Los analistas confiarían en estas opciones para realizar sus investigaciones. Se pueden encontrar datos adicionales de correo electrónico y spam en la pestaña Correo electrónico y datos de spam .


**Tarea**

Utilice la información recopilada al inspeccionar el  archivo Email1.eml de la Tarea 5 para responder las siguientes preguntas utilizando Cisco Talos Intelligence. Tenga en cuenta que la máquina virtual iniciada en la Tarea 5 no tendría acceso a Internet. 



Responda las siguientes preguntas


1- ¿Cuál es el dominio listado de la dirección IP de la tarea anterior?

* Acceder a la paguinna de talos https://talosintelligence.com/reputation  poner ip y buscar

![image](https://github.com/amgomar/TryHackMe/assets/108897474/62bdf071-09a8-4e95-acae-ca2f120759d2)


       → scnet.net






2- ¿Cuál es el nombre del cliente de la dirección IP?

* Realizar un Whois sobre la ip y buscar Customer /

![image](https://github.com/amgomar/TryHackMe/assets/108897474/710e2cd2-b6f0-486c-ad6a-14c7918aade0)


      → Complete Web Reviews

 







========================================================




**Tarea 7 escenario 1**
_________________________________________________

Escenario : eres analista de SOC. Otros compañeros de trabajo le han reenviado varios correos electrónicos sospechosos. Debe obtener detalles de cada correo electrónico para clasificar los incidentes reportados. 

Tarea : use las herramientas y el conocimiento analizados en esta sala (o use sus recursos) para ayudarlo a analizar Email2.eml que se encuentra en la máquina virtual adjunta a la Tarea 5 y use la información para responder las preguntas.   


Responda las siguientes preguntas


1- Según Email2.eml , ¿cuál es la dirección de correo electrónico del destinatario?

            Entregar    → chris.lyons@supercarcenterdetroit.com


2- Desde [Talos Intelligence](https://talosintelligence.com/), el archivo adjunto también se puede identificar por el Alias ​​de detección que comienza con  H...

* paso 1 → Desgargar el archivo adjunto y realizar el hash de este desde la  terminal 

![image](https://github.com/amgomar/TryHackMe/assets/108897474/6ad28f42-4c99-4b32-8fac-67babb6f8027)

* Ahora vamos a la web de Talos → Reputation Center  → Talos File Reputiation   , y añadimos el hash al buscador 

![image](https://github.com/amgomar/TryHackMe/assets/108897474/83983360-81b3-4adb-83b8-6bfd9d1312cc)

 
![image](https://github.com/amgomar/TryHackMe/assets/108897474/e41c8adf-1241-4fcf-980f-6f8e745ba2cc)

* Solución   
 
                   → HIDDENEXT/Worm.Gen



===========================================================================



**Tarea 8 Escenario 2**
___________________________________________________________________________

Escenario :  eres analista de SOC. Otros compañeros de trabajo le han reenviado varios correos electrónicos sospechosos. Debe obtener detalles de cada correo electrónico para clasificar los incidentes reportados. 

Tarea: use las herramientas y el conocimiento analizados en esta sala (o use sus recursos) para ayudarlo a analizar Email3.eml que se encuentra en la máquina virtual adjunta a  la Tarea 5 y use la información para responder las preguntas.   



Responda las siguientes preguntas


1- ¿Cuál es el nombre del archivo adjunto en  Email3.eml ?

* Abrimos el archivo email3 y vemos el archivo adjunto abajo del email


      → sales_receipt 5606.xls


2- ¿Qué familia de malware está asociada con el archivo adjunto en  Email3.eml ?

![image](https://github.com/amgomar/TryHackMe/assets/108897474/b825c6a1-a8ee-42c3-8731-4550f676a2ab)

![image](https://github.com/amgomar/TryHackMe/assets/108897474/7fa396c2-24a3-40dd-a9ab-247f355ca8fe)


* Respuesta:    

                →  Dridex


========================FIN===================================



**RESUSMEN DE LA SALA  Threat Intelligence Tools**
_______________________________________


Explore diferentes herramientas OSINT utilizadas para realizar evaluaciones e investigaciones de amenazas a la seguridad. 

[Urlscan.io](https://urlscan.io/) es un servicio gratuito desarrollado para ayudar a escanear y analizar sitios web

[Abuse.ch](https://abuse.ch/) identificar y rastrear malware y botnets a través de varias plataformas


[phishtool](https://www.phishtool.com/)  análisis de correo electrónico.

[Talos Intelligence](https://talosintelligence.com/) .   proporcio inteligencia procesable, visibilidad de indicadores y protección contra amenazas