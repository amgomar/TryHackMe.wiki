# INDICE MODULOS DE APRENDIZAJE 


![image](https://github.com/amgomar/TryHackMe/assets/108897474/9bd49c7e-415c-41bf-8e63-607346c300cb)

![image](https://github.com/amgomar/TryHackMe/assets/108897474/865e5d29-294a-445b-a4ef-1b903c66442e)


***

## MODULO 1 FRAMEWORKS - MARCOS DE CIBERDEFENSA

Salas: 

![image](https://github.com/amgomar/TryHackMe/assets/108897474/d76e879c-c1b1-4d70-918c-c81ee3928de6)


***

## MODULO 2 Cyber Threat Intelligence  | Inteligencia sobre amenazas cibernñeticas


![image](https://github.com/amgomar/TryHackMe/assets/108897474/1d7c639c-1847-47a6-a7a4-71f8ac41b013)


###  Intro to Cyber Threat Intelligence 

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