# Ingeniería de Datos

El curso presenta los principales procesos y componentes de una plataforma de datos: las fuentes que generan la información, su captura, almacenamiento, integración, transformación y publicación para fines analíticos. A lo largo del curso, se analizan distintas arquitecturas, entre ellas *data warehouse*, *data lake*, *data lakehouse* y *data mesh*, considerando las características, ventajas, limitaciones y condiciones de uso de cada una.

El trabajo se desarrolla mediante laboratorios y un proyecto integrador. Los estudiantes construyen y automatizan pipelines de datos, aplican controles de calidad, trabajan con herramientas de procesamiento y orquestación, y analizan aspectos de rendimiento y
escalabilidad. También se revisan temas de seguridad, privacidad, metadatos, linaje y gobierno de datos, así como la publicación de información para inteligencia de negocios, analítica y ciencia de datos.

Al finalizar el curso, el estudiante podrá construir y automatizar un flujo de preparación de datos para un problema de ciencia de datos, desde la extracción de las fuentes hasta la generación de conjuntos de datos documentados y sujetos a controles de calidad. Podrá justificar sus decisiones de almacenamiento y transformación, reconocer las limitaciones de su solución y colaborar con especialistas para atender necesidades de mayor escala.


## Contenido
* [Modelos de almacenamiento analítico]().
    - *Data warehouse*: esquemas estrella y copo de nieve, tablas de hechos y dimensiones
    - Dimensiones lentamente cambiantes y modelado dimensional
    - *Data lake*: características, zonas y casos de uso
    - *Data lakehouse*: integración de flexibilidad, control y capacidades transaccionales
    - Catálogos, metadatos y descubrimiento de datos.
    - *Data mesh* y criterios para seleccionar una arquitectura
* [Sistemas fuente y arquitectura de datos]().
    - Sistemas transaccionales y analíticos: OLTP, OLAP y separación entre operación y análisis
    - Tipos de fuentes: bases de datos, APIs, archivos, eventos, registros y sensores
    - Datos estructurados, semiestructurados y no estructurados
    - Características de los datos y de las fuentes: volumen, velocidad, variedad, latencia y calidad
    - Arquitecturas de datos de extremo a extremo
    - Casos de uso, productos de datos y formatos abiertos
* [Ingesta, integración y almacenamiento]()
    - Ingesta por lotes, incremental y basada en eventos
    - Extracción, replicación y captura de cambios en bases de datos, archivos y APIs
    - Colas, mensajes y procesamiento orientado a eventos
    - Almacenamiento de objetos, sistemas de archivos distribuidos y arquitecturas híbridas o en la nube.
    - Formatos de datos, particionamiento y compresión.
    - Organización del almacenamiento por zonas: raw, staging, curated y serving
* [Procesamiento, transformación y calidad]()
    - ETL, ELT y procesamiento por lotes y en tiempo real
    - Limpieza, normalización, estandarización y manejo de datos faltantes o inválidos
    - Integración, deduplicación y resolución de entidades
    - Transformaciones con SQL y procesamiento distribuido
    - Esquemas, evolución de esquemas y contratos de datos
    - Calidad, idempotencia, incrementalidad y reprocesamiento
* [Automatización, orquestación y escalabilidad]()
    - Orquestación, tareas, dependencias y grafos acíclicos dirigidos
    - Diseño de flujos de trabajo reproducibles
    - Programación, parametrización, reintentos y manejo de fallas
    - Automatización con Apache Airflow u otra herramienta equivalente
    - Monitoreo, registros, alertas y acuerdos de nivel de servicio
    - Paralelización, particionamiento, optimización y escalabilidad
* [Gobierno, seguridad y consumo analítico]()
    - Capas de consumo: serving layer, data marts y APIs de datos
    - Inteligencia de negocios, modelos semánticos, métricas e indicadores
    - Publicación de datos para analítica, ciencia de datos y aprendizaje automático
    - Catálogos, documentación, metadatos y linaje
    - Control de acceso, cifrado, anonimización y protección de datos sensibles
    - Privacidad, cumplimiento normativo, retención, auditoría y respuesta ante incidentes


### Modelos de almacenamiento analítico
Esta unidad presenta distintas formas de organizar y consultar datos analíticos. Se estudian los conceptos de data warehouse, data lake, data lakehouse y data mesh, considerando el propósito, las ventajas, las limitaciones y los contextos de aplicación de cada uno.

El data warehouse se analiza como una arquitectura orientada a datos estructurados y consultas de negocio. El data lake se estudia como un repositorio flexible para conservar datos en distintos formatos, mientras que el data lakehouse busca combinar esa flexibilidad con mayores controles sobre el almacenamiento y el procesamiento. Finalmente, se introduce data mesh como un enfoque organizacional que distribuye la responsabilidad sobre los datos entre distintos dominios.

### Sistemas fuente y arquitectura de datos
Esta unidad presenta los sistemas que generan datos y su relación con la ingeniería de datos dentro de una organización. Se revisan bases de datos transaccionales, sistemas empresariales como ERP y CRM, aplicaciones web, APIs, archivos, sensores y registros de eventos.

El estudiante analiza cómo la frecuencia, el volumen, la estructura, la latencia y la confiabilidad de una fuente influyen en la estrategia de integración. También se estudian los componentes de una plataforma de datos, desde los sistemas operacionales hasta las aplicaciones de inteligencia de negocios.

### Ingesta, integración y almacenamiento
Esta unidad aborda la captura y persistencia de datos provenientes de diversas fuentes. Se comparan las cargas completas e incrementales, la replicación, la captura de cambios (CDC) y el procesamiento basado en eventos.

Los estudiantes implementan *pipelines* de ingesta hacia almacenamiento local o en la nube. En este proceso, trabajan con formatos columnares, particionamiento, compresión y organización por zonas. También analizan cómo seleccionar una estrategia de almacenamiento considerando el costo, el rendimiento, la disponibilidad, la gobernanza y la escalabilidad.


### Procesamiento, transformación y calidad
Esta unidad se enfoca en la transformación de datos crudos en datos preparados para el análisis. Se revisan los procesos ETL y ELT, las transformaciones con SQL y el uso de herramientas de procesamiento distribuido. También se comparan el procesamiento por lotes y el procesamiento en tiempo real.

El estudiante implementa transformaciones reproducibles, controla los esquemas y valida reglas de calidad. Además, aplica principios de diseño modular, idempotencia y manejo de errores para que los *pipelines* puedan ejecutarse nuevamente sin duplicar ni alterar indebidamente la información.

### Automatización, orquestación y escalabilidad
Esta unidad aborda la automatización y operación de *pipelines* de datos. Se estudian las tareas, las dependencias, la programación de ejecuciones, los reintentos, la parametrización, el registro de ejecuciones y el monitoreo.

Se trabajará con Apache Airflow u otra herramienta equivalente. Además, se revisan estrategias de optimización y escalabilidad, como el procesamiento paralelo, el particionamiento, la distribución de cargas y el uso eficiente de recursos en la nube.

### Gobierno, seguridad y consumo analítico
La unidad final aborda la publicación y el uso de los datos por parte de distintas áreas y aplicaciones. Se estudia cómo preparar información para inteligencia de negocios, analítica descriptiva, ciencia de datos y aprendizaje automático.

También se revisan los modelos de acceso, la privacidad, la seguridad, la catalogación, el linaje y la auditoría. Se enfatiza que el trabajo de un *pipeline* no concluye con el almacenamiento de los datos: la información también debe ser localizable, interpretable, confiable y accesible para los usuarios autorizados.
