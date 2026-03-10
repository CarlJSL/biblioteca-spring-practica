# Challenge Alura Literatura

autor: Carlos Sipan

Aplicacion de consola en **Java + Spring Boot** que permite buscar libros desde la API publica [Gutendex](https://gutendex.com) y gestionar un catalogo local en **PostgreSQL** con autores y libros.

---

## Funcionalidades

1. Buscar libro por titulo (desde la API) y guardarlo en la BD
2. Listar libros registrados
3. Listar autores registrados
4. Listar autores vivos en un anio determinado
5. Listar libros por idioma (espanol, ingles, frances)
6. Estadisticas de descargas
7. Buscar autor por nombre

---

## Requisitos

- Java 17+
- PostgreSQL 14+

## Configuracion

Define las siguientes variables de entorno y configuralas en `application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://${DB_HOST}/${DB_NOMBRE}
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
```

---

## Tecnologias

- Spring Boot + Spring Data JPA
- PostgreSQL / Hibernate
- API externa: Gutendex (https://gutendex.com/books/)