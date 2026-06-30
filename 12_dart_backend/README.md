# Módulo 12: Dart en el Backend

## Introducción

Dart no es solo para Flutter. Con el mismo lenguaje que usas en el frontend puedes construir servidores HTTP, APIs REST, WebSockets y workers, compartiendo modelos y lógica entre cliente y servidor. Este módulo cubre el ecosistema completo de backend en Dart: desde el framework oficial **Shelf** hasta el meta-framework **Dart Frog**, pasando por autenticación JWT, PostgreSQL, seguridad avanzada, CRUD profesional, testing y despliegue con Docker.

## Objetivos de Aprendizaje

- Entender el ecosistema de frameworks backend en Dart (Shelf, Dart Frog, Serverpod)
- Construir un servidor HTTP con Shelf y routing con shelf_router
- Implementar middleware reutilizable: logging, CORS, autenticación, rate limiting, security headers
- Crear una API REST completa con capas separadas (handler / service / repository)
- Autenticar usuarios con JWT: access tokens, refresh tokens y rotación
- Conectar a PostgreSQL con pool de conexiones, transacciones y migraciones
- Aplicar seguridad avanzada: bcrypt, validación de entrada, prevención de inyección SQL
- Implementar CRUD profesional: paginación, filtros, PATCH, soft delete, operaciones en lote
- Estructurar y ejecutar pruebas unitarias, de handler y de integración
- Compilar a AOT con Docker multi-stage y desplegar en plataformas cloud
- Usar ORMs (Drift + PostgreSQL y Stormberry) para CRUD tipado con migraciones
- Dominar Shelf avanzado: WebSockets, SSE y uploads de archivos
- Construir APIs completas con Dart Frog: PostgreSQL, JWT, WebSockets y testing
- Implementar proyectos full-stack con Serverpod: ORM, auth, real-time y clientes generados

## Contenido del Módulo

### Stack Shelf completo

- [01 — Introducción al backend con Dart](./01-introduccion-backend-dart.md)
- [02 — Shelf: servidor HTTP oficial](./02-shelf-servidor-http.md)
- [03 — Routing y middleware](./03-routing-middleware.md)
- [04 — Base de datos con PostgreSQL](./04-postgresql.md)
- [05 — API REST completa con Shelf](./05-api-rest-shelf.md)
- [06 — JWT y autenticación](./06-jwt-autenticacion.md)
- [07 — Seguridad avanzada](./07-seguridad-avanzada.md)
- [08 — CRUD avanzado](./08-crud-avanzado.md)
- [09 — ORM en Dart: Drift + PostgreSQL y Stormberry](./09-orm.md)
- [10 — Testing del backend](./10-testing-backend.md)

### Shelf avanzado y conexión con el frontend

- [11 — Shelf avanzado: WebSockets, SSE y uploads](./11-shelf-avanzado.md)
- [12 — API preparada para el frontend Jaspr](./12-api-para-frontend.md)

### Frameworks alternativos: Dart Frog y Serverpod

- [13 — Dart Frog: meta-framework de servidor](./13-dart-frog.md)
- [14 — Dart Frog en profundidad](./14-dart-frog-avanzado.md)
- [15 — Serverpod: framework full-stack Dart](./15-serverpod.md)

### Colofón

- [16 — Compilación y despliegue](./16-despliegue.md)

## Paquetes clave de este módulo

| Paquete | Versión | Uso |
| --- | --- | --- |
| `shelf` | `^1.4.2` | Framework HTTP base |
| `shelf_router` | `^1.1.4` | Routing declarativo |
| `dart_frog` | última | Meta-framework REST |
| `postgres` | `^3.5.4` | Driver PostgreSQL |
| `dart_jsonwebtoken` | `^2.14.0` | Generar y verificar JWT |
| `bcrypt` | `^1.1.3` | Hashing de contraseñas |
| `mocktail` | `^1.0.3` | Mocking en tests |
| `drift` | `^2.20.0` | ORM tipado (SQLite + PostgreSQL) |
| `drift_postgres` | `^2.0.0` | Adaptador PostgreSQL para Drift |
| `stormberry` | `^0.17.0` | ORM anotaciones para PostgreSQL |
| `shelf_web_socket` | `^2.0.0` | WebSockets sobre Shelf |
| `mime` | `^2.0.0` | Parsing multipart/form-data |
| `serverpod` | `^2.0.0` | Framework full-stack con ORM y auth |

## Arquitectura recomendada

```text
mi_api/
  bin/
    server.dart          <- punto de entrada, composición de dependencias
  lib/
    config.dart          <- variables de entorno
    db/
      conexion.dart      <- pool PostgreSQL
      migraciones.dart   <- runner de migraciones SQL
    models/              <- clases de datos (inmutables, con toJson/fromJson)
    repositories/        <- acceso a datos (interfaz + implementación PG)
    services/            <- lógica de negocio
    handlers/            <- traducción HTTP ↔ dominio
    middleware/          <- cross-cutting concerns
    jwt/                 <- generación y verificación de tokens
    validacion/          <- validadores de entrada
  test/
    services/            <- tests unitarios
    handlers/            <- tests de handler (sin servidor)
    integration/         <- tests de integración (servidor + BD)
    helpers/             <- fixtures, server factory, matchers
```

---

**Módulo anterior:** [Referencias](../11_references/README.md)

**Siguiente módulo:** [Dart en la Web con Jaspr](../13_dart_web/README.md)
