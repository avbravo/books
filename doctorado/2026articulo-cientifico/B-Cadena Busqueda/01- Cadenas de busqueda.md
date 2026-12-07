## 1. Matriz de Términos de Búsqueda y Sinónimos

Bajo el enfoque **PICOC** (Kitchenham y Charters) y las directrices de mapeo de Petersen, los términos clave en inglés se estructuran en tres categorías conceptuales alineadas con la ventana temporal **2015–2025** y el alcance técnico del estudio:

| Categoría Conceptual | Término Base (Español) | Término Clave (Inglés) | Sinónimos y Términos Relacionados |
| --- | --- | --- | --- |
| **Población / Dominio** *(Contexto de aplicación)* | Salud digital / Salud electrónica | Digital Health | `"digital health"`, `"eHealth"`, `"e-health"`, `"healthcare"`, `"healthcare systems"`, `"EHR"` (Electronic Health Records), `"EMR"` (Electronic Medical Records), `"medical data"` |
| **Intervención / Tecnología** *(Persistencia y BD)* | Bases de datos multimodelo y persistencia políglota | Multi-model databases & Polyglot persistence | `"multi-model database"`, `"polyglot persistence"`, `"NoSQL"`, `"NewSQL"`, `"distributed database"`, `"cloud-native database"`, `"distributed storage"`, `"distributed data model"` |
| **Arquitectura / Mecanismo** *(Nube, escalabilidad y cómputo)* | Arquitecturas cloud-native y computación distribuida | Cloud-native & Distributed computing | `"cloud-native"`, `"microservices"`, `"serverless"`, `"distributed computing"`, `"scalability"`, `"sharding"`, `"replication"`, `"high performance"`, `"data partitioning"` |

> **Nota metodológica:** Aunque el proyecto de tesis culmina en un modelo de almacenamiento basado en *Deep Learning*, esta fase de SLR/SMS delimita el estado del arte en la capa fundacional (arquitecturas *cloud-native*, persistencia políglota, bases de datos multimodelo y computación distribuida en salud digital) para establecer la línea base arquitectónica sobre la cual se diseñará el modelo inteligente.

---

## 2. Cadena Booleana Maestra (Generic Master Search String)

Esta cadena global articula los tres bloques conceptuales mediante operadores `AND` entre dimensiones y `OR` entre sinónimos, orientada a maximizar la cobertura inicial en búsquedas exploratorias sobre título, resumen y palabras clave:

```text
("digital health" OR "eHealth" OR "healthcare" OR "EHR" OR "EMR")
AND
("multi-model database" OR "polyglot persistence" OR "cloud-native database" OR "distributed database" OR "NoSQL" OR "NewSQL")
AND
("cloud-native" OR "microservices" OR "serverless" OR "distributed computing" OR "scalability" OR "sharding" OR "replication")

```

---

## 3. Cadenas de Búsqueda Específicas por Pregunta de Investigación (RQ1 – RQ4)

Cada expresión cumple estrictamente con un **máximo de 6 operadores booleanos (`AND` / `OR`)**, emplea únicamente sintaxis estándar (comillas dobles y paréntesis) y evita operadores propietarios o comodines complejos para garantizar una **ejecución directa e idéntica** en **IEEE Xplore**, **Scopus**, **Web of Science (WoS)** y **ACM Digital Library**.

### RQ1: Arquitecturas y patrones de diseño cloud-native en salud digital

*Pregunta:* ¿Qué arquitecturas y patrones de diseño cloud-native se emplean en sistemas de salud digital para integrar bases de datos multimodelo con persistencia políglota?

```text
("cloud-native" OR "microservices") AND ("multi-model database" OR "polyglot persistence") AND ("digital health" OR "healthcare" OR "eHealth")

```

* **Conteo de operadores:** 6 operadores (2 `AND`, 4 `OR`).
* **Alineación conceptual:** Cruza los dos estilos arquitectónicos predominantes en la nube con el paradigma de persistencia heterogénea dentro del dominio clínico/sanitario.

### RQ2: Estructura del modelo distribuido de datos cloud-native en salud

