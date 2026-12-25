# Sistema de Tareas

Aplicacion de escritorio para crear, consultar, modificar y eliminar tareas. Combina JavaFX para la interfaz grafica con Spring Boot y Spring Data JPA para la integracion con PostgreSQL.

## Funcionalidades

- Registrar tareas con nombre, responsable y estatus.
- Listar todas las tareas en una tabla.
- Seleccionar una tarea para cargar sus datos en el formulario.
- Modificar tareas existentes.
- Eliminar tareas.
- Limpiar el formulario.

## Tecnologias

- Java 27
- Spring Boot 4.2.1
- Spring Data JPA / Hibernate
- JavaFX 20
- PostgreSQL
- Maven
- Lombok

## Requisitos

- JDK 27
- PostgreSQL
- Una conexion de red disponible a la base de datos

## Configuracion

La aplicacion utiliza `src/main/resources/application.properties`, pero este archivo esta excluido de Git para evitar almacenar credenciales.

1. Crea el archivo de configuracion a partir del ejemplo:

   ```bash
   cp src/main/resources/application.properties.example src/main/resources/application.properties
   ```

2. Edita `application.properties` con los datos de tu base de datos:

   ```properties
   spring.datasource.url=jdbc:postgresql://host:port/postgres?currentSchema=tareas_db&prepareThreshold=0
   spring.datasource.username=usuario
   spring.datasource.password=contraseña
   spring.datasource.driver-class-name=org.postgresql.Driver

   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.default_schema=tareas_db
   spring.main.web-application-type=none
   ```

3. Crea el esquema antes de iniciar la aplicacion:

   ```sql
   CREATE SCHEMA IF NOT EXISTS tareas_db;
   ```

   Tambien puedes ejecutar `src/main/resources/db.sql`.

## Ejecucion

### Linux o macOS

```bash
./mvnw spring-boot:run
```

### Windows

```bat
mvnw.cmd spring-boot:run
```

La ruta alternativa para compilar y generar el archivo ejecutable es:

```bash
./mvnw clean package
```

## Pruebas

Ejecuta la prueba incluida con Maven:

```bash
./mvnw test
```

En Windows utiliza `mvnw.cmd test`.

## Estructura del proyecto

```text
src/main/java/gm/tareas
├── TareasApplication.java       Punto de entrada Spring Boot
├── controlador/                 Controlador JavaFX
├── modelo/                      Entidad Tarea
├── presentacion/                Inicializacion de la ventana JavaFX
├── repositorio/                 Acceso a datos JPA
└── servicio/                    Logica de acceso a tareas

src/main/resources
├── application.properties       Configuracion local, no versionada
├── application.properties.example
├── db.sql                       Creacion del esquema
└── templates/index.fxml         Interfaz grafica
```
