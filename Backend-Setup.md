# Requirements
* Java 21
* Maven
* SupaBase project will host the live database (Postgres)

## Environment Variables and Configuration
This backend requires credentials to connect to Supabase Postgres and JWT settings.
Create an application.properties or application.yml config. 
spring.datasource.url=jdbc:postgresql://<supabase-host>:5432/postgres
spring.datasource.username=postgres
spring.datasource.password=<your-password>
spring.jpa.hibernate.ddl-auto=update 
jwt.secret=<long-random-secret>
jwt.expirationMs=86400000

Note: Supabase gives you the Postgres connection host, username, and password in the project settings.

## Run Commands
Using Maven:
* mvn clean install
* mvn spring-boot:run

Backend runs on:
* http://localhost:8080

