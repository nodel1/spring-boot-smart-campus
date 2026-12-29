# Smart Campus API con Spring Boot

Autor: Noel Del Río González

## Qué es

API REST que gestiona los sensores, las aulas, las medidas y las incidencias de un campus, hecha con Spring Boot. La
demostración enseña una petición seguida con el depurador, la validación con un 400, Swagger y dos réplicas en Docker
detrás de nginx, que reparte las peticiones y sigue respondiendo si una se cae.

## Contenido

| Carpeta | Descripción |
| --- | --- |
| `smart-campus-api/` | API REST (Java 21 y Spring Boot 3.5), con sus pruebas |
| `sql/` | Tablas y datos de ejemplo de MySQL |
| `demo/` | MySQL, dos réplicas de la API y nginx con Docker Compose, y la colección de Postman |

## Cómo arrancar la demo

Hace falta Java 21 y Docker Desktop.

```bash
cd demo
docker compose up -d --build --wait
```

La API queda en http://localhost:8090/api/sensors y Swagger en http://localhost:8090/swagger-ui.html. Para pararla:
`docker compose down -v`.

## Licencia

MIT
