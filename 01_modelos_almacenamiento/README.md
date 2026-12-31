# Modelos de almacenamiento analítico

Esta unidad presenta distintas formas de organizar y consultar datos analíticos. Se estudian los conceptos de data warehouse, data lake, data lakehouse y data mesh, considerando el propósito, las ventajas, las limitaciones y los contextos de aplicación de cada uno.

El data warehouse se analiza como una arquitectura orientada a datos estructurados y consultas de negocio. El data lake se estudia como un repositorio flexible para conservar datos en distintos formatos, mientras que el data lakehouse busca combinar esa flexibilidad con mayores controles sobre el almacenamiento y el procesamiento. Finalmente, se introduce data mesh como un enfoque organizacional que distribuye la responsabilidad sobre los datos entre distintos dominios.

# Laboratorio : Configuración de Lakehouse de Apache Iceberg

Se configurará un ambiente de desarrollo de un Data Lakehouse de Apache Iceberg con Docker.

Al estructurar el Data Lakehouse en cinco componentes nos permite elegir las mejores herramientas para cubrir necesidades específicas y evitar la dependencia de un único proveedor:

- *Storage layer* : Almacena datos de forma rentable en un almacenamiento de objetos. 
  - Tecnología: [RustFS](https://rustfs.com/) (S3-compatible object store).
- *Ingestion layer* : Ingesta de datos a tablas de Iceberg, ya sea mediante streaming o por lotes.
  - Tecnología : [Pyiceberg](https://py.iceberg.apache.org/).
- *Catalog layer* : Realiza el seguimiento y gestiona todos los metadatos de Iceberg.
  - Tecnologías:
    - [Lakekeeper](https://docs.lakekeeper.io/) : Catálogo REST Open Source de Apache Iceberg escrito en Rust.
    - [Keycloak](https://www.keycloak.org/) : Administrador de identidad y acceso Open Source.
    - [OpenFGA](https://openfga.dev/) : motor de autorización de código abierto inspirado en Google Zanzibar para gestionar control de acceso granular mediante relaciones (ReBAC) y atributos (ABAC).
- *Query engine* : Motor de cómputo que modela y acelera el procesamiento de datos para su análisis.
  - Tecnologías:
    - [DuckDB](https://duckdb.org/)
    - [Pyiceberg](https://py.iceberg.apache.org/)
    - [Polars](https://polars.io/)
- *Consumption layer* : Inteligencia de negocios, modelación de IA y ML, aplicaciones en tiemp real, APIs, etc.
  - Tecnologías:
    - [Superset](https://superset.apache.org/): Plataforma Open-Source de exploración y visualización.

## Configuración de versiones
Todas las versiones están administradas de forma centralizada en el archivo `.env`.

Para actualizar las versiones, edita el archivo `.env` y reconstruye con la instrucción:
```bash
docker compose up -d --build
```

## Prerequisitos
- Docker Desktop instalado y ejecutándose
- Al menos 8GB de RAM dedicado a Docker
- Al menos 10GB de espacio libre en disco duro
