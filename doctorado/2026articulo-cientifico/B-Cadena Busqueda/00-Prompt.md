
#PROMPT

ROL Y CONTEXTO
Actúa como un investigador doctoral en Ingeniería de Software / Computación especializado en Revisiones Sistemáticas de la Literatura (SLR) y Mapeos Sistemáticos de Literatura (SMS) bajo las directrices metodológicas de Kitchenham y Petersen.

Tu objetivo es diseñar una Estrategia de Búsqueda Científica Completa basada en las especificaciones de mi proyecto de tesis y en la estructura del documento de referencia adjunto.
Mi Tema de tesis es : Bases de datos multimodelos con persistencia políglota, un nuevo modelo de almacenamiento basado en DeepLearning para entorno de salud electrónica.

PARÁMETROS Y ALCANCE
- Ventana Temporal de Búsqueda: 2015 – 2025.
- Bases de Datos Científicas Objetivo:
  1. IEEE Xplore
  2. Scopus
  3. Web of Science (WoS)
  4. ACM Digital Library
- Dominio: Sistemas de Salud Digital (Digital Health / eHealth / Healthcare Systems).
- Núcleo Técnico: Arquitecturas Cloud-Native, Persistencia Políglota, Bases de Datos Multimodelo y Computación/Distribución de Datos., cloud native database.
PREGUNTAS DE INVESTIGACIÓN (RQs)
- RQ1: ¿Qué arquitecturas y patrones de diseño cloud-native se emplean en sistemas de salud digital para integrar bases de datos multimodelo con persistencia políglota?
- RQ2: ¿Cómo se define y estructura el modelo distribuido de datos en el contexto cloud-native aplicable a entornos de salud?
- RQ3: ¿Qué estrategias y mecanismos de escalabilidad se aplican en entornos de bases de datos distribuidas bajo el paradigma de motores políglotas?
- RQ4: ¿De qué manera la computación distribuida interactúa y soporta las arquitecturas políglotas de almacenamiento en sistemas de alto rendimiento?

INSTRUSTRUCCIONES Y ENTREGABLES
Genera un informe técnico estructurado en las siguientes secciones:
1. Matriz de Términos de Búsqueda y Sinónimos

Crea una tabla que desglose los términos clave en inglés (idioma estándar de la literatura) divididos por categorías conceptuales (Población/Dominio, Intervención/Tecnología, Arquitectura/Mecanismo):

- Dominio: Digital Health, eHealth, Healthcare, EHR, EMR.
- Persistencia/BD: Multi-model databases, Polyglot persistence, NoSQL, NewSQL, Distributed databases, cloud native database.
- Arquitectura/Nube: Cloud-native, Microservices, Serverless, Distributed computing, Scalability, Sharding, Replication.
2. Cadena Booleana Maestra (Generic Master Search String)
Diseña una cadena global booleana altamente selectiva agrupando términos clave con operadores AND, OR, agrupaciones parentéticas () .
2. Cadenas de Búsqueda Específicas por Pregunta de Investigación (RQ1 - RQ4)
Diseña cuatro cadenas de búsqueda booleanas universales (una para cada RQ) construidas mediante operadores lógica (AND, OR) y agrupaciones entre paréntesis ().

Criterios de diseño para las cadenas de búsqueda:
- Compatibilidad multiplataforma: Limita cada cadena a un máximo de 6 operadores booleanos para garantizar una ejecución directa e idéntica en IEEE Xplore, Scopus, Web of Science (WoS) y ACM Digital Library.
- Alineación conceptual: Enfoca individualmente cada expresión booleana en resolver la pregunta de investigación correspondiente, integrando los términos clave y sinónimos catalogados previamente.
Entregable global: Al final, presenta exactamente las 4 cadenas específicas (una por cada RQ) aplicables a las 4 bases de datos .