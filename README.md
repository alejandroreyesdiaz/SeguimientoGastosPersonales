# Sistema de Registro y Seguimiento de Ingresos y Gastos Personales

## 1. Descripción del proyecto

El Sistema de Registro y Seguimiento de Ingresos y Gastos Personales es una API REST desarrollada para facilitar la administración de las finanzas personales. Permite registrar usuarios, gestionar ingresos y gastos, consultar movimientos financieros y obtener balances.

La información se almacena en una base de datos MySQL, alojada en Azure, permitiendo centralizar los registros y acceder a los servicios mediante una API publicada.

## 2. Tecnologías utilizadas

- **Lenguaje de programación:** C#
- **Framework:** .NET 10
- **Arquitectura:** Arquitectura por capas
- **Base de datos:** MySQL 8.4
- **ORM:** Entity Framework Core
- **Acceso a datos:** Dapper
- **Autenticación:** JWT (JSON Web Token)
- **Protección de contraseñas:** Hashing mediante PBKDF2
- **Alojamiento de base de datos:** Azure Database for MySQL
- **Alojamiento de API:** Azure App Service
- **Pruebas de endpoints:** Postman
- **Control de versiones:** Git y GitHub

## 3. Arquitectura del proyecto

El proyecto utiliza una arquitectura por capas para organizar las responsabilidades y facilitar el mantenimiento del código.

La solución está dividida en los siguientes proyectos:

- **SeguimientoGastosPersonales.Api:** contiene los controladores y los puntos de acceso de la API.
- **SeguimientoGastosPersonales.Core:** contiene las entidades y elementos centrales del sistema.
- **SeguimientoGastosPersonales.Services:** contiene la lógica de negocio y los servicios de aplicación.
- **SeguimientoGastosPersonales.Infraestructure:** contiene el acceso a datos, configuraciones, migraciones y conexión con la base de datos.

## 4. Funcionalidades principales

- Registro de usuarios.
- Registro de credenciales de autenticación.
- Inicio de sesión y generación de tokens JWT.
- Gestión de categorías de ingresos y gastos.
- Registro de ingresos.
- Registro de gastos.
- Consulta de movimientos financieros.
- Modificación de movimientos.
- Consulta del balance financiero.
- Generación de reportes de movimientos por categoría.

## 5. Base de datos

El sistema utiliza MySQL 8.4 y cuenta con las siguientes tablas principales:

- **usuarios:** almacena la información de los usuarios registrados.
- **categorias:** almacena las categorías utilizadas para clasificar ingresos y gastos.
- **movimientos:** registra los movimientos financieros asociados a usuarios y categorías.
- **Seguridad:** almacena la información utilizada en el proceso de autenticación.

La estructura de la base de datos se administra mediante migraciones de Entity Framework Core.

## 6. Requisitos para ejecutar el proyecto

Para trabajar con el proyecto se requiere:

- .NET SDK 10.
- Visual Studio 2026 o un entorno compatible con .NET 10.
- MySQL 8.4 o acceso a la base de datos configurada en Azure.
- Git.
- Postman (para probar los endpoints).

## 7. Configuración y ejecución

### 7.1. Clonar el repositorio

```bash
git clone https://github.com/alejandroreyesdiaz/SeguimientoGastosPersonales.git
```

### 7.2. Abrir el proyecto

Ingresar a la carpeta del repositorio y abrir la solución en Visual Studio.

### 7.3. Configurar la conexión a la base de datos

Configurar la cadena de conexión a MySQL en la configuración de la API, utilizando los datos correspondientes al entorno de ejecución.

No se deben publicar contraseñas, claves privadas ni otros datos sensibles en el repositorio.

### 7.4. Restaurar dependencias

Desde la carpeta de la solución, ejecutar:

```bash
dotnet restore
```

### 7.5. Compilar el proyecto

```bash
dotnet build
```

### 7.6. Ejecutar la API

Seleccionar `SeguimientoGastosPersonales.Api` como proyecto de inicio y ejecutar la aplicación desde Visual Studio.

También puede utilizarse:

```bash
dotnet run --project SeguimientoGastosPersonales.Api
```

La dirección local dependerá de la configuración de ejecución del proyecto.

## 8. API publicada y documentación

La API se encuentra desplegada en Azure App Service y cuenta con documentación interactiva mediante Swagger UI.

**Documentación Swagger:**

https://seguimiento-gastos-api-dqc0ethjdyc3f9bh.chilecentral-01.azurewebsites.net/swagger

Desde Swagger es posible consultar los endpoints disponibles, revisar sus parámetros y respuestas, y realizar pruebas directamente desde la interfaz.

La documentación incluye los mecanismos de autenticación JWT, permitiendo introducir un token Bearer mediante la opción **Authorize** para probar los endpoints protegidos.

**URL base de la API:**

https://seguimiento-gastos-api-dqc0ethjdyc3f9bh.chilecentral-01.azurewebsites.net

## 9. Pruebas

Se utilizaron solicitudes HTTP mediante Postman para comprobar el funcionamiento de los endpoints.

Las pruebas incluyeron operaciones exitosas y validaciones de datos incorrectos, autenticación, registro de movimientos, gestión de categorías, consulta de información y cálculo del balance.

## 10. Integrantes

- Dania Cano Llave
- Alejandro Ibrain Reyes Díaz
- Mariel Daniela Saavedra Molina

## 11. Repositorio

[GitHub - SeguimientoGastosPersonales](https://github.com/alejandroreyesdiaz/SeguimientoGastosPersonales.git)