*Pregunta:* ¿Cómo se define y estructura el modelo distribuido de datos en el contexto cloud-native aplicable a entornos de salud?

```text
("distributed data model" OR "distributed database" OR "cloud-native database") AND "cloud-native" AND ("healthcare" OR "eHealth" OR "EHR")

```

* **Conteo de operadores:** 6 operadores (2 `AND`, 4 `OR`).
* **Alineación conceptual:** Enfoca la recuperación en la definición estructural de modelos y bases de datos distribuidas nativas de la nube aplicadas a registros clínicos (`EHR`) y ecosistemas sanitarios.

### RQ3: Estrategias y mecanismos de escalabilidad en motores políglotas distribuidos

*Pregunta:* ¿Qué estrategias y mecanismos de escalabilidad se aplican en entornos de bases de datos distribuidas bajo el paradigma de motores políglotas?

```text
("scalability" OR "sharding" OR "replication") AND ("polyglot persistence" OR "multi-model database") AND ("distributed database" OR "NoSQL")

```

* **Conteo de operadores:** 6 operadores (2 `AND`, 4 `OR`).
* **Alineación conceptual:** Mantiene un alcance agnóstico al dominio (tal como plantea la RQ3) para capturar mecanismos técnicos concretos de escalado horizontal, particionamiento y replicación en motores políglotas y distribuidos.

### RQ4: Computación distribuida y soporte a arquitecturas políglotas de alto rendimiento

*Pregunta:* ¿De qué manera la computación distribuida interactúa y soporta las arquitecturas políglotas de almacenamiento en sistemas de alto rendimiento?

```text
("distributed computing" OR "cloud-native") AND ("polyglot persistence" OR "multi-model database" OR "distributed storage") AND ("high performance" OR "scalability")

```

* **Conteo de operadores:** 6 operadores (2 `AND`, 4 `OR`).
* **Alineación conceptual:** Vincula los paradigmas de procesamiento distribuido con el almacenamiento políglota/multimodelo bajo requisitos de alto rendimiento y escalabilidad.

---

## 4. Entregable Global: `CADENA_BUSQUEDA-RQ1-RQ2-RQ3-RQ4`

Conjunto consolidado de las 4 cadenas universales listas para su ejecución idéntica en **IEEE Xplore**, **Scopus**, **Web of Science (WoS)** y **ACM Digital Library** (aplicando el filtro temporal **2015–2025** en la interfaz de cada motor):

| ID | Pregunta de Investigación (Enfoque) | Cadena Booleana Universal (Máx. 6 operadores) | Operadores |
| --- | --- | --- | --- |
| **RQ1** | Arquitecturas y patrones cloud-native con BD multimodelo/políglota en salud digital | `("cloud-native" OR "microservices") AND ("multi-model database" OR "polyglot persistence") AND ("digital health" OR "healthcare" OR "eHealth")` | 6 |
| **RQ2** | Definición y estructura del modelo distribuido de datos cloud-native en salud | `("distributed data model" OR "distributed database" OR "cloud-native database") AND "cloud-native" AND ("healthcare" OR "eHealth" OR "EHR")` | 6 |
| **RQ3** | Estrategias y mecanismos de escalabilidad en BD distribuidas políglotas | `("scalability" OR "sharding" OR "replication") AND ("polyglot persistence" OR "multi-model database") AND ("distributed database" OR "NoSQL")` | 6 |
| **RQ4** | Interacción de la computación distribuida con almacenamiento políglota de alto rendimiento | `("distributed computing" OR "cloud-native") AND ("polyglot persistence" OR "multi-model database" OR "distributed storage") AND ("high performance" OR "scalability")` | 6 |

**Parámetros de ejecución recomendados en las 4 bases de datos:**

* **Rango temporal:** `2015 – 2025`.
* **Campo de búsqueda:** Título, Resumen y Palabras Clave (*All Metadata* en IEEE Xplore, *TITLE-ABS-KEY* en Scopus, *Topic/TS* en Web of Science, *Abstract/Anywhere* en ACM Digital Library).
* **Idioma:** Inglés.
* **Tipo de documento:** Artículos de revista (*Journal Articles*) y actas de conferencias revisadas por pares (*Conference Proceedings*).