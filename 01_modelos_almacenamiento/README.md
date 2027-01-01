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

## Quick Start
1. **Inicia todos los servicios**:
   ```bash
   docker compose up -d
   ```
2. **Espera a que los servicios estén listos**:
    ```bash
   docker compose logs -f
   ```
3. **Accede a los servicios**:
- **Jupyter Notebook**: http://localhost:8888 (no password) - **Start here!**
- **RustFS Console**: http://localhost:9001 (admin/password) - View your data
- **Lakekeeper GUI**: http://localhost:8181


## Detalles de los servicios

### RustFS (S3-Compatible Storage)

Rustfs proporciona almacenamiento de objetos compatible con S3 para las tablas de Iceberg.

**Configuración**:
- Puerto de API: 9000
- Puerto de Consola: 9001
- Username: admin
- Password: password
- Bucket: warehouse
- Data directory: `./data/rustfs`


**Accesso a la consola**:
- URL: http://localhost:9001
- Login con admin/password
- Navega en el bucket `warehouse` para ver los archivos de las tablas de Iceberg.

### Lakekeeper : Catálogo REST de Iceberg
Lakekeeper proporciona la API REST del catálogo para la administración de los metadatos de las tablas de Iceberg. Está configurado con persistencia en memoria (Postgresql) para las entradas del catálogo y con RustFS para los metadatos de las tablas.

**Configuración**:
- Puerto API REST del Catálogo: 8181
- Puerto Lakekeeper UI: 8181
- Data directory: `./data/polaris`
- Storage: RustFS S3 (s3://warehouse/)
- OAuth2 credentials definidas en el archivo [`keycloak/realm.json`](keycloak/realm.json)

**Initialization**:
Para el bootstrapping (proceso de arranque) del servicio, usa el notebook de Jupyter `01-Bootstrap.ipynb`. El bootstrapping establece el usuario admin inicial.

### Keycloack : Administrador de identidad y acceso
Keycloak es el provedor de identidad externo. Lakekeeper delega a Keycloak la autenticación de clientes, acceso de usuarios a la GUI así como de los motores de consulta (Spark, Trino, Dremio, etc).

**Configuración**:
- Puerto: 30080
- Username: admin
- Password: admin

**Initialization**:
Keycloak carga los usuarios y clientes así como las credenciales OAuth2 con el archivo de configuración [`keycloak/realm.json`](keycloak/realm.json). El Keycloak Realm "iceberg" está preconfigurado en este archivo.

Start by following the instructions in the 01-Bootstrap.ipynb Notebook in Jupyter. After that, you can login to the UI as:

- Username: `peter`
- Password: `iceberg`

A second user is also available which initially has no permissions:

- Username: `anna`
- Password: `iceberg`



#### OpenFGA
 Lakekeeper delega la autorización fina de datos a OpenFGA.

#### Catalog configuration for Lakekeeper
- Polaris Type = rest
- Polaris uri = http://polaris:8181/api/catalog
- Polaris warehouse = quickstart_catalog
- Polaris credential = ${POLARIS_CLIENT_ID}:${POLARIS_CLIENT_SECRET}
- Polaris scope=PRINCIPAL_ROLE:ALL
- Polaris oauth2-server-uri=http://polaris:8181/api/catalog/v1/oauth/tokens
- Polaris header.X-Iceberg-Access-Delegation=vended-credentials
- Polaris io-impl=org.apache.iceberg.aws.s3.S3FileIO
- defaultCatalog=polaris

### Jupyter Notebook with PySpark

The Jupyter environment comes pre-configured with:
- PyIceberg library
- DuckDB, Pandas, Polars, Matplotlib, Seaborn

**Access**:
- URL: http://localhost:8888
- Notebooks directory: `./notebooks`
- Data directory: `./data/jupyter`

**Catalog Configuration**:
- The demo notebook uses the **Polaris REST catalog** with **RustFS S3 storage**
- Metadata managed by Polaris (centralized, REST API)
- Table data stored in RustFS (s3://warehouse/)
- **This is a production-like pattern** - same architecture as using Polaris with real S3/Azure/GCS
- OAuth2 authentication configured automatically

**Sample notebook**: `E1.1 - OpenLakehouse.ipynb` is provided with examples of:
- Creating Iceberg tables
- Querying data
- ACID transactions
- Time travel
- Schema evolution
- Partitioning

## Data Persistence

All data is stored locally in the `./data` directory:
- `./data/rustfs`: RustFS object storage (Iceberg table data)
- `./data/jupyter`: Jupyter user data

This ensures that your data persists even when containers are stopped.

## Instrucciones comunes

**Inicia todos los servicios**:
```bash
docker compose up -d
```

**Para todos los servicios**:
```bash
docker compose down
```

**Revisa logs**:
```bash
# Todos los servicios
docker compose logs -f

# Servicios específicos
docker compose logs -f jupyter
docker compose logs -f polaris
docker compose logs -f rustfs
```

**Reinicia un servicio**:
```bash
docker compose restart jupyter
```

**Reconstruye y reinicia (después de cambios de configuración)**:
```bash
docker compose up -d --build
```

## Troubleshooting

### Los servicios no inician

Verifica si los puertos no se encuentran disponibles:
```bash
# macOS/Linux
lsof -i :8888  # Jupyter
lsof -i :9000  # RustFS API
lsof -i :9001  # RustFS Console
lsof -i :8181  # Polaris
```

### Check service health

```bash
# Verifica si los contenedores están en ejecución
docker compose ps

# Verifica logs de servicios específicos
docker compose logs jupyter
```

### Connection refused errors

- Make sure all services are fully started (check logs)
- Services may take 1-2 minutes to initialize
- Verify network connectivity: `docker network ls`

## Architecture

```
┌───────────────────────────┐                  
│    Spark Connect + Jupyter│                  
│                           │                  
│ - Connect server (:15002) │                  
│ - Jupyter Lab (:8888)     │                  
│                           │                  
└─────────────┬─────────────┘                 
              │                                              │
              │\                                            /│
              │ \                                          / │
              │  \          ┌─────────────────┐          /  │
              │   \         │     Polaris     │         /   │
              │    \        │   REST Catalog  │        /    │
              │     └──────▶│   (port 8181)   │◀──────┘     │
              │             └────────┬────────┘             │
              │                      │                      │
              └──────────────────────┼──────────────────────┘
                                     │
                                     ▼
              ┌───────────────────────────────────────┐
              │         RustFS (S3-compatible)        │
              │         (ports 9000/9001)             │
              │      - Bucket: warehouse              │
              │      - Parquet data files             │
              │      - Metadata files                 │
              └───────────────────────────────────────┘

All table data stored in: RustFS s3://warehouse/
All metadata managed by: Polaris REST catalog
A single Spark Connect server runs in the Jupyter container; notebooks connect as thin clients
```


## Additional Resources

- [Apache Iceberg Documentation](https://iceberg.apache.org/)
- [Polaris Catalog Documentation](https://github.com/apache/polaris)

## Notes

- All services are configured to communicate via Docker's internal network (`iceberg-net`)
- The Jupyter notebook is configured without password for ease of use (not recommended for production)
- Polaris uses a default root password `admin123` (change for production use) 
- Polaris is also set up with "in-memory" persistence, in production this should be a permanent store

## Support

If you encounter issues:
1. Check the troubleshooting section above
2. Review service logs: `docker compose logs [service-name]`
3. Ensure your Docker has sufficient resources allocated
4. Try rebuilding: `docker compose up -d --build`

## License
Licensed under the [Apache 2.0 license](http://www.apache.org/licenses/LICENSE-2.0).
