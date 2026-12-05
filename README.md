# OrgEmpresa

Aplicación web para gestionar empleados, departamentos y usuarios, con backend en Node.js y Express y frontend en HTML y JavaScript.

## Tecnologías utilizadas

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Mocha](https://img.shields.io/badge/Mocha-8D6748?style=for-the-badge&logo=mocha&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

## Funcionalidades

- CRUD de empleados, departamentos y usuarios.
- Asignación de empleados a departamentos.
- Inicio de sesión con generación de JWT y contraseñas hasheadas con bcrypt.
- Frontend conectado al backend mediante Fetch API.
- Métricas de peticiones HTTP, duración y solicitudes en curso.
- Entorno Docker con base de datos, backend, frontend, Prometheus y Grafana.

## Organización y calidad

Backend separado en rutas, controladores, servicios, configuración y utilidades. Acceso a MariaDB mediante Knex y consultas SQL.

- Tests unitarios con **Jest** y mocks.
- Tests de integración con **Mocha y Chai**.
- **GitHub Actions** para ejecutar pruebas y construir las imágenes Docker.
- Workflow de análisis con **SonarCloud**.

## Ejecución con Docker

1. Clona el repositorio:

   ```bash
   git clone https://github.com/NereaTM/OrgEmpresa-Node.git
   cd OrgEmpresa-Node
   ```

2. Crea `docker/.env.docker`:

   ```dotenv
   MARIADB_ROOT_PASSWORD=clave_root_local
   MARIADB_DATABASE=orgempresa
   MARIADB_USER=orgempresa_user
   MARIADB_PASSWORD=orgempresa_pass
   ```

3. En `backend/config.local.yaml`, configura la conexión a la base de datos con los mismos valores de `config.prod.yaml`: host `db`, puerto `3306`, usuario `orgempresa_user` y contraseña `orgempresa_pass`.

   El cargador actual prioriza el archivo local si existe.

4. Inicia los servicios:

   ```bash
   docker compose -p orgempresa -f docker/docker-compose.yaml up -d --build
   ```

| Servicio | Dirección |
| --- | --- |
| Aplicación web | http://localhost:8080 |
| Backend | http://localhost:3000 |
| Métricas | http://localhost:3000/metrics |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3001 |

La base de datos se inicializa con `db/script.sql`.

Para detener el entorno:

```bash
docker compose -p orgempresa -f docker/docker-compose.yaml down
```

## Pruebas

Con Node.js y las dependencias instaladas mediante `npm ci`:

```bash
npm run unit-test
npm run integration-test
npm test
```

Los tests de integración requieren una base de datos configurada y eliminan registros de empleados, usuarios y departamentos. Deben ejecutarse sobre una base de datos de pruebas.
