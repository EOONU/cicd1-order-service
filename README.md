# Order service - Lab 7 Docker

## Build and run

Use Java 21 and run these commands from the Order project root in the
IntelliJ PowerShell terminal. Start Docker Desktop first.

```powershell
.\mvnw.cmd '-Dspring.profiles.active=dev' clean package
docker build -t cicd1-order-service:lab7 .
docker run -d --name order-lab7 -p 8082:8082 -e SPRING_PROFILES_ACTIVE=dev cicd1-order-service:lab7
docker ps
docker logs order-lab7
```

The existing `dev` profile supplies the Catalog URL needed to start Order.
Open [Order Swagger](http://localhost:8082/swagger-ui/index.html) and execute
`GET /orders` to check the service without calling Catalog.

To check a restart:

```powershell
docker stop order-lab7
docker start order-lab7
docker logs order-lab7
```

## Review answers

### Why must Maven package run before docker build?

Maven creates the executable JAR in `target/`. The Dockerfile copies that
already-built JAR into the image; it does not compile Java or run Maven.

### What is the difference between an image and a running container?

An image is the packaged application and Java runtime. A container is an
instance created from that image. Containers can be started and stopped,
and several containers can use the same image.

### What does 8082:8082 mean? Is EXPOSE enough?

The first port is the Windows host port and the second is the port inside
the container. `EXPOSE 8082` documents the port. The `-p 8082:8082` option
publishes it so the service can be reached from Windows.

### Why might a Feign request to localhost:8081 fail?

Inside the Order container, `localhost` refers to that container, rather than
the Catalog container. Order needs a reachable Catalog address to make that
call. This lab checks Order startup and `GET /orders`; communication between
the two containers is a separate check for the shared-network setup.

### Why did the Catalog product survive down and up?

Catalog's Compose file uses a file-based H2 database at
`/app/data/catalogdb` and mounts `catalog_data` at `/app/data`.
Ordinary `docker compose down` keeps the named volume, so the replacement
container reuses the database. `ddl-auto=update` keeps the existing tables.
An in-memory H2 database would lose its data when the application stops.
Using `docker compose down -v` would delete the Compose-managed volume.

## Docker image evidence

Both images were built locally and are shown in the IntelliJ terminal:

![Catalog and Order Docker images](images/docker-images.png)

The product retrieved after `docker compose down` followed by
`docker compose up -d` was:

- ID: **1**
- Name: **Lab 7 Persistence Product**
- Price: **19.99**
- Result: `GET /products/1` returned **HTTP 200** with the same product.
- The container IDs before and after the test were different.

![Catalog container replacement and persistence result](images/catalog-persistence.png)

The same product was also retrieved through Swagger after the replacement:

![Catalog Swagger GET after container replacement](images/catalog-swagger.png)

## Verification - 4 December 2026

| Check | Result |
| --- | --- |
| Catalog Maven clean package | Passed; 1 test, 0 failures, 0 errors |
| Order Maven clean package with the dev profile | Passed; 1 test, 0 failures, 0 errors |
| Catalog and Order Docker image builds | Passed; both tagged `lab7` |
| Catalog Swagger and GET /products | HTTP 200 |
| Catalog stop/start | Swagger returned HTTP 200 after restart |
| Catalog Compose configuration | Valid |
| Catalog data after container replacement | Product 1 retained; HTTP 200 |
| Order Swagger and GET /orders | HTTP 200 |
| Order stop/start | Swagger returned HTTP 200 after restart |

![Order Swagger GET orders](images/order-swagger.png)
