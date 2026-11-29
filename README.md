# Backend Pokémon

Proyecto desarrollado con Java 21, Spring Boot, Maven y MySQL 8.

## Configuración

Configurar las siguientes variables de entorno:

- DB_PASSWORD
- JWT_SECRET
- ADMIN_PASSWORD

## Ejecución

mvn spring-boot:run

## API

http://localhost:8080

## Swagger

http://localhost:8080/swagger-ui.html

## Seguridad

Autenticación mediante JWT.
Usuario administrador: admin.
Las operaciones administrativas requieren Bearer Token.