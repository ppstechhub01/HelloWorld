# Hello World Spring Boot API

A Java 25 and Spring Boot 4.2 application with a simple REST endpoint, Swagger UI, automated tests, and a container build. Install Maven 3.9+ to build locally.

## Run locally

```bash
./mvnw spring-boot:run
```

The API responds with `Hello World!`:

```bash
curl http://localhost:8080/hello
```

Swagger UI is available at <http://localhost:8080/swagger-ui.html>; the OpenAPI document is at <http://localhost:8080/v3/api-docs>.

## Build and test

```bash
./mvnw --batch-mode verify
```

## Build and run the container

```bash
docker build -t hello-world .
docker run --rm -p 8080:8080 hello-world
```

GitHub Actions runs the build and tests on pull requests and pushes to `main`. The application can be deployed as a container using the Docker commands above.
