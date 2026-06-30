
# Curso Completo de Dart - Desde Cero hasta Avanzado

![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Version](https://img.shields.io/badge/Dart-3.12-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Nivel](https://img.shields.io/badge/Nivel-Principiante%20a%20Avanzado-green?style=for-the-badge)

## Descripción del Curso

Este es un curso completo y progresivo para aprender Dart desde los conceptos más básicos hasta temas avanzados. El curso está diseñado para llevarte paso a paso desde principiante hasta un nivel avanzado, con explicaciones teóricas claras, ejemplos prácticos y ejercicios para reforzar el aprendizaje. El contenido está actualizado a **Dart 3.12** (junio 2026) con cobertura completa de todas las características modernas del lenguaje.

## Objetivos del Curso

- **Dominar la sintaxis fundamental de Dart**
- **Comprender los principios de la programación orientada a objetos**
- **Aprender las mejores prácticas de desarrollo en Dart**
- **Desarrollar habilidades en manejo de bases de datos**
- **Implementar medidas de seguridad en aplicaciones Dart**
- **Crear aplicaciones web robustas**
- **Aplicar las características modernas de Dart 3.12**
- **Construir servidores y APIs REST con Dart en el backend**

## Novedades cubiertas en esta versión (Dart 3.5 – 3.12)

| Característica | Versión | Módulo |
| --- | --- | --- |
| Pub workspaces (proyectos multi-paquete) | Dart 3.5 | 01 Basics |
| Digit separators (`1_000_000`) | Dart 3.6 | 01 Basics |
| Wildcard variables (`_` múltiple en mismo ámbito) | Dart 3.7 | 01 Basics |
| Null-aware elements en colecciones (`[?a, ...?b]`) | Dart 3.7 | 04 Collections |
| Extension types (lección dedicada) | Dart 3.3+ | 08 OOP |

## Estructura del Curso

### 01. [Dart Basics](./01_dart_basics/README.md)

- Sintaxis básica de Dart
- Operadores y variables
- Estructuras de control
- Configuración del entorno
- Records y pattern matching (Dart 3.x)

### 02. [Funciones](./02_functions/README.md)

- Definición y uso de funciones
- Parámetros y argumentos
- Funciones lambda y closures
- Records como retorno múltiple

### 03. [Strings & Patterns](./03_strings_patterns/README.md)

- Manejo de cadenas
- Expresiones regulares
- Manipulación de texto
- Pattern matching con switch

### 04. [Collections](./04_collections/README.md)

- Listas, conjuntos y mapas
- Iteración y comprensión
- Spread operator y collection if/for

### 05. [Files](./05_files/README.md)

- Manejo de archivos
- Entrada y salida de datos
- Streams tipados

### 06. [Security](./06_security/README.md)

- Principios de seguridad
- Cifrado y autenticación
- Análisis estático con dart analyze

### 07. [Databases](./07_databases/README.md)

- Acceso a bases de datos
- ORM y consultas
- Drift 2.x con Dart 3

### 08. [OOP](./08_oop/README.md)

- Programación orientada a objetos
- Herencia, polimorfismo, interfaces
- Sealed classes y class modifiers (Dart 3.x)
- Extension types (Dart 3.3)

### 09. [Data Format](./09_data_format/README.md)

- JSON, XML y otros formatos
- jsonEncode/jsonDecode de dart:convert

### 10. [Web Networking](./10_web_networking/README.md)

- Desarrollo web y redes con Dart
- package:http 1.x

### 11. [Referencias](./11_references/README.md)

- Documentación y enlaces útiles
- Dart 3 migration guide
- Effective Dart

### 12. [Dart en el Backend](./12_dart_backend/README.md)

- Ecosistema: Shelf, Dart Frog, Serverpod
- Servidor HTTP con Shelf, routing y middleware
- PostgreSQL: pool, transacciones, migraciones
- API REST completa con capas (handler / service / repository)
- JWT, autenticación y seguridad avanzada
- CRUD avanzado: paginación, filtros, PATCH, soft delete
- ORM: Drift + PostgreSQL y Stormberry
- Testing unitario, de handler y de integración
- Dart Frog y compilación AOT con Docker
- **API preparada para el frontend**: CORS, contrato JSON, handler de auth + tareas

### 13. [Dart en la Web con Jaspr](./13_dart_web/README.md)

- Jaspr: SSR, hidratación, generación estática
- Componentes, routing, formularios, datos asíncronos y CSS
- Compartir modelos Dart entre backend y frontend con pub workspaces
- `dart:js_interop` para `localStorage` y APIs del navegador
- **Proyecto full-stack**: autenticación JWT + CRUD de tareas con Jaspr + Shelf

---

Cada módulo incluye teoría, ejemplos, ejercicios, buenas prácticas y errores comunes. Comienza por el primer módulo.
