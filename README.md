# Backend Clínica Veterinaria PetSalud

Proyecto backend desarrollado en **Spring Boot 3.3.6** y **Java 17** para la gestión de la Clínica Veterinaria PetSalud. En esta etapa se implementó la seguridad por roles, encriptación de contraseñas y las pruebas unitarias junto con el reporte de cobertura.

## Qué incluye el proyecto

El sistema maneja la lógica principal de la clínica dividida por capas:

* `controller/`: Endpoints REST para usuarios, mascotas, citas, expedientes médicos y ventas.
* `service/`: Lógica de negocio y validaciones de cada módulo.
* `repository/`: Conexión a base de datos usando Spring Data JPA.
* `entity/`: Modelos de datos (`Usuario`, `Mascota`, `Cita`, `ExpedienteMedico`, `Venta`, `Rol`, etc.).
* `security/`: Configuración de Spring Security, autenticación HTTP Basic y permisos por rol.
* `src/test/`: Pruebas unitarias con JUnit 5 y Mockito para los servicios principales y el control de acceso.

## Seguridad y roles configurados

Se corrigió la configuración inicial para que las contraseñas se guarden encriptadas con **BCrypt** y cada ruta tenga sus permisos bien definidos según el tipo de usuario:

* **Sin autenticación (público):** Registro de nuevos usuarios (`POST /api/usuarios/registro`) e inicio de sesión (`/api/login`).
* **CLIENTE:** Puede agendar citas, revisar sus citas, gestionar sus mascotas y realizar compras.
* **VETERINARIO:** Tiene acceso a los expedientes médicos (`/api/expedientes/**`), puede ver citas y actualizar su estado.
* **ADMIN:** Acceso total, incluyendo listar o eliminar usuarios (`/api/usuarios`) y ver el historial general de ventas (`/api/ventas`).

## Cómo ejecutar las pruebas y ver la cobertura

Para correr los tests unitarios y generar el reporte de cobertura con JaCoCo, abre una terminal en la raíz del proyecto y ejecuta:

```bash
./mvnw test